# [curl and libcurl](https://github.com/curl/curl)

[Censorship Bypass Library](../../README.md#network-measurement) · [فارسی](./README.fa.md)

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

## Original project

[Source code](https://github.com/curl/curl) · [Original README](https://github.com/curl/curl/blob/master/README) · [Further reading](https://curl.se/docs/tutorial.html)
