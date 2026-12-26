# [Outline Tunnel Server](https://github.com/OutlineFoundation/tunnel-server)

[Censorship Bypass Library](../../README.md#proxies) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Server or shared service**

An Outline server carries requests for people who share a private service. They may stay connected to the server even when it loses its internet connection.

## What you need

A personal invitation from a trusted Outline server owner and the Outline Client app.

[Outline Client](https://getoutline.org/get-started/)

## Getting started

1. Ask the server owner for your private invitation. Keep the access key to yourself.
2. On the official Outline page, choose Outline Client for your device.
3. Open the invitation in the client, select the named server and tap Connect.

## Try it on your network

1. Check that the client shows the selected server as connected.
2. Open a public news page and look for a recent story and its date.

## What the result means

A recent page is evidence of a working transfer. If only the client shows a connection, the server’s own internet access may need checking.

**When you finish**

Return Outline Client to its original state and close the test page.

## Technical notes

### How it works

Outline’s `outline-ss-server` relays traffic and can publish measurements to Prometheus. Multiple users can share one listening port. A connection count for that port can therefore include unrelated activity. A cumulative byte counter measures volume over the lifetime of a process.

### What to check

If the operator already collects metrics, compare two samples of the same byte counter with identical labels and direction. Ask whether the service restarted between them. Use a test account total if available and leave access keys and raw labels private.

### Example

A counter rising from 8 to 11 MiB over 6 seconds averaged 0.5 MiB per second across the measured traffic. A fall from 11 to 1 after a restart starts a new measurement interval.

Technical reference · [Prometheus counters and gauges](https://prometheus.io/docs/concepts/metric_types/)

## Original project

[Source code](https://github.com/OutlineFoundation/tunnel-server) · [Original README](https://github.com/OutlineFoundation/tunnel-server/blob/master/README.md)
