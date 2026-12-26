# [TUIC](https://github.com/tuic-protocol/tuic)

[Censorship Bypass Library](../../README.md#proxies) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Protocol specification**

TUIC describes how a connection app and a relay exchange data. If they use different versions of the rules, a page may never load.

## What you need

A trusted service that offers a TUIC demonstration and lists the versions it supports.

## Getting started

1. Ask the service owner for access to a demonstration and the name of the app to use. TUIC itself is a document.
2. Open the demonstration connection in the supplied app and view its details.
3. Compare the TUIC version with the one listed by the service.

## Try it on your network

1. Check whether the app reports a connection.
2. Open the service's test page in the app and check for the expected text.

## What the result means

Seeing the text confirms that the page loaded. If the versions differ, mention that to the service owner before drawing conclusions about your network.

**When you finish**

Close the page and the connection details. The specification itself needs no installation.

## Technical notes

### How it works

TUIC describes how two implementations exchange commands over QUIC. In version 5, `Connect` requests a TCP stream and `Packet` carries UDP data. The version of the app, the TUIC protocol version and the negotiated QUIC version are three separate identifiers.

### What to check

Ask the operator which TUIC version each end supports. If the client reports it, note whether QUIC connected, whether the service accepted the session and whether the page returned data. Record the test page’s transport only if the service confirms it.

### Example

A client release called 2.1 can implement TUIC 5. A successful page test over a confirmed TCP stream establishes that one stream worked. UDP delivery remains unmeasured, even though QUIC itself uses UDP.

Technical reference · [TUIC command specification](https://github.com/tuic-protocol/tuic/blob/master/SPEC.md)

## Original project

[Source code](https://github.com/tuic-protocol/tuic) · [Original README](https://github.com/tuic-protocol/tuic/blob/master/README.md)
