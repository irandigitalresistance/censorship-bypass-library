# [Shadowsocks Go](https://github.com/shadowsocks/shadowsocks-go)

[Censorship Bypass Library](../../README.md#proxies) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Archived project**

This older edition of Shadowsocks has been retired. Its documentation can help you make sense of an old connection test, especially when newer apps no longer support the same features.

## What you need

A browser and, if available, an old test note. Keep the retired software offline.

## Getting started

1. Open the project’s GitHub page in a browser and read its retirement notice.
2. Choose a familiar public page. If you have an old note, use the same public page it mentions.

## Try it on your network

1. Open the public page with your regular browser on your current network.
2. Note the date and what loaded. Compare it with the older observation if available.

## What the result means

This checks the page’s current availability. The old software remains untested, and differences may reflect changes to the site or the network.

**When you finish**

Close the archive and keep any private details in the original note to yourself.

## Technical notes

### How it works

The archived Go edition had two programs. `shadowsocks-local` provided a SOCKS5 endpoint on the user’s computer and `shadowsocks-server` handled the onward connection. The project records a configuration format change in version `0.6.2`. Older notes can describe failures before any network traffic left the device.

### What to check

When reading a historical report, separate the program name, version and last completed stage. Distinguish a configuration parse error, a local connection refusal and a remote timeout. Leave the old configuration and all secrets out of the report.

### Example

A note saying “invalid configuration at startup” is evidence about that build’s input. A successful visit today establishes current page availability. Neither observation establishes whether the old server could reach the site.

## Original project

[Source code](https://github.com/shadowsocks/shadowsocks-go) · [Original README](https://github.com/shadowsocks/shadowsocks-go/blob/master/README.md)
