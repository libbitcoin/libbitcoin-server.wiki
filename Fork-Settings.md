The following consensus fork settings are implemented in the [libbitcoin-blockchain](https://github.com/libbitcoin/libbitcoin-blockchain) and exposed in both Bitcoin Node (BN) and Bitcoin Server (BS). Enabling a fork causes the node to validate blocks and transactions using the associated rule change once the fork has activated. BIP68, BIP112 and BIP113 support added in **version 3.3**. Retarget ([regtest](Regtest-Configuration)), BIP141, BIP143 and BIP147 support added in **version 3.4**.
```ini
[fork]
# Allow minimum difficulty blocks, defaults to false (use true for testnet).
easy_blocks = false
# Retarget difficulty, defaults to true (use false for regtest).
retarget = true
# Add pay-to-script-hash processing, defaults to true (soft fork).
bip16 = true
# Disallow collision of unspent transaction hashes, defaults to true (soft fork).
bip30 = true
# Require coinbase input includes block height, defaults to true (soft fork).
bip34 = true
# Require strict signature encoding, defaults to true (soft fork).
bip66 = true
# Add check locktime verify op code, defaults to true (soft fork).
bip65 = true
# Assume bip34, bip65, and bip66 activation if enabled, defaults to true (hard fork).
bip90 = true
# Add relative locktime enforcement, defaults to true (soft fork).
bip68 = true
# Add check-sequence-verify op code, defaults to true (soft fork).
bip112 = true
# Use median time past for locktime, defaults to true (soft fork).
bip113 = true
# Segregated witness consensus layer, defaults to true (soft fork).
bip141 = true
# Version 0 transaction digest, defaults to true (soft fork).
bip143 = true
# Prevent dummy value malleability, defaults to true (soft fork).
bip147 = true
```

#### easy_blocks
See [testnet differences](https://en.bitcoin.it/wiki/Testnet#Differences).

#### retarget
See [regression test mode](https://en.bitcoin.it/wiki/Regression_test_mode).

#### bip16
See [BIP16](https://github.com/bitcoin/bips/blob/master/bip-0016.mediawiki).

#### bip30
See [BIP30](https://github.com/bitcoin/bips/blob/master/bip-0030.mediawiki).

#### bip34
See [BIP34](https://github.com/bitcoin/bips/blob/master/bip-0034.mediawiki).

#### bip66
See [BIP66](https://github.com/bitcoin/bips/blob/master/bip-0066.mediawiki).

#### bip65
See [BIP65](https://github.com/bitcoin/bips/blob/master/bip-0065.mediawiki).

#### bip90
See [BIP90](https://github.com/bitcoin/bips/blob/master/bip-0090.mediawiki).

#### bip68
See [BIP68](https://github.com/bitcoin/bips/blob/master/bip-0068.mediawiki).

#### bip112
See [BIP112](https://github.com/bitcoin/bips/blob/master/bip-0112.mediawiki).

#### bip113
See [BIP113](https://github.com/bitcoin/bips/blob/master/bip-0113.mediawiki).

#### bip141
See [BIP141](https://github.com/bitcoin/bips/blob/master/bip-0141.mediawiki), must also set `[network].services = 9`.

#### bip143
See [BIP143](https://github.com/bitcoin/bips/blob/master/bip-0143.mediawiki), must also set `[network].services = 9`.

#### bip147
See [BIP147](https://github.com/bitcoin/bips/blob/master/bip-0147.mediawiki), must also set `[network].services = 9`.
