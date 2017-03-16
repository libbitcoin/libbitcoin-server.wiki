Q: What is Libbitcoin?
> A: Libbitcoin is a Bitcoin development toolkit in C++. Included with the toolkit are three console applications: Bitcoin Server (BS), Bitcoin Node (BN) and Bitcoin Explorer (BX).

Q: What is Bitcoin Server?
> A: BS is a Bitcoin full node and query server, built on [libbitcoin-node](https://github.com/libbitcoin/libbitcoin-node) and [libbitcoin-protocol](https://github.com/libbitcoin/libbitcoin-protocol). It is conceptually similar to [Electrum Server](https://github.com/spesmilo/electrum-server) except that its query interface is more generalized and it incorporates its own full node (in contrast to Electrum's use of Bitcoin Core). By default BS indexes every payment address (and stealth payment) in the entire blockchain. BS is a console application implemented as a thin command line and configuration settings wrapper around the [libbitcoin-server](https://github.com/libbitcoin/libbitcoin-server) development library. As such it provides developers with a complete implementation example.

Q: What is Bitcoin Node?
> A: BN is a Bitcoin full node, built on [libbitcoin-network](https://github.com/libbitcoin/libbitcoin-network) and [libbitcoin-blockchain](https://github.com/libbitcoin/libbitcoin-blockchain). It is conceptually similar to [bitcoind](https://en.bitcoin.it/wiki/Bitcoind) and was the first implementation of Bitcoin not forked from the Satoshi Client. BN is a console application implemented as a thin command line and configuration settings wrapper around the [libbitcoin-node](https://github.com/libbitcoin/libbitcoin-node) development library. As such it provides developers with a complete implementation example.

Q: What is Bitcoin Explorer?
> A: BX is a Bitcoin utility application, built on [libbitcoin](https://github.com/libbitcoin/libbitcoin) (system), [libbitcoin-network](https://github.com/libbitcoin/libbitcoin-network) and [libbitcoin-client](https://github.com/libbitcoin/libbitcoin-client). It is conceptually similar to [Pybitcointools](https://github.com/vbuterin/pybitcointools), though with a much larger set of capbilities. BX is a console application implemented as a thin command line and configuration settings wrapper around the [libbitcoin-node](https://github.com/libbitcoin/libbitcoin-explorer) development library. As such it provides developers with complete implementation examples for each of its 80+ console commands. Extensive [online documentation](https://github.com/libbitcoin/libbitcoin-explorer/wiki) and integrated [command line help](https://github.com/libbitcoin/libbitcoin-explorer/wiki/bx-help) is available. BX can be used to query the blockchain via BS and to generate certificates for BS.

Q: What platforms are supported?
> A: All Libbitcoin libraries and console applications are regularly tested on Windows, Linux and OSX.

Q: Are installers available?
> A: Yes, all libraries include a configurable Linux/Unix/OSX script that downloads, builds and installs the target library and all dependencies (external dependencies as directed). The installer may be pointed at a `--prefix` directory in which case `sudo` is not required. There is no Windows install script (though detailed build instructions are available). For more information see [server](Build-BS), [node](https://github.com/libbitcoin/libbitcoin-node/wiki/Build-BN), [explorer](https://github.com/libbitcoin/libbitcoin-explorer/wiki/Build-BX).

Q: Are pre-built binaries available?
> A: Yes, each release is accompanied by binaries for each of the three console applications on each of the supported platforms (see: [server](Download-BS), [node](https://github.com/libbitcoin/libbitcoin-node/wiki/Download-BN), [explorer](https://github.com/libbitcoin/libbitcoin-explorer/wiki/Download-BX)). These binaries are portable, statically-linked, single file, native, signed executables that do not require elevated privilege. There is no installation process and the use of the binaries does not modify the platform apart from writing console standard output, blockchain files and log files. Deployment is as simple as copying the binary.

Q: Are 32 bit platforms supported?
> Yes, however we currently restrict complete builds of [libbitcoin-database](https://github.com/libbitcoin/libbitcoin-database) to 64 bit. This is necessary because of the use of memory-mapped file storage for the blockchain. Some 32 bit systems do not provide sufficient address space.

Q: What are the build dependencies?
> A: All libraries have a dependency on [secp256k1](https://github.com/bitcoin-core/secp256k1) and [Boost](http://www.boost.org/). The client-server libraries (protocol, client, explorer, server) also have a [libzmq](http://zeromq.org) dependency.

Q: What Bitcoin peer-to-peer (P2P) network protocol level does the node operate at?
> A: BS is built on BN, which in turn is built on the [libbitcoin-network](https://github.com/libbitcoin/libbitcoin-network) configurable protocol library. Version 3.0 is supports P2P protocols in the following range: [31402-70013]. The node supports all intervening levels and though simple configuration of these values can target a narrower range (always negotiating the highest level supported by a given peer).