## bitcoind for ubuntu 16.04

### install

```bash
sudo add-apt-repository ppa:bitcoin/bitcoin
sudo apt update && sudo apt install -y bitcoind
```

* /home/abc/.bitcoin/bitcoin.conf
  * `abc` is user account(group: `def`)

```text
rpcuser=bitcoinuser
rpcpassword=bitcoinpassword
server=1
txindex=1
testnet=1
```

### startup

* /etc/systemd/system/bitcoind.service
  * use local account setting(user:group=`abc`:`def`)

```text
[Unit]
Description=Bitcoin's distributed currency daemon
After=network.target

[Service]
User=abc
Group=def

Type=forking
ExecStart=/usr/bin/bitcoind -daemon -testnet

Restart=always
PrivateTmp=true
TimeoutStopSec=60s
TimeoutStartSec=2s
StartLimitInterval=120s
StartLimitBurst=5

[Install]
WantedBy=multi-user.target
```

* setup

```bash
sudo systemctl daemon-reload
sudo systemctl enable bitcoind
sudo systemctl start bitcoind
```