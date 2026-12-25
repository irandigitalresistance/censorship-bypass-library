# [NaïveProxy](https://github.com/klzgrad/naiveproxy)

[Censorship Bypass Library](../../README.md#proxies) · [فارسی](./README.fa.md)

**Part of an app or service**

NaïveProxy lets an app ask another computer to fetch a page for you. The app can reach that computer and still show a blank page if the computer has lost its own internet connection.

## What you need

An app that explicitly supports NaïveProxy and a connection profile from a service you already use. The project itself has no simple sign-in screen.

## Getting started

1. Ask your service which app it supports on your device. Install that app from its official source.
2. Open the profile the service supplied in that app. Check the service name before selecting it. Keep the profile private.

## Try it on your network

1. In a browser covered by the app, open example.com. Look for the words “Example Domain”.
2. Compare the page with the connection status in the app. If the app shows a list of recent requests, look for this one.

## What the result means

A matching request and a loaded page show the whole trip succeeded. A page alone could have used the browser’s usual connection.

**When you finish**

Disconnect the test profile and return to the profile you used before.

## Original project

[Source code](https://github.com/klzgrad/naiveproxy) · [Original README](https://github.com/klzgrad/naiveproxy/blob/master/README.md)
