# [Hiddify Manager](https://github.com/hiddify/Hiddify-Manager)

[Censorship Bypass Library](../../README.md#management-panels) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Management panel**

Hiddify Manager puts several connection services in one dashboard. A working account page tells you little about whether your app can reach the site you need.

## What you need

A private user page from a trusted Hiddify Manager administrator and the Hiddify app.

## Getting started

1. Ask the administrator for your personal page. You can use it without managing the server.
2. Open it in a browser and check the expiry date and remaining allowance.
3. Follow the official app link for your device, then open the account in Hiddify and select it.

## Try it on your network

1. Refresh the user page over your usual network.
2. Tap Connect in the app and open a familiar public page in the browser.

## What the result means

If only the user page loads, the account service is reachable. The app’s connection or the public site may still have a problem.

**When you finish**

Close the private page and return the app to its previous connection state.

## Technical notes

### How it works

Hiddify Manager generates a personal web page and a set of connection settings. The browser retrieves the page using HTTPS. The app keeps its own copy of the imported settings and may contact a different server when you press Connect.

### What to check

Compare the account’s remaining time and traffic on the user page with the last successful update in the app. Then distinguish a failure to import settings from a timeout while starting the session. Keep the QR code and personal page address private.

### Example

If the page shows a renewal today but the app last updated yesterday, the two views reflect different moments. Check whether the app accepted the latest update before treating a timeout as a network failure.

## Original project

[Source code](https://github.com/hiddify/Hiddify-Manager) · [Original README](https://github.com/hiddify/Hiddify-Manager/blob/dev/README.md) · [Further reading](https://hiddify.com/manager/)
