Libbitcoin messages conform to a uniform message structure implemented using [ZeroMQ](http://zeromq.org). ZeroMQ imposes its own [structure](http://zguide.zeromq.org/page:all#Working-with-Messages) on messages, described at a high level below.

#### Frame
The fundamental unit of a message is a frame. A frame is a length-specified block of data.
```
[----frame-----]
```

#### Message
A message is a set of frames that make up an envelope and body.
```
[---envelope---]
[-----body-----]
```

#### Envelope
An envelope may contain addressing frames and an empty frame (delimiter) prior to the body.
```
[----route-----]
[--------------]
[-----body-----]
```

#### Libbitcoin Query Message
A libbitcoin query message (request and response) is a ZeroMQ message with a command frame and a payload frame.
```
[----route----]
[-------------]
[---command---]
[---payload---]
```

The full set of query commands and corresponding payloads makes up the libbitcoin [client-server interface](Client-Server-Interface).