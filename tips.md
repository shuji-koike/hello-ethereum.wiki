# geth tips

### gethでtestnet(Ropsten)のブロックチェーンをsyncする

* mainnetの場合は`--bootnodes`を指定しなくても問題ないようであるが、testnetの場合は指定しないとpeerが見つからずsyncが開始できない？
* マイニングするわけではないので、スペックの要件はそれほど高くないが、LinuxのVPSの2GB memの場合スワップが発生して厳しかった。
* スペックはさほど気にしなくていいが、無線LANなどのレイテンシの高いNWだと非常に遅いことがわかった。帯域に関しては不明。（syncの際のボトルネックはNWになりうる？
* SSDが推奨されているっぽい。外付けHDDだと体感的に遅い感じがした。
* testnetのブロックチェーンのディスク容量は2018/1時点で10GB程度。mainnetの場合はさらに大きいのでディスクの空き容量には注意が必要。
* まれにsegfaultする場合あり？

```sh
# 必要に応じで、既存のデータを削除
# geth --testnet removedb

geth --testnet --bootnodes "enode://20c9ad97c081d63397d7b685a412227a40e23c8bdc6688c6f37e97cfbc22d2b4d1db1510d8f61e6a8866ad7f0e17c02b14182d37ea7c3c8b9c2683aeb6b733a1@52.169.14.227:30303,enode://6ce05930c72abc632c58e2e4324f7c7ea478cec0ed4fa2528982cf34483094e9cbc9216e7aa349691242576d552a2a56aaeae426c5303ded677ce455ba1acd9d@13.84.180.240:30303"
```

### gethで、（syncを実施している）別プロセスのgethのconsoleに接続する

```sh
geth attach

# testnetの場合は、geth.ipcのパスを指定する必要がある
geth attach ipc://${HOME}/Library/Ethereum/testnet/geth.ipc
```

# geth console cheat sheet

#### unlockAccount : パスワード解除

これをあらかじめ叩いておかないと`Error: authentication needed: password or unlock`のエラーが発生する

```js
web3.personal.unlockAccount(eth.accounts[0])
```

#### getBalance : 残高紹介

```js
eth.getBalance(eth.accounts[0])
```

#### sendTransaction : 送金

```js
eth.sendTransaction({"from": eth.accounts[0], "to": eth.accounts[1], "value": web3.toWei(0.001, "ether")})
```
