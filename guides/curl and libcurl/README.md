# [curl and libcurl](https://github.com/curl/curl)

[Censorship Bypass Library](../../README.md#network-measurement) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**App or utility**

curl can ask for a page without opening a browser. If a browser shows a saved copy, a fresh request with curl can help you see whether the site is answering right now.

## What you need

A Mac with the Terminal app and an internet connection. This example uses the copy of curl that comes with macOS. You do not need a developer account.

## Getting started

1. Open Spotlight, type Terminal and open the app. It is a window where you can type a request.
2. Enter `curl --version` and press Return. If you see a version number, the tool is ready.

## Try it on your network

1. Enter `curl https://example.com/` and press Return. Look for the words “Example Domain” in the text that appears.
2. Open example.com in a browser on the same connection. Compare the heading with the words in Terminal.

## What the result means

Matching words show that curl received the sample page. If you only see an error, keep its wording for your own notes. One failed request cannot identify the cause.

**When you finish**

Close Terminal. This check puts the page on screen and saves no download.

## Technical notes

### How it works

curl uses libcurl to report cumulative times in seconds. For a fresh, direct HTTPS request over TCP, `dns` marks the end of name lookup, `tcp` the completed connection, `tls` the completed security handshake and `first` the first response byte. `total` covers the whole transfer.

### What to check

Paste this block into macOS Terminal for one request to Example Domain. It discards the page body and prints timings and the HTTP status. Subtract adjacent milestones to estimate each interval. A proxy or a different transport can change what those intervals include.

~~~sh
curl -q -sS -o /dev/null --max-time 15 \
  -w 'dns=%{time_namelookup} tcp=%{time_connect}
tls=%{time_appconnect} first=%{time_starttransfer}
total=%{time_total} http=%{http_code}\n' \
  https://example.com/
~~~

### Example

If `tcp` is 0.080 and `tls` is 0.200, the handshake interval is about 120 ms. With `first` at 0.450, a further 250 ms passed before the first byte. That time includes network travel and server work.

Technical reference · [curl timing variables and options](https://curl.se/docs/manpage.html)

## Original project

[Source code](https://github.com/curl/curl) · [Original README](https://github.com/curl/curl/blob/master/README) · [Further reading](https://curl.se/docs/tutorial.html)
