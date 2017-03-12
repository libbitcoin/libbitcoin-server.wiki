The bx cert-new and cert-public commands can be used to generate certificates.

# Server certificate creation

On Linux/OSX, issue the following commands:

```
$ mkdir -p /path/to/certificates
$ cd /path/to/certificates
$ bx cert-new > server.private
$ cat server.private | bx cert-public > server.public
```

```
$ cat server.private
JTKVSB%%)wK0E.X)V>+}o?pNmC{O&4W4b!Ni{Lh6
```

```
$ cat server.public
rq:rM>}U?@Lns47E1%kR.o@n%FcmmsL/@{H8]yf7
```

To use it, edit the configuration file (default is /usr/local/etc/libbitcoin/bs.cfg):

```
[server]
# The Z85-encoded private key of the server, enables secure endpoints.
server_private_key = JTKVSB%%)wK0E.X)V>+}o?pNmC{O&4W4b!Ni{Lh6
```

Publish the value of public-key from the server certificate file.

```
[server]
# Allowed Z85-encoded public key of the client, multiple entries allowed.
client_public_key = rq:rM>}U?@Lns47E1%kR.o@n%FcmmsL/@{H8]yf7
```

If the public-key value contains a # character you should discard the key and generate another. Clients (including Bitcoin Explorer) may be unable to configure the value in a settings file if this character is present.

The server's public key is used to verify the identity of the server and to secure communications with the server. The block and transaction publish endpoints are not protected by transport security. Bitcoin Explorer accepts a server public key as a configuration setting.

# Limiting access

To allow only authorized clients the server must first be configured with a certificate as described above. Then create a directory to store authorized client public certificates.

```
$ mkdir -p /path/to/certificates/clients
```
Then configure its use similar to above, but add additional entries as needed.

```
[server]
# Allowed Z85-encoded public key of the client, multiple entries allowed.
client_public_key = rq:rM>}U?@Lns47E1%kR.o@n%FcmmsL/@{H8]yf7
# sample second public key
#client_public_key = rq:rM>}U?@Lns47E1%kR.o@n%FcmmsL/@{H8]yf7
# Allowed client IP address, multiple entries allowed.
client_address = 127.0.0.1
# sample second client address
#client_address = 192.168.1.2
```

With this path configured all clients must use a private certificate that corresponds to a public certificate in the directory (in addition to the server's public key). Bitcoin Explorer accepts a client private certificate path as a configuration setting.

Client certificates are used to restrict access to the server. A client certificate is not required in order to encrypt traffic. For that a server certificate alone is sufficient. Then configure its use.
