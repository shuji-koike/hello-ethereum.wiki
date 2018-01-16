# setup geth on macOS

```sh
brew install golang geth
```

# setup geth on CentOS

### golang

* 3rdパーティ？[go-repo.io](http://go-repo.io/)のrepoを追加してrpmをyumでインストール
* go界隈の土地勘がないので正当な方法か不明

```
# https://go-repo.io/
rpm --import https://mirror.go-repo.io/centos/RPM-GPG-KEY-GO-REPO
curl -s https://mirror.go-repo.io/centos/go-repo.repo | tee /etc/yum.repos.d/go-repo.repo
yum install golang
```

### geth (go-ethereum)

###### `/usr/local`にインストールする場合

```
# https://github.com/ethereum/go-ethereum/wiki/Installing-Geth#building-without-a-go-workflow
cd /usr/local/src
git clone https://github.com/ethereum/go-ethereum
cd go-ethereum
make geth
cp build/bin/geth /usr/local/bin
```

###### ユーザローカルにインストールする場合

```
# https://github.com/ethereum/go-ethereum/wiki/Installing-Geth#build-it-from-source-code
go get -d github.com/ethereum/go-ethereum
go install github.com/ethereum/go-ethereum/cmd/geth
```

* go getする場合、環境変数`GOPATH`が未定義だと、`~/go`配下に`git clone`, `make`される
* `useradd geth`して、ユーザローカルにインストールするのが良さそう？
  * サーバのrootユーザでgethを動かすのはまずそうなので。