## Journal

### Week 1 (kickoff)

June 10

- Built chat example using hypercore
- Built grid example using ag-grid
- Started Cevitxe using automerge, hypercore for storage & replication, exposing Redux store
- Wired TodoMVC to Cevitxe
- Wired grid example to Cevitxe

#### Conclusions

- Exposing a Redux store seems like a good way of making this useful to the React ecosystem
- ag-grid has a good API, seems like a good choice for the grid piece
- Because Automerge stores the whole change history, it needs storage space equal to several times the size of the actual dataset
- On Diego's machine, the datagrid example could handle 10K rows with good performance, but started to break down at 100K
- Hypercore works, but has no way of negotiating diff between two peers' states on connection so that it only communicates what's necessary. That's a feature of Automerge.Connection, so need to figure out a way to use that.

