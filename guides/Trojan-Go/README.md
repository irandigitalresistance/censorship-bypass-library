# [Trojan-Go](https://github.com/p4gefau1t/trojan-go)

[Censorship Bypass Library](../../README.md#proxies) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

Trojan-Go can carry several requests over one connection. If that shared link drops, two pages can stop loading at the same time.

## What you need

Access to a trusted Trojan-Go service and a browser with two tabs.

## Getting started

1. Ask the service owner which app to use and whether it shares one connection across requests.
2. Get the app from its publisher, choose your assigned account and connect.
3. Choose two familiar public pages, such as a library’s opening hours and its events calendar.

## Try it on your network

1. Open one page in each tab a few seconds apart.
2. If either page stalls, check whether the other page and the app’s connection status changed at the same time.

## What the result means

Both pages stopping together is consistent with a shared interruption. A problem at a site hosting both pages could look the same.

**When you finish**

Close both tabs and end the test connection.

## Technical notes

### How it works

Trojan-Go can multiplex several logical streams over one underlying connection. When that feature is active, each stream carries its own data, but a reset of the shared connection can interrupt every stream using it. A browser tab can itself use several streams.

### What to check

Use the session details already available in the app to check whether multiplexing was active. Compare each tab’s first stall with the time of any reconnect event. If the app does not show which connection carried a request, leave that association unknown.

### Example

Two tabs stalling together just before a reconnect suggest a shared interruption. One tab returning `HTTP 404` while the other completes shows that a web server answered the first request. The status code concerns the requested resource.

## Original project

[Source code](https://github.com/p4gefau1t/trojan-go) · [Original README](https://github.com/p4gefau1t/trojan-go/blob/master/README.md)
