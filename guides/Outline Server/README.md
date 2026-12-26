# [Outline Server](https://github.com/OutlineFoundation/outline-server)

[Censorship Bypass Library](../../README.md#proxies) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Server or shared service**

Outline Server manages who can use a shared connection. You join through an invitation in the Outline app. Even a valid invitation needs the server to be online.

## What you need

An invitation or access key from the person who manages an Outline server you trust. Without one you cannot test their service.

[Outline Client](https://getoutline.org/get-started/)

## Getting started

1. Download the Outline Client for your device from Outline’s official site. The separate Manager program is for the person running the server.
2. Open the invitation in the client or add the access key it contains. Check the server name and select Connect.

## Try it on your network

1. When Outline shows a connection, open example.com in a fresh browser tab.
2. Look for “Example Domain” and check that Outline still shows a connection when the page finishes loading.

## What the result means

This checks ordinary web access during the session. A rejected invitation and a connection that starts but cannot load a page are different problems.

**When you finish**

Disconnect in Outline. Keep the invitation private and remove it from any borrowed device.

## Technical notes

### How it works

Outline Server has a management API for access keys and a separate service, `outline-ss-server`, for traffic. The Manager uses the API. The client stores an invitation locally and uses its connection details when starting a session. An entry can remain visible after the operator has revoked access.

### What to check

Ask the owner to confirm that the test key is still active and within any data limit. Compare that with the client’s connection status and a fresh page response. Keep the access key, invitation link and management address private.

### Example

If Manager can list keys but the client cannot load the test page, you have verified the management service. If a valid client session still works during a Manager outage, record the two results separately. The services can fail independently.

Technical reference · [Outline Server management component](https://github.com/OutlineFoundation/outline-server/tree/master/src/shadowbox)

## Original project

[Source code](https://github.com/OutlineFoundation/outline-server) · [Original README](https://github.com/OutlineFoundation/outline-server/blob/master/README.md) · [Further reading](https://support.getoutline.org/client/getting-started/connecting-device/)
