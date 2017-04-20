# Version 3.1.0

### WARNING
These binaries are provided for your convenience. We cannot and do not guarantee that they will not lose your money or compromise your privacy. You are free to inspect the source code and build it yourself. **By downloading a binary copy of BS you accept all responsibility for its use and behavior.**

### Download
Each download is a single executable file.

| OS | File | Bytes |
|----|------|-------|
|![linux](https://github.com/libbitcoin/libbitcoin-server/wiki/linux.png) | [`bs-linux-x64`](https://github.com/libbitcoin/libbitcoin-server/releases/download/v3.1.0/bs-linux-x64) | `4,341,448` |
|![osx](https://github.com/libbitcoin/libbitcoin-server/wiki/osx.png) | [`bs-osx-x64`](https://github.com/libbitcoin/libbitcoin-server/releases/download/v3.1.0/bs-osx-x64) | `5,720,352` |
|![windows](https://github.com/libbitcoin/libbitcoin-server/wiki/windows.png) | [`bs-windows-x64.exe`](https://github.com/libbitcoin/libbitcoin-server/releases/download/v3.1.0/bs-windows-x64.exe) | `55,207,040` |

### Integrity Validation
Validate the integrity of the download by calculating a SHA-256 hash of the file and comparing the result to that in the signed message below. If you do not have a previously verified version of [BX](https://github.com/libbitcoin/libbitcoin-explorer/wiki) you can use any local or online [hash computer](http://onlinemd5.com) to calculate the hash values.

```
-----BEGIN PGP SIGNED MESSAGE-----
Hash: SHA256

# Bitcoin Server v3.1.0

$ bx base16-encode < bs-linux-x64 | bx sha256
75b0ab890b1fb2d837db132430403ec4c5284da3089f5da3165edf04f4411ee8

$ bx base16-encode < bs-osx-x64 | bx sha256
538a212552f10ed70c91b3f792357d658aa84810854d326e0660627bce4e8210

$ bx base16-encode < bs-windows-x64.exe | bx sha256
cdca33fd6007ac30bb88c08af5d184fa3bd8d07246aea1070a771236392d9d43

-----BEGIN PGP SIGNATURE-----
Version: GnuPG v2.0.22 (GNU/Linux)

iQEcBAEBCAAGBQJY+GZ7AAoJEDzYwH8LXOFO+XkH/jwUNWp4D869c/pTjFMgiVWc
zuiLQ+6zhlt55iaOnWXxDm6AWLTARWyV/kvtub1ZsszXh4wMBEqiRPe82BMWNBpz
rT4bQSfofcKT/v2T3zrEcbm7eMClkcmajUc5WhNxGbvLq7OHhLhuiBXb9vQCdVRO
c1lUrx+uzdPniWoCnIpjmbIYhOHieazwIUJ0g3N15SJqayDmi5oxSSpYgZANWdtb
xUf2Xh9iSrSsxXgwXIKnnSuT3245s5ABausCJn6shYdYZSbJw5fCOvw0nCIXLWna
7gAiA/V/BlZc+tKTBoGIc6OCvHsMF7FKCcxVJwDOj+N6zrtlIxx+0aFpFxtnvB8=
=5yBe
-----END PGP SIGNATURE-----
```

### Origin Validation
Validate the origin of the download by verifying the [PGP signature](http://en.wikipedia.org/wiki/Pretty_Good_Privacy) on the message containing the hashes (above). The message was signed by [evoskuil](https://twitter.com/evoskuil), which can be verified using the following public key. See also the [MIT Public Key Server](https://pgp.mit.edu/pks/lookup?op=get&search=0x3CD8C07F0B5CE14E).

```
-----BEGIN PGP PUBLIC KEY BLOCK-----
Version: GnuPG v1.4.14 (GNU/Linux)

mQENBFLWPEoBCACfsNbsREA7RMRZmMD/a4eG2GYUlfjSjqI8d49tBhUTzM29hJ7F
gKbhNa62MFxUV3BA7Gg7t3JJj3zTXDzTg9FQVCZVlw1BlLPGTA6yYf5tQEY8h/z9
1wsoHDV9DQUl1ElpqaAYdMzdk6x1fuKQyP6kxKevtSO3BOkIrypJ7REeRlvOeHXb
WxeL+Ih07mvBCXG86SmEFYAGPmq5/0yIICc4cMNvh/Cf2BRI+9s40n2lCX9YIecF
rVxdtBZ3QWiOF2oRFBKplfuTPOUFker+owQgFFsFiRmgjLOtMOZkeGH8ctLT0zWn
CRVWvXwNkU3lueEp/uMPQdtVpBZFGL7DAgPvABEBAAG0H0VyaWMgVm9za3VpbCA8
ZXJpY0B2b3NrdWlsLm9yZz6JAT8EEwECACkFAlLWPEoCGw8FCQs2vfYHCwkIBwMC
AQYVCAIJCgsEFgIDAQIeAQIXgAAKCRA82MB/C1zhTjXqB/9K1EPQ/wt+Yd0bEjfd
YjO8Wb5cHAU14Lo7ElDV3JY/wGtZV9lELEJZyIIKTJ/FWJMt0fpPsnzkHh4XTbC9
cM6U0ujMVb2u+MbdaEpEvlsMomJtBzFehwLu+RcQlftPYKpPwMLT8NNJcBQbUJKP
/Ko5F5SlOGa/cEkWbKStiI6BDH9d2oOGMnULvSll4RryqQON2VVU5+gB+ebBUZPS
32HBPxGNrAbiBm5qPFEO6CHqFld7QHhRc3uO/33rzGZBxcuq7BdNr/3p6TfVK59d
tJ/XzF/74qCF2pEDedGGEr6dwYGMgeZNLapclCbfTnHJhYWzDuwMfR/1X4nwRCCM
0Ud0
=xE34
-----END PGP PUBLIC KEY BLOCK-----
```