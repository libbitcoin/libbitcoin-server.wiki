**These are preliminary packages for the libbitcoin/version2 branch.**

#### Ubuntu Xenial (16.04)

Add the official libbitcoin repository to your sources:
```
$ sudo su
# echo "deb http://libbitcoin.org/ubuntu xenial main" >> /etc/apt/sources.list
```
Download and add the public key to the APT keyring:
```sh
$ wget https://libbitcoin.org/ubuntu/Release.key
$ sudo apt-key add Release.key
$ sudo apt-get update
```
You can now install any of the libbitcoin packages:
```sh
$ sudo apt-get install libbitcoin-server
```

#### Debian Jessie (8.0)

Add the extra package apt-transport-https:
```sh
$ sudo apt-get install apt-transport-https
```
Add the official libbitcoin repository to your sources:
```
$ sudo su
# echo "deb http://libbitcoin.org/public jessie main" >> /etc/apt/sources.list
```
Download and add the public key to the APT keyring:
```sh
$ wget https://libbitcoin.org/public/Release.key
$ sudo apt-key add Release.key
$ sudo apt-get update 
```
You can now install any of the libbitcoin packages:
```sh
$ sudo apt-get install libbitcoin-server
```
