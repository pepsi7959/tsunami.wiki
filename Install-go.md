# Installation

If you are ready, update the Ubuntu packages on your machine. This ensures that you have the latest security patches and fixes, as well as updated repos for your new packages.

```shell
sudo apt-get update
```

Download latest Go version
> see more, https://golang.org/dl/

```shell
cd /tmp/
curl -O https://storage.googleapis.com/golang/go1.14.1.linux-amd64.tar.gz
tar -xvf go1.14.1.linux-amd64.tar.gz
sudo mv go /usr/local
```

Set Go's home path by using `$HOME/go`

```
sudo nano ~/.profile
export GOPATH=$HOME/go
export PATH=$PATH:/usr/local/go/bin:$GOPATH/bin
```

Active profile
```shell
source ~/.profile
```

Show version

```shell
go version
```