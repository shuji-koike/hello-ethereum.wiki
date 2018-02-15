```
DATA_DIR=~/Library/Ethereum/devnet
# rm -rf $DATA_DIR
geth --datadir=$DATA_DIR account new
geth --datadir=$DATA_DIR init $DATA_DIR/genesis.json
geth --datadir=$DATA_DIR --nodiscover --rpc --mine
geth --datadir=$DATA_DIR attach
```

```js
miner.start()
miner.stop()
eth.getBalance(eth.coinbase)
```
