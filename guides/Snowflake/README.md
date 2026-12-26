# [Snowflake](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/snowflake)

[Censorship Bypass Library](../../README.md#relay-networks) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

With Snowflake, a volunteer’s device briefly helps your browser connect to Tor. If the volunteer goes offline, you may notice a pause, much like a call breaking up when someone loses their signal.

## What you need

Tor Browser and an existing Snowflake connection you are allowed to use. The volunteer browser extension serves a different purpose. A reader does not need to run it.

[Tor Browser downloads](https://www.torproject.org/download/)

## Getting started

1. Get Tor Browser for your device from the Tor Project and open the installed browser.
2. Open the official Tor Browser on your device. In its connection settings, check whether your saved connection identifies Snowflake.
3. If it does, start that connection and give it time to finish. If another connection is selected, this check would describe that other connection.

## Try it on your network

1. Open a short public article and read the headline.
2. A minute later, follow a link to a different article on the same site. Note whether the second page loads without another connection screen.

## What the result means

Two page loads show the session worked at those two moments. A pause could come from the volunteer, your own connection or the website. It cannot identify the cause by itself.

**When you finish**

Close the browser and leave the original settings in place.

## Technical notes

### How it works

Snowflake uses a broker to introduce a client to a volunteer proxy. They establish a WebRTC connection, and the proxy relays data toward a Tor bridge. The broker coordinates matching. The volunteer connection can change during a session, and the browser may stay open throughout.

### What to check

If status information is available, distinguish waiting for a match, establishing the WebRTC connection and Tor becoming ready. Compare the time of any reconnect indication with the delay before the second article appeared. Do not collect volunteer addresses or connection descriptions.

### Example

If the second page takes 12 seconds and the app shows a reconnect for 8 of them, those intervals overlap. The overlap is evidence of a disruption during the request. It cannot tell you whether the volunteer left or another part of the path failed.

Technical reference · [Snowflake components](https://support.torproject.org/anti-censorship/what-is-snowflake/)

## Original project

[Source code](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/snowflake) · [Original README](https://gitlab.torproject.org/tpo/anti-censorship/pluggable-transports/snowflake/-/blob/main/README.md) · [Further reading](https://snowflake.torproject.org/)
