[CurveZMQ](http://curvezmq.org/) is used for client/server authentication. The [bx cert-new](https://github.com/libbitcoin/libbitcoin-explorer/wiki/bx-cert-new) command can be used to generate certificates.

### Server certificate creation

On Linux/OSX, issue the following commands:

``` sh
$ mkdir -p /path/to/certificates
$ cd /path/to/certificates
$ bx cert-new server.private
$ bx cert-public server.private server.public
```

To use it, edit the configuration file (default is `/usr/local/etc/libbitcoin/bs.cfg`):

``` ini
[server]
# The path to the ZPL-encoded server private certificate file.
certificate_file = /path/to/certificates/server.private
```

Publish `server.public` to potential clients. The public certificate can be used to verify the identity of the server and to secure communications with the server.

### Limiting access

If you wish to allow authorised clients only, create a directory to store their public certificates:

``` sh
$ mkdir -p /path/to/certificates/clients
```

Then enable them in the configuration file:

``` ini
[server]
# The directory for ZPL-encoded client public certificate files, allows anonymous clients if not set.
client_certificates_path = /path/to/certificates/clients
```