# [Xray-core](https://github.com/XTLS/Xray-core)

[Censorship Bypass Library](../../README.md#proxies) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

Some apps use Xray-core to send your requests through another computer. Your app can show a connection to that computer even if it cannot reach the page you asked for.

## What you need

An account with a trusted service that uses Xray-core and a browser.

## Getting started

1. Ask the service owner which app includes Xray-core for your device. The core runs inside that app.
2. Get the app from its official publisher and sign in with the account supplied to you.
3. Choose the assigned connection and start it. Pick a news page with today’s date.

## Try it on your network

1. Open the news page in the browser covered by the app.
2. Reload once and look for today’s headlines.

## What the result means

Seeing the change confirms that the browser received recent content. The app’s status alone only describes part of that journey.

**When you finish**

Close the page and restore the app’s original connection state.

## Technical notes

### How it works

Xray-core accepts an application connection on an inbound, applies routing rules and hands it to an outbound. The access log can show which connection the core accepted. The error log describes problems during processing. A browser can make separate connections for the article, images and scripts.

### What to check

If your app exposes these logs, compare the time of the page reload with the inbound and outbound labels and the first error that follows. Keep addresses and account identifiers out of shared notes. Logging can be disabled, so an empty log is inconclusive.

### Example

An accepted connection followed by a matching `dial timeout` means the core received the request and a later connection attempt timed out. The acceptance line alone cannot confirm that any headline arrived.

Technical reference · [Xray access and error logs](https://xtls.github.io/en/config/log.html)

## Original project

[Source code](https://github.com/XTLS/Xray-core) · [Original README](https://github.com/XTLS/Xray-core/blob/main/README.md) · [Further reading](https://xtls.github.io/en/)
