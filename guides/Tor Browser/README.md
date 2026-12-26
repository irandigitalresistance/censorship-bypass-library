# [Tor Browser](https://gitlab.torproject.org/tpo/applications/tor-browser)

[Censorship Bypass Library](../../README.md#relay-networks) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**App or utility**

Tor Browser sends your browsing through a series of computers run by volunteers. It can connect successfully even if a particular website still asks for an extra check or refuses a visit.

## What you need

A supported computer or Android device and permission to install a browser. This check uses a public page and needs no personal account.

[Get Tor Browser](https://www.torproject.org/download/) · [Tor connection check](https://check.torproject.org/)

## Getting started

1. Use the Tor Project download page to choose your device and language. Open the downloaded installer or the official app listing.
2. Start Tor Browser, select Connect and wait for its home page. Keep the default settings for this check.

## Try it on your network

1. Type check.torproject.org into Tor Browser’s address bar. Read the message about the current browser.
2. Open a public article you already know. Check that the headline and the article text both load.

## What the result means

If the check page confirms Tor but the article asks for an extra check, the browser did connect. A particular site can make its own decision about a visit.

**When you finish**

Close Tor Browser when you finish. Other browsers on your device keep their own connections.

## Technical notes

### How it works

Tor Browser separates traffic according to the top-level site in the address bar. Different sites can use different Tor circuits even in the same window. Each site also decides which requests to accept, and an embedded image or script may depend on another service.

### What to check

Compare three outcomes in the same session. Did the Tor check succeed, did the article’s main document arrive, and did the embedded content load? If a site shows a challenge or a status code, record that message without cookies, addresses or circuit details.

### Example

A successful Tor check followed by `HTTP 429` on the article means the responding service applied a rate limit. Other visitors may share the same exit address. The response alone cannot establish which rate-limit rule applied.

Technical reference · [Site isolation in Tor Browser](https://support.torproject.org/tor-browser/features/managing-identities/)

## Original project

[Source code](https://gitlab.torproject.org/tpo/applications/tor-browser) · [Original README](https://gitlab.torproject.org/tpo/applications/tor-browser/-/blob/tor-browser-160.0a1-17.0-2/README.md) · [Further reading](https://support.torproject.org/tor-browser/getting-started/first-launch/)
