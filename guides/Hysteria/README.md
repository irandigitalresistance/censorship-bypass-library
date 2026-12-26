# [Hysteria](https://github.com/HyNetworks/hysteria)

[Censorship Bypass Library](../../README.md#proxies) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

Hysteria carries your app’s traffic through a shared server. A small page may open quickly on an unstable connection while a larger download stops halfway.

## What you need

A trusted Hysteria 2 service and a small public file with a listed size, such as a library brochure.

## Getting started

1. Ask the service owner for a personal account and the official page of a compatible Hysteria 2 app.
2. Open the app, select the assigned account and start the connection.
3. Note the published file size and choose a folder for a temporary copy.

## Try it on your network

1. Check the app’s connection status on your usual network.
2. If connected, download the file once and compare its size with the published figure.

## What the result means

A matching size is a basic check that the transfer finished. A failed connection could reflect the network, the server or incompatible software.

**When you finish**

Delete only the temporary copy and restore the app’s original connection state.

## Technical notes

### How it works

Hysteria 2 uses QUIC over UDP. For a TCP transfer, QUIC carries an ordered stream and can retransmit missing data. Establishing the QUIC connection, authenticating the session and completing a file transfer are separate milestones.

### What to check

For the same file version, record the expected bytes, the bytes actually saved and the time from the first byte to completion. Divide useful bytes by elapsed seconds to estimate application throughput. Exclude a cached copy or a resumed download from this calculation.

### Example

A complete 4 MiB download in 8 seconds delivers 0.5 MiB per second. A transfer that stops at 3 MiB reached 75% of the expected size. Record it as incomplete even if the session indicator stayed green.

Technical reference · [Hysteria 2 protocol](https://v2.hysteria.network/docs/developers/Protocol/)

## Original project

[Source code](https://github.com/HyNetworks/hysteria) · [Original README](https://github.com/HyNetworks/hysteria/blob/master/README.md) · [Further reading](https://v2.hysteria.network/)
