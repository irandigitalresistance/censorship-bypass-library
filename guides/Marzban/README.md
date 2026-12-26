# [Marzban](https://github.com/Gozargah/Marzban)

[Censorship Bypass Library](../../README.md#management-panels) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Management panel**

Marzban manages accounts and the connection details that apps receive through a subscription. An app can keep using saved details even when it cannot retrieve updates.

## What you need

A personal subscription from a trusted Marzban service, a browser and a compatible app.

## Getting started

1. Ask the service owner for your private account page and the name of the supported app for your device.
2. Open the page in a browser and check the subscription dates. Get the app from its official store listing.
3. Use the page’s option to open the subscription in that app, then select your account and note its last update.

## Try it on your network

1. Refresh the subscription once and look for a new update time or an error.
2. Connect using that account and open a familiar public page in your browser.

## What the result means

If the page loads but the update fails, saved settings may still work. The app’s update service and page access need separate checks.

**When you finish**

End the test connection and close the private account page without sharing the link.

## Technical notes

### How it works

A Marzban subscription is a document containing connection profiles. The app fetches it over HTTP, reads its format and saves usable entries. It can keep using an older entry if the latest refresh fails. Account expiry and data allowance are separate checks on the service.

### What to check

Compare the last successful import time, the number of profiles the app accepted and the result of connecting with the selected entry. If the app shows an HTTP status, record only the number. The subscription URL can grant account access.

### Example

An `HTTP 200` response followed by “no valid profiles” means the server returned a response but the app could not use its contents. Check the subscription format with the owner before diagnosing the connection itself.

## Original project

[Source code](https://github.com/Gozargah/Marzban) · [Original README](https://github.com/Gozargah/Marzban/blob/master/README.md) · [Further reading](https://gozargah.github.io/marzban/en/)
