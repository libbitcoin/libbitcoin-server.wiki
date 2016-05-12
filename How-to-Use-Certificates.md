[CurveZMQ](http://curvezmq.org/) is used for client/server authentication. The [bx cert-new](https://github.com/libbitcoin/libbitcoin-explorer/wiki/bx-cert-new) command can be used to generate certificates.

### Server certificate creation

On Linux/OSX, issue the following commands:

``` sh
$ mkdir -p /path/to/certificates
$ cd /path/to/certificates
$ bx cert-new server.private
```
```sh
$ cat server.private
#   ****  Generated on 2015-02-16 01:23:56 by CZMQ  ****
#   ZeroMQ CURVE **Secret** Certificate
#   DO NOT PROVIDE THIS FILE TO OTHER USERS nor change its permissions.

metadata
curve
    public-key = "rq:rM>}U?@Lns47E1%kR.o@n%FcmmsL/@{H8]yf7"
    secret-key = "JTKVSB%%)wK0E.X)V>+}o?pNmC{O&4W4b!Ni{Lh6"
```

To use it, edit the configuration file (default is `/usr/local/etc/libbitcoin/bs.cfg`):

``` ini
[server]
# The path to the ZPL-encoded server private certificate file.
certificate_file = /path/to/certificates/server.private
```

Publish the value of `public-key` from the server certificate file.

```ini
public-key = "rq:rM>}U?@Lns47E1%kR.o@n%FcmmsL/@{H8]yf7"
```

If the `public-key` value contains a `#` character you should discard the key and generate another. Clients (including Bitcoin Explorer) may be [unable to configure](https://github.com/libbitcoin/libbitcoin/issues/386) the value in a settings file if this character is present.

The server's public key is used to verify the identity of the server and to secure communications with the server. If a client does not use the public key it will be denied access to the query and heartbeat endpoints. The block and transaction publish endpoints are not protected by transport security. [Bitcoin Explorer](https://github.com/libbitcoin/libbitcoin-explorer/wiki/Configuration-Settings) accepts a server public key as a configuration setting.

### Limiting access

To allow only authorised clients the server must first be configured with a certificate as described above. Then create a directory to store authorized client public certificates.

``` sh
$ mkdir -p /path/to/certificates/clients
```

Then configure its use.

``` ini
[server]
# The directory for ZPL-encoded client public certificate files, allows anonymous clients if not set.
client_certificates_path = /path/to/certificates/clients
```

With this path configured all clients must use a private certificate that corresponds to a public certificate in the directory (in addition to the server's public key). [Bitcoin Explorer](https://github.com/libbitcoin/libbitcoin-explorer/wiki/Configuration-Settings) accepts a client private certificate path as a configuration setting.

Client certificates are used to restrict access to the server. A client certificate is not required in order to encrypt traffic. For that a server certificate alone is sufficient.

### Dual Use

A single server [cannot currently](https://github.com/libbitcoin/libbitcoin-server/issues/176) be configured for both secured and unsecured connections.