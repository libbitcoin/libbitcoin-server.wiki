Airbitz runs a number of libbitcoin-server instances, and these are the instructions we use internally when setting up our boxes. We are maintaining them here on the libbitcoin-server wiki so others can take advantage of them.

These instructions assume an Ubuntu 14.04 server OS.

# Prepare the machine

## Create a user

```sh
useradd -m -g users -G sudo -s /bin/bash bitcoin
passwd bitcoin
# Type a password...
```

## Set up ssh access

```sh
su bitcoin
mkdir ~/.ssh
touch ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
# Paste public keys into ~/.ssh/authorized_keys, one on each line...
exit
exit
ssh bitcoin@<server>
```

## Set up software

```sh
sudo apt-get update
sudo apt-get upgrade
sudo apt-get install tmux
tmux
```

## Tighten up SSH

```sh
# Set PasswordAuthentication no:
sudo sed -i -e 's/.*PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
# Set PermitRootLogin no:
sudo sed -i -e 's/.*PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sudo restart ssh
```

On your personal computer, put lines like the following into `~/.ssh/config`:

```
Host <convenient name>
HostName <ip address>
User bitcoin
```

Now you can log into the server using `ssh <convenient name>`, and SSH will use the right port, IP address, and user.

# Set up libbitcoin-server

## Download

```sh
# Link taken from https://github.com/libbitcoin/libbitcoin-server/wiki/Download-BS
wget https://github.com/libbitcoin/libbitcoin-server/releases/download/v2.4.0/bs-linux-x64-consensus-mainnet
chmod +x bs-linux-x64-consensus-mainnet
sudo install -D bs-linux-x64-consensus-mainnet /usr/local/bin/bs
```

## First boot

There are several config files listed below which need to be set up on the box for fully automatic unattended operation (contents below).

* `/home/bitcoin/bs.cfg`
* `/etc/init/bs.conf`
* `/etc/logrotate.d/bs`

Optional for encryption, can be done on PC and results copied:
```sh
bx cert-new server.private
```

Next initialize the blockchain:
```sh
bs --initchain
```

The server can then be started for the first time with:
```sh
sudo start bs
```
# Useful tidbits

To prevent incoming connections, do:

```sh
sudo iptables -A INPUT -p tcp -i eth0 --dport 9091 -j REJECT
```

# Config files

## `/home/bitcoin/bs.cfg`

```
[network]
inbound_port = 8333
outbound_connections = 8
debug_file = debug.log
error_file = error.log
hosts_file = hosts.cache

[blockchain]
database_path = blockchain
history_start_height = 0

[node]
transaction_pool_capacity = 2000
# Our Satoshi node:
peer = bitcoin-sol.airbitz.co:8334

[server]
query_endpoint = tcp://*:9091
heartbeat_endpoint = tcp://*:9092
block_publish_endpoint = tcp://*:9093
transaction_publish_endpoint = tcp://*:9094
publisher_enabled = false
log_requests = false
# Optional for encryption:
certificate_file = server.private
```

## `/etc/init/bs.conf`

```
#!upstart
description "libbitcoin-server"

start on (local-filesystems and net-device-up and runlevel [2345])
stop on runlevel [016]

chdir /home/bitcoin
respawn

script
    su bitcoin -c "bs bs.cfg > console.log"
end script

pre-stop script
    killall -SIGINT bs
end script
```

## `/etc/logrotate.d/bs`

```
/home/bitcoin/debug.log /home/bitcoin/error.log {
    rotate 7
    daily
    sharedscripts
    postrotate
        restart bs
    endscript
}
```

# Systemd machines

The latest versions of Ubuntu now use systemd instead of Upstart. For systems like these, the following unit file will start the server:

```
# /etc/systemd/system/bs.service

[Unit]
Description=libbitcoin server
After=network.target

[Service]
Type=simple
User=bitcoin
WorkingDirectory=/home/bitcoin
Restart=always
ExecStart=/usr/local/bin/bs bs.cfg

[Install]
WantedBy=multi-user.target
```

This file can be started by running `sudo systemctl start bs`, and can be set to auto-start when the server boots by running `sudo systemctl enable bs`.

The server's output can be viewed by running `sudo journalctl -u bs -o cat -f`. Adding the `bitcoin` user to the `systemd-journal` group will avoid the need for `sudo`.