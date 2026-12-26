# [WebTunnel](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/webtunnel)

[Censorship Bypass Library](../../README.md#relay-networks) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

WebTunnel connects Tor Browser to a computer that provides an entry into Tor. A normal web page on that computer can still open when its Tor service is unavailable.

## What you need

Tor Browser and an existing WebTunnel connection from a trusted source. WebTunnel is a part of that connection and has no separate browser icon.

[Tor Browser downloads](https://www.torproject.org/download/) · [Tor connection check](https://check.torproject.org/)

## Getting started

1. Use the Tor Project download page to install the browser on your device. You will need the connection details your service supplied.
2. Open the official browser and review your saved connection. Check that its type is WebTunnel. There is no need to display or share the address.
3. Start the saved connection. Wait to see whether Tor Browser reaches its regular start page.

## Try it on your network

1. In that browser, visit check.torproject.org and read the result.
2. Check that the saved connection is still the one you selected. If the browser used something else, leave the WebTunnel result undecided.

## What the result means

The check page can confirm a visit through Tor. It cannot tell which bridge the browser used or prove that a particular server is generally available.

**When you finish**

Close the session. Keep your saved connection details private.

## Technical notes

### How it works

WebTunnel uses an HTTP Upgrade exchange to move from a web request to a persistent two-way connection. The web service, the upgraded connection to the bridge and Tor’s own circuit are distinct stages. A normal web response from the same host exercises only its web service.

### What to check

For the saved connection, compare the selected transport label, any connection error before Tor becomes ready and the final Tor check. If the browser reports a different active transport or offers no confirmation, keep the WebTunnel result unknown. Leave private bridge details out of the report.

### Example

A normal `HTTP 200` when viewing a public page confirms that a web server answered that request. It provides no evidence of an upgrade. A successful Tor check confirms a Tor path for the check but cannot identify its entry method on its own.

Technical reference · [Tor Project’s overview of WebTunnel](https://blog.torproject.org/introducing-webtunnel-evading-censorship-by-hiding-in-plain-sight/)

## Original project

[Source code](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/webtunnel) · [Original README](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/webtunnel/-/blob/main/README.md) · [Further reading](https://support.torproject.org/tor-browser/encountering-issues/troubleshooting/)
