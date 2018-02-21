```shell
DATA_DIR=~/Library/Ethereum/devnet
DATA_DIR=/root/.ethereum/devnet
DATA_DIR=/mnt/data/ethereum/devnet

# rm -rf $DATA_DIR/geth
# cd $DATA_DIR
mkdir $DATA_DIR

cat << EOF > $DATA_DIR/genesis.json
{
  "config": {
    "chainId": 9545,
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

yes | geth --datadir $DATA_DIR removedb
geth --datadir=$DATA_DIR account new
geth --datadir=$DATA_DIR init $DATA_DIR/genesis.json
geth --datadir=$DATA_DIR --rpc --rpcapi "web3,db,eth,net,personal,admmin" --rpcport 9545 --rpcvhosts "*" --networkid 9545 --nodiscover --mine --minerthreads 1
geth --datadir=$DATA_DIR --rpc --rpcapi "web3,db,eth,net,personal,admmin" --rpcport 9545 --rpcvhosts "*" --networkid 9545 --nodiscover --dev
geth --datadir=$DATA_DIR attach
```

```
{"address":"a19b170eba24cff6461b1055034da9343c214014","crypto":{"cipher":"aes-128-ctr","ciphertext":"fabf4e512819699d3dde08f87222100a321664eacdca7fbcf9f8b9b8875eee31","cipherparams":{"iv":"756ecf9f0eef5894ff0e5f4e614e9a65"},"kdf":"scrypt","kdfparams":{"dklen":32,"n":262144,"p":1,"r":8,"salt":"8ef2d07d1f539afefc5a09adcec78a4582d3e59d6ac9ad91d6902f7f367bd861"},"mac":"3ca81948f7af6ab0ef1bf1ff3e3f768b3a39666611c848c6f363cb880e85c201"},"id":"047c0599-81d5-4165-8478-ac3db5fffc69","version":3}
```

```js
personal.unlockAccount(eth.accounts[0], "");
miner.start();
miner.stop();
eth.getBalance(eth.coinbase);
eth.getBalance(eth.accounts[0]);
eth.sendTransaction({from: eth.accounts[0], to: eth.accounts[1], value: 1});
```
