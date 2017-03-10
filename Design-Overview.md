#### Proactor Pattern
Bitcoin Node is built on the [libbitcoin-network](https://github.com/libbitcoin/libbitcoin-network) library, which employs on the [proactor pattern](https://en.wikipedia.org/wiki/Proactor_pattern) of asynchronous operation. The pattern allows for a high degree of asynchrony while minimizing thread consumption and eliminating the need to explicitly write threading code. [Boost ASIO](http://www.boost.org/doc/libs/1_58_0/doc/html/boost_asio/overview/core/async.html) provides the optimized cross platform proactor framework.

#### Protocol Isolation
Peer-to-peer network protocols are built in isolated classes derived from a common base protocol. A session is a set of connections that share a common set of protocols, such as incoming connections. The session attaches the version protocol to a channel and upon the completion of version negotiation (handshake) attaches protocols to implement session semantics. Protocols are associated with network version levels, allowing for configurable minimum and maximum protocol levels.

#### Zero Message Queue API
Bitcoin Server builds on Bitcoin Node by adding a blockchain query and notification API based on [ZeroMQ](http://zeromq.org). The API is conceptually similar to [bitcoind's JSON-RPC API](https://en.bitcoin.it/wiki/API_reference_(JSON-RPC)) and [Electrum's Stratum API](http://docs.electrum.org/en/latest/protocol.html).

#### Curve Security
Security for the API is provided by [CurveZMQ](http://curvezmq.org) which in turn relies on the [Sodium](libsodium.org) cryptographic library. Optional client and server authentication and packet-level privacy are provided using the flexible and highly-performant modern protocol with modern elliptic curve cryptography.

#### Blockchain Database
Bitcoin Server is built on [libbitcoin-blockchain](https://github.com/libbitcoin/libbitcoin-blockchain), a highly performant custom [memory-mapped file](https://en.wikipedia.org/wiki/Memory-mapped_file) database.

#### Bitcoin Consensus
Bitcoin Server can be built using either the [libbitcoin](https://github.com/libbitcoin/libbitcoin) or the [libbitcoin-consensus](https://github.com/libbitcoin/libbitcoin-consensus) implementation of Bitcoin Consensus rules.

#### Bitcoin Curve
The native libbitcoin consensus implementation uses [libsecp256k1](https://github.com/bitcoin/secp256k1) as does [libbitcoin-consensus](https://github.com/libbitcoin/libbitcoin-consensus).

#### Configurable
Bitcoin Server is highly configurable. A single configuration file controls most behaviors and scale factors, such as the number of threads used by various services.

#### Single File Objective
Bitcoin Server was designed for trivial deployment as a single file executable program on all major platforms. This simplifies deployment and maintenance of the application in production environments.
