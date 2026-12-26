# [Trojan](https://github.com/trojan-gfw/trojan)

[Censorship Bypass Library](../../README.md#proxies) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

Trojan is a way for an app to send requests through an encrypted connection. A warning about the server’s identity can stop a page from loading even when the network is up.

## What you need

An account with a trusted private service that supports Trojan and a browser.

## Getting started

1. Get the supported app’s official download page and your own account from the service administrator.
2. Check that your device shows the correct date and time.
3. Open the app, match the service name to your invitation and start the connection.

## Try it on your network

1. Check the app for an identity or certificate warning. Stop if you see one.
2. If the connection is normal, open a familiar public page and look for the expected content.

## What the result means

An identity warning means the app cannot confirm who is answering. The warning alone tells you little about the rest of the network.

**When you finish**

Disconnect after the check. If you saw a warning, ask the service owner to check it before reconnecting.

## Technical notes

### How it works

An HTTPS page reached through a TLS-based Trojan service can involve two certificate checks. The client verifies the service when establishing its outer TLS session. The browser separately verifies the website inside that connection. Each check uses the expected service name, a trusted certificate chain and the device clock.

### What to check

Identify which app raised the warning and whether it appeared before or after the browser requested the page. Record the error category, such as a name mismatch or expired certificate. Stop at the warning and keep verification enabled.

### Example

A service name mismatch in the client before the browser opens points to the outer session. An expiry warning in the browser for the requested site concerns the website connection. Report the stage to the appropriate operator.

Technical reference · [Service identity in TLS (RFC 9525)](https://www.rfc-editor.org/rfc/rfc9525.html)

## Original project

[Source code](https://github.com/trojan-gfw/trojan) · [Original README](https://github.com/trojan-gfw/trojan/blob/master/README.md)
