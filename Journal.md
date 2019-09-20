> 📆 Last updated **Sept 20** 

## Overview

#### PoC 1 Deliverables

These are the original [deliverables] listed in the offline data framework specification:

- [x] An open-source offline data framework, providing data replication with a plugin architecture
      for storage and network communication with other clients¹

- [ ] Storage plugins for SQLite, IndexedDB, and MongoDB.²

  - [ ] SQLite
  - [x] IndexedDB
  - [ ] MongoDB

- [x] Network plugins for WebSockets (required) and WebRTC (time permitting)³

- [ ] A toy demo app demonstrating the framework's capabilities using a large, editable dataset⁴
  - [x] toy demo app (grid app)
  - [ ] 100,000-row dataset

#### Notes

¹ This repo ([Cevitxe]) is the offline data framework.

² We're using the existing [random-access-storage] plugin interface for persistent storage, which
has implementations for LocalStorage, IndexedDb, and file system, among others. We still need to
create implementations for SQLite and MongoDB.

³ We've found that WebRTC is too shaky to rely on, so our current networking approach for
peer-to-peer connections involves piping two WebSocket connections through a [signal server]. Of
course, this isn't, strictly speaking, a peer-to-peer connection; but it's close enough for all
practical purposes. A WebRTC connection requires a signaling server anyway to set up the
connections, so it doesn't change the overall requirements much.

So rather than make networking pluggable, we've decided that a more robust approach in the long term
is to use a "progressive enhancement" strategy for networking: Support multiple technologies
simultaneously, and use the one that has the best stability/lowest latency/highest bandwidth between
any two given clients. For now, we'll stick with piped WebSockets, since it's a mature and stable
technology and it's working well for us. In the future, we can add true peer-to-peer support as an
optimization for client pairs that support it.

⁴ This is the [grid example app]. So far we've been able to load a 50,000-row dataset with 10
columns with decent performance. Our current objective is to get it working with a similar dataset
with 100,000 rows, which is the order of magnitude that Excel and Google Sheets are able to handle
without choking.

![](./img/grid-20190809.gif)

[deliverables]:
  https://github.com/devresults/factbook/blob/master/specs/offline.md#deliverables-proof-of-concept
[offline data framework specification]:
  https://github.com/devresults/factbook/blob/master/specs/offline.md
[random-access-storage]: https://github.com/random-access-storage
[grid example app]: (http://github.com/DevResults/cevitxe/tree/master/packages/examples/grid)
[signal server]: http://github.com/DevResults/cevitxe/tree/master/packages/signal-server
[cevitxe]: http://github.com/DevResults/cevitxe/

### Current focus: Performance with large datasets

Cevitxe currently uses a single Automerge document that holds the application's entire state. This
approach has the advantage of simplicity, and in our experiments it works fine with datasets up to
about 100K individual elements (e.g. 10K items with 10 properties each).

However, the record-keeping that Automerge does in order to guarantee conflict-free replication
comes at a cost both in storage requirements and runtime performance. Our stress tests show that
insert time grows linearly as a dataset grows (much like you would see with inserts into an indexed
SQL table).

![](./img/benchmark-insert-vs-size.jpg)

To be clear, the limitation here has to do with individual Automerge documents specifically, and not
JavaScript or the browser in general. The grid component we're using ([ag-Grid]) performs just fine
with a 100K-row dataset, and so does Google Sheets.

![](./img/aggrid-vs-gsheets.gif)

[ag-grid]: https://www.ag-grid.com






## Week 16

> **September 23** Herb, Diego 

#### Goals

- [ ] Run all state management (updates, selections, network sync, storage, etc) in a separate web
  worker process
- [ ] Store a snapshot of current state, so that we can give control to the user without waiting for
  the document's entire history to be loaded
- [ ] Implement lazy instantiation of individual documents, so that we're not constrained by browser
  memory

## Week 15

> **September 16** Herb, Diego (75%)

- [x] Web worker proof of concept: grid sample data generation runs in background
- [x] Redesigned internal storage of collections so that an index is no longer required; in theory,
  this means that we no longer have to load the entire dataset into memory at once 
- [x] Refactoring, documentation, other internal polish

We're now able to load a 50K-row dataset into memory with decent performance. The next step is to
get to a point where we don't need to load everything into memory, but can instantiate individual
documents lazily just when they need to be displayed or altered. 


## Week 12

> **August 26** Herb, Brent (20%)


#### Completed

- [x] Electron and web worker research

## Week 11

> **August 19** Herb, Brent (90%)

#### Completed

- [x] Finish collections API
- [x] Get collections working in the grid
- [x] Benchmark performance improvements

See also: http://github.com/DevResults/cevitxe/projects/1

We finished the work on multi-document application state. Grids now load from storage and sync with
peers nearly twice as fast as before. (For raw data, see [Cevitxe performance, week 9 vs 11]).

<img src='img/performance-week-9-vs-11.png' width=500>

(Populating state with random data is actually slower now, but this is an artificial task that's not
representative of real-world use, so we're OK with that.)

This is an improvement, but there's still work to be done.

There are two metrics that we're focused on:

1.  **Time to interactivity:** The time from when a user initiates a task (e.g. syncing with a peer
    or loading from storage) until they can see at least some of the data and the UI is responsive.
    (This is the time measured above.) Right now, the user is blocked until all documents are fully
    loaded into memory. For 20K rows, that's currently about 12 seconds when the UI is frozen and
    unresponsive.

    - Next week we'll be looking into running much of Cevitxe's functionality in a separate
      background worker process, so that the UI isn't blocked and the user doesn't have to wait for
      a document to be fully loaded into memory before being able to work with it.

      Google Sheets, for example, does this well: When loading a [100K dataset], within one or two
      seconds the user can see the first screenful of data, select cells, and make edits. It takes
      another minute or so for the document to be fully loaded, as indicated by a `Working` alert
      and a progress bar.

      ![](img/gsheets-background.gif)

2)  **Maximum in-memory dataset:** Right now, the browser (with a maximum heap of 2GB) runs out of
    memory trying to load 30K rows (9 MB) of data.

    - Part of this is due to [known inefficiencies in Automerge's memory usage]. An overhaul of
      Automerge's internal data structures is currently in progress, specifically to resolve this
      problem. It remains to be seen how much of an improvement this provides.
    - There are almost certainly ways that we can optimize memory usage in our own code.

    Regardless of how efficiently Cevitxe and Automerge use memory, there will always be a hard
    limit, imposed by the browser, on how much data can be loaded into memory. An Electron app will
    have more leeway to access available system resources, so that would be the recommendation for
    users with larger datasets.

[cevitxe performance, week 9 vs 11]:
  http://docs.google.com/spreadsheets/d/1Bqnq5omkzPSRxo-Cm13z0ax3ya_ps4wG8h7AQZOBdc4/edit#gid=1551113663
[known inefficiencies in automerge's memory usage]: http://github.com/automerge/automerge/issues/89
[100k dataset]:
  https://docs.google.com/spreadsheets/d/1cTZ8AaKyZnwb1ny9sVayFB1vve7q3RZBT_7x7Kf1hDY/edit#gid=1225385356

## Week 10

> **August 12** Herb, Brent

We continued the work of changing Cevitxe to use a `DocSet` instead of a single `Doc` for the
application state. We found it a bit tedious to manage the Cevitxe store state as a `DocSet` and the
redux store state as a plain object so we decided to try making the redux store use the same
`DocSet`. This conversion eventually was proven to be unfruitful. We found ourselves in a situation
where our adapted redux reducer could either A) alter the redux state directly (this violates the
redux rule that the state should be immutable) which allows peer-to-peer functionality but prevents
the middleware from being able to detect state changes. Or B) have our adapted reducer modify a
clone of the redux state (what redux expects) which causes new a `DocSet` to be created that breaks
peer-to-peer communication. We're now working out a plan to more forward with `DocSet` support while
keeping the redux state as a plain object.

While the `DocSet` redux state experiment didn't work out we did have other wins:

- [x] Feed supports reading/writing changes to multiple documents in a `DocSet`
- [x] Created some helper methods for working with `DocSet`

#### Observations

- Automerge only supports objects as the basis for a document. This means that anything that will be
  stored will need a container object. While perhaps not initially intuitive this is how all
  document storage systems work. e.g. You can't have just a number, string, or array as a "record"
  in cevitxe, it would have to be an object with a property for that value.

#### Completed tasks

- [x] Grid: Show some UI while loading from local storage
      [PR 20](https://github.com/DevResults/cevitxe/pull/20)
- [x] Grid: Show progress while generating data
      [PR 22](https://github.com/DevResults/cevitxe/pull/22)

## Week 9

> **August 5** Herb, Diego (75%)

- [x] Started work to support collections of Automerge docs
- [x] Created some [stress tests] for Automerge to measure performance with larger datasets.
- [x] Paired with Automerge author Martin Kleppmann to fix a bug (see [5ca49f]) that was causing
      inserts to fail for datasets above a certain size
- [x] Added integration tests to the grid using Cypress.

  ![](./img/grid-cypress.gif)

[5ca49f]: https://github.com/automerge/automerge/commit/5ca49f6b99f15709959103fa3cae6789b8945ebf
[stress tests]: https://github.com/herbcaudill/automerge-benchmark

## Week 8

> **July 29** Herb, Diego (45%)

- [x] Smooth out grid UI (multiple selections, deleting rows, enter/tab behavior, etc.)
- [x] Moved the documentId persistence to the URL (instead of local storage); toolbar just uses
      garden-variety hyperlinks to switch to a new documentId.
- [x] Set up deployment of the grid example and the signal server to Heroku and tested it over the
      public internet. It works! 😮  
       https://cevitxe-example-grid.herokuapp.com  
       https://cevitxe-signal-server.herokuapp.com

## Week 7

> **July 22** Herb, Diego (60%)

- [x] Show-and-tell
- [x] More test coverage for connections etc.

![](https://github.com/HerbCaudill/cevitxe/raw/master/images/demo.gif)

## Week 6

> **July 15** Herb, Diego (60%)

- [x] Use friendly document IDs (e.g. `zealous-meerkat`, `divine-obsidian`, etc.)
- [x] Add document ID selection to toolbar
- [x] Got rid of `signal-hub` and `webrtc-swarm`. Took [discovery-cloud-server] and
      [discovery-cloud-client] as a starting point and built our own [signal-server] and
      [signal-client]. So all communication now takes place via web socket connections piped through
      the signal server.

![](./img/signal-server.png)

[signal-server]: http://github.com/DevResults/cevitxe/tree/master/packages/signal-server
[signal-client]: http://github.com/DevResults/cevitxe/tree/master/packages/signal-client

#### Notes

- [ ] The swarm idea is still good, and eventually we'll want to steal that functionality from one
      of the DAT project implementations and add it to `signal-server`; that way if a large number
      of people want to connect to a single document, you don't have to create C(2, N) two-way
      connections; you can just have each peer connect to a few "nearby" peers, and relay any
      changes across the swarm.

## Week 5

> **July 8** Herb (20%)

- [x] Write readme for Cevitxe, targeted at a developer using the framework, explaining the thinking
      behind it and how to use it
- [x] Create shared toolbar component

## Week 4

> **July 1** Herb, Brent (60%)

- [x] Got createStore/joinStore/connections under test
- [x] Added chat sample to examples
- [x] Created Cevitxe class, merged in createStore/joinSTore

| `yarn start:grid`    | `yarn start:todo`            | `yarn start:chat` |
| -------------------- | ---------------------------- | ----------------- |
| A simple table edito | An implementation of TodoMVC | A chat channel    |
| ![][grid-image]      | ![][todo-image]              | ![][chat-image]   |

[grid-image]: https://github.com/HerbCaudill/cevitxe/raw/master/images/screen.grid.png
[todo-image]: https://github.com/HerbCaudill/cevitxe/raw/master/images/screen.todo.png
[chat-image]: https://github.com/HerbCaudill/cevitxe/raw/master/images/screen.grid.png

## Week 3

> **June 24** Herb, Brent (100%)

- [x] Got persistence working again using Hypercore
- [x] Added original grid demo as an example to Cevitxe

#### Conclusions

- Hypercore is still useful for managing encrypted persistence of the append-only feed
- Automerge.Connection is the right choice for synchronizing state between two peers
- The Cevitxe library is close to being ready to release to the public
- DX around initial state scenario needs to be improved
- We've modified our selectors to deal with state being completely empty, which is never a concern
  in Redux since at least you'll have your default state
- Would be good to have a more natural API that only provided state to the app once it was ready -
  could be something like PersistGate from `redux-persist`, or something that exposed
  loading/error/data like Apollo Client's Query component

#### To do

- [x] Straighten out crypto with Hypercore (currently stubbed out)
- [x] Needs a proper README
- [x] Would be nice to pull in chat example from hello-hypercore as a super-simple third example
- [x] Close things up properly (probably requires making mocks more realistic? or not mocking for
      those tests?)
- [x] We're currently mocking both webrtc-swarm and signalhub, and we probably only need to be
      mocking signalhub since it's the only thing that makes network calls. But those two mocks are
      coupled because the mock signalhub isn't exposing peers the same way as the real one.
- [x] Would prefer to have a networking stack that isn't reliant on webrtc, something along the
      lines of [discovery-cloud-server] + [discovery-cloud-client], but with webrtc as the default &
      falling back on piped websockets as an alternative
- [x] Revisit the way discovery keys are managed & where they come from - they don't need to be
      Hypercore crypto keys, just need to be unique strings

  [discovery-cloud-server]: https://github.com/orionz/discovery-cloud-server
  [discovery-cloud-client]: https://github.com/inkandswitch/discovery-cloud-client

## Week 2

> **June 17** Herb, Brent (100%)

- [x] Started work on adapting Cevitxe to use Automerge.Connection
- [x] Refactored Automerge.Connection & fixed a bug that was keeping it from working in our scenario
- [x] Added UI to TodoMVC example for exposing keys creating & joining lists
- [x] Converted project to monorepo using Yarn Workspaces to improve iteration time

#### To do

- [x] Set up tests & mocking framework to improve iteration time (rather than testing each time in
      the browser)

## Week 1 (kickoff)

> **June 10** Herb, Brent, Diego (100%)

- [x] Built chat example using hypercore
- [x] Built grid example using ag-grid
- [x] Started Cevitxe using automerge, hypercore for storage & replication, exposing Redux store
- [x] Wired TodoMVC to Cevitxe
- [x] Wired grid example to Cevitxe

#### Conclusions

- Exposing a Redux store seems like a good way of making this useful to the React ecosystem
- ag-grid has a good API, seems like a good choice for the grid piece

#### To do

- [ ] Because Automerge stores the whole change history, it needs storage space equal to several
      times the size of the actual dataset
- [ ] On Diego's machine, the datagrid example could handle 10K rows with good performance, but
      started to break down at 100K
- [x] Hypercore works, but has no way of negotiating diff between two peers' states on connection so
      that it only communicates what's necessary. That's a feature of Automerge.Connection, so need
      to figure out a way to use that.
