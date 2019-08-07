To do: 

- [ ] Deployment
   - [ ] Test over the public internet using signal-server on Heroku
   - [ ] Set up Semaphore CI or Heroku pipelines
   - [ ] Get our own version of the forked buildpack - either put up our own, or include it in source


### Week 9
#### August 5 - 9

- [ ] Added beautiful integration tests to the grid using Cypress
- [ ] Created some performance benchmarks https://github.com/herbcaudill/automerge-benchmark . 
- [ ] Found a bug in Automerge that was causing inserts to fail on large datasets & fixed it http://github.com/automerge/automerge/pull/203
- [ ] 

### Week 8

#### July 29 - August 2; Herb 40%, Diego 50%

- [ ] More test coverage for connections etc.
- [ ] Smooth out grid UI (multiple selections, deleting rows, enter/tab behavior, etc.)
- [x] Moved the documentId persistence to the URL (instead of local storage); toolbar just uses garden-variety hyperlinks to switch to a new documentId.  

### Week 7

#### July 22-26 Herb 40%, Diego 80%

- [ ] Show-and-tell
- [ ] More test coverage for connections etc.

![](https://github.com/HerbCaudill/cevitxe/raw/master/images/demo.gif)

### Week 6

#### July 15-19; Herb, Diego

- [x] Use friendly document IDs (e.g. zealous-meerkat)
- [x] Add document ID selection to toolbar
- [x] Got rid of `signal-hub` and `webrtc-swarm`. Took `discovery-cloud-server` and `discovery-cloud-client` as a starting point and created `signal-server` and `signal-client`. So all communication now takes place via web socket connections piped through the signal server. 

#### Notes

- [ ] The swarm idea is still good, and eventually we'll want to steal that functionality from one of the DAT project implementations and add it to `signal-server`; that way if a large number of people want to connect to a single document, you don't have to create C(2, N) two-way connections; you can just have each peer connect to a few "nearby" peers, and relay any changes across the swarm. 

### Week 5

#### July 8-12; Herb 40%, Brent

- [x] Create readme
- [x] Create shared toolbar component

### Week 4

#### July 1-5; Herb, Brent 60%

- [x] Got createStore/joinStore/connections under test
- [x] Added chat sample to examples
- [x] Created Cevitxe class, merged in createStore/joinSTore

| `yarn start:grid`                                                                               | `yarn start:todo`                                                                                | `yarn start:chat`                                                                               |
| ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------- |
| A simple table editor                                                                           | An implementation of TodoMVC                                                                     | A chat channel                                                                                  |
| <img src='https://github.com/HerbCaudill/cevitxe/raw/master/images/screen.grid.png' width=600/> | <img src='https://github.com/HerbCaudill/cevitxe/raw/master/images/screen.todo.png'  width=600/> | <img src='https://github.com/HerbCaudill/cevitxe/raw/master/images/screen.grid.png' width=600/> |

### Week 3

#### Jun 24-29; Herb, Brent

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
      lines of discovery-cloud-server + discovery-cloud+client, but with webrtc as the default &
      falling back on piped websockets as an alternative
  - https://github.com/orionz/discovery-cloud-server
  - https://github.com/inkandswitch/discovery-cloud-client
- [x] Revisit the way discovery keys are managed & where they come from - they don't need to be
      Hypercore crypto keys, just need to be unique strings

### Week 2

#### Jun 17-22; Herb, Brent

- [x] Started work on adapting Cevitxe to use Automerge.Connection
- [x] Refactored Automerge.Connection & fixed a bug that was keeping it from working in our scenario
- [x] Added UI to TodoMVC example for exposing keys creating & joining lists
- [x] Converted project to monorepo using Yarn Workspaces to improve iteration time

#### To do

- [x] Set up tests & mocking framework to improve iteration time (rather than testing each time in
      the browser)

### Week 1 (kickoff)

#### June 10-15; Herb, Brent, Diego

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
