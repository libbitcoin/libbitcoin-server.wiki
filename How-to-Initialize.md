Execute the following command initialize the blockchain directory structure.

```sh
$ bs --initchain
```
The following files will be created in the `blockchain` directory.
* blocks_lookup
* blocks_rows
* history_lookup
* history_rows
* spends
* stealth_index
* stealth_rows
* txs

The file `db-lock` will appear in the directory after server startup. When a node or server starts it gains cooperative exclusive access to the database by using this file as a inter-process mutex. The presence of this file does not indicate an active lock or a failure. The file may be deleted when the database is closed, without consequence.

Use the `node.blockchain_path ` [configuration setting](Configuration-Settings) to specify the blockchain location.

The `--initchain` command will fail if the `blockchain` directory already exists.

To replace the blockchain either delete the directory or move the configured location.