# [masque-go](https://github.com/quic-go/masque-go)

[Censorship Bypass Library](../../README.md#web-connections) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

This library lets an app send small packets of data through an intermediary, for example during a voice check. The app can connect to the intermediary even when no sound comes back.

## What you need

A supervised demonstration of an app that uses masque-go for a round-trip audio test.

## Getting started

1. Ask the app's developers or your course instructor for an audio demonstration that sends a test tone through this library.
2. Open the supplied demonstration and choose its sound check.
3. Lower the volume and select the sample tone.

## Try it on your network

1. Play the test tone once and look for the app's sent indicator.
2. Check whether the app reports a reply and whether you hear the tone return.

## What the result means

A returned tone shows data travelled both ways. If the app received a reply but you heard nothing, check the selected speaker.

**When you finish**

End the sound check and return the volume to its previous level.

## Technical notes

### How it works

masque-go implements `CONNECT-UDP`. An HTTP request asks a proxy to relay UDP datagrams for one destination. A successful HTTP response opens that association. Each sound sample still has to travel to the echo service and back, and UDP does not guarantee delivery or order.

### What to check

If the demonstration exposes counters, compare the HTTP response class, the number of test datagrams submitted and the number of matching replies. Use the same time window. A sent indicator can mean the local app merely queued the data.

### Example

For a one-for-one echo test, 18 distinct replies to 20 datagrams give a 90% return rate within the observation window. The two missing replies could reflect loss in either direction, late arrival or a delay at the echo service.

Technical reference · [UDP over HTTP (RFC 9298)](https://www.rfc-editor.org/rfc/rfc9298.html)

## Original project

[Source code](https://github.com/quic-go/masque-go) · [Original README](https://github.com/quic-go/masque-go/blob/master/README.md)
