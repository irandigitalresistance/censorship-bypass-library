# [V2Ray Core](https://github.com/v2fly/v2ray-core)

[Censorship Bypass Library](../../README.md#proxies) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

V2Ray Core helps apps send data through different connections. A browser can work while another app on the same device cannot refresh its content.

## What you need

Access to a trusted V2Ray service, a browser and a news reader.

## Getting started

1. Ask the service administrator for a personal account and an approved app that includes V2Ray Core.
2. Get that app from its publisher, select your account and start the connection.
3. Choose a public news source that you can read in both your browser and your news reader.

## Try it on your network

1. Open a recent headline in the browser.
2. Refresh the news reader on the same network and look for that headline.

## What the result means

If only one app updates, check whether the other refreshes on a schedule. The difference alone cannot tell you where a connection failed.

**When you finish**

Close the article and stop the connection you started for this check.

## Technical notes

### How it works

V2Ray evaluates routing rules in order. A rule can match the incoming connection label, destination or network type and select an outgoing connection. A news app may fetch a separate feed from a different host even when it shows the same stories as the website.

### What to check

Where the app shows routing information, compare the input and output labels (`inboundTag` and `outboundTag`) for the two refreshes. Also check the feed’s publication time. A cached feed may produce no new request at all.

### Example

If the browser and reader both receive `HTTP 200` but the feed was generated an hour earlier, the missing headline is consistent with publication lag. If the reader never made a request, its network path remains untested.

Technical reference · [V2Ray routing rules](https://www.v2fly.org/en_US/config/routing.html)

## Original project

[Source code](https://github.com/v2fly/v2ray-core) · [Original README](https://github.com/v2fly/v2ray-core/blob/master/README.md) · [Further reading](https://www.v2fly.org/en_US/)
