# [Lantern Headless Client](https://github.com/getlantern/lantern-headless-client)

[Censorship Bypass Library](../../README.md#relay-networks) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**App or utility**

This version of Lantern runs in the background without its own window. A browser can reach it on your computer even when it has lost contact with Lantern's servers.

## What you need

Access to a computer where a trusted administrator can demonstrate the background client.

## Getting started

1. Ask the administrator for a demonstration session and the name of the browser that uses Lantern. This client has no window of its own.
2. Open that browser on the demonstration computer.
3. Choose a familiar public page with a visible date or recent update.

## Try it on your network

1. Reload the page and look for the recent update.
2. Open a second familiar page in the same browser and compare the results.

## What the result means

One working page suggests a problem specific to the other site. If both fail, the test alone cannot tell whether the browser, the client or the network is responsible.

**When you finish**

Close the two tabs. Leave the background service as you found it.

## Technical notes

### How it works

The headless client runs a background process with separate local HTTP and SOCKS listeners. A listener is a place on the computer where the browser can hand off requests. The client can assign new local port numbers on startup. A ready listener only establishes that the local process started.

### What to check

Ask the operator to compare the browser’s expected listener type and port with the latest startup report. Then identify whether the error happened while reaching the local listener or while waiting for the remote page. Keep the report itself private.

### Example

A local `connection refused` immediately after a restart is consistent with a browser still referring to an old port. If the client accepts the request and later reports a timeout, the local handoff already worked.

## Original project

[Source code](https://github.com/getlantern/lantern-headless-client) · [Original README](https://github.com/getlantern/lantern-headless-client/blob/main/README.md)
