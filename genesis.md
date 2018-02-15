```shell
DATA_DIR=~/Library/Ethereum/devnet
# rm -rf $DATA_DIR/geth

cat << EOF > $DATA_DIR/genesis.json
{
  "config": {
    "chainId": 20180215,
    "homesteadBlock": 0,
    "eip155Block": 0,
    "eip158Block": 0
  },
  "gasLimit": "0x47e7c5",
  "difficulty" : "0x1",
  "coinbase": "0xa19b170eba24cff6461b1055034da9343c214014",
  "alloc": {
    "0xa19b170eba24cff6461b1055034da9343c214014": {
      "balance": "1000000000000000000000"
    }
  }
}
EOF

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
