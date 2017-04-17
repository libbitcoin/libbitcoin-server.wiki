The following node settings are implemented in the [libbitcoin-node](https://github.com/libbitcoin/libbitcoin-node) and exposed in both Bitcoin Node (BN) and Bitcoin Server (BS).
```ini
[node]
# The time period for block polling after initial block download, defaults to 1 (0 disables).
block_poll_seconds = 1
# The minimum fee per byte required for transaction acceptance, defaults to 1.
minimum_byte_fee_satoshis = 1
# Request that peers relay transactions, defaults to false.
relay_transactions = false
# Request transactions on each channel start, defaults to true.
refresh_transactions = true
```

#### block_poll_seconds
See initial block download [efficiency](Frequently-Asked-Questions#q-how-efficient-is-initial-block-download) and [why this is used](Frequently-Asked-Questions#q-why-does-the-node-not-use-a-more-advanced-block-download-design) and [configuring polling](Initial-Configuration#node).

#### minimum_byte_fee_satoshis
This controls both the limit accepted by the node and the relay level requested of its peers, to the extent supported. Any floating point value is valid. Setting this to 0 exposes the node to a low cost disk exhaustion attack.
 
#### relay_transactions
Requests that peers relay unconfirmed transactions. This should be disabled during initial block download. This is not supported at protocol levels below 70001. Additionally this support varies somewhat due to an incorrect initial implementation by the satoshi client, which was poorly documented and cloned by various forks.

#### refresh_transactions
This causes the node to request the mempool of each capable peer upon connection. This is automatically disabled when `relay_transactions` is false. A setting of true can help warm up the transaction pool quickly but is otherwise unimportant. Since the transaction pool is just the disk-based transaction store the node can be restarted with this setting disabled (immediately after warming up the pool), at which point the pool should remain primed.
