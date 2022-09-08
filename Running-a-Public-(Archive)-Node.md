Here we just need to add the `--state-pruning archive` flag to makes sure that the node stores all the states!

```bash
./ternoa --name MyPublicNode --validator -d ./node-data/ --chain alphanet --state-pruning archive
```