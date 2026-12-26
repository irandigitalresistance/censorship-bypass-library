# [Windscribe Desktop](https://github.com/Windscribe/Desktop-App)

[Censorship Bypass Library](../../README.md#vpns-and-remote-access) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**App or utility**

Windscribe connects your computer to a VPN service. You might be able to sign in and see your account while a connection to the selected server still fails.

## What you need

A Windscribe account and the official desktop app. The example uses Windows. The source repository is a public copy of the desktop code.

[Windscribe downloads](https://windscribe.com/download)

## Getting started

1. Download the Windows app from Windscribe, run the installer and open the app.
2. Sign in with your own account. Leave the main power button off until you have checked a page without the VPN.

## Try it on your network

1. Open a familiar public page before connecting and note whether it loads.
2. Use the main power button to connect. Open a second page on that site and check that Windscribe stays connected as it loads.

## What the result means

If the first page loads and the second does not, try the same second page again after disconnecting. A sign-in alone only verifies account access.

**When you finish**

Use the power button to disconnect and confirm that the app returns to its disconnected state.

## Technical notes

### How it works

Windscribe Desktop handles account sign-in, a VPN connection and a local firewall as separate functions. The firewall can intentionally stop traffic when the VPN disconnects. Split tunneling rules can also give different apps different routes, so two windows on the same computer may see different results.

### What to check

Read the connection state, current protocol, firewall indicator and whether the browser falls within the VPN’s existing scope. Keep the protections unchanged. If testing outside the VPN would expose sensitive activity, use only observations from the connected session.

### Example

If the VPN reports “reconnecting” and the firewall stays on while a page pauses, the pause is consistent with the local protection. If the page then resumes, note the length of the gap. This does not identify what caused the initial disconnect.

Technical reference · [Windscribe firewall behavior](https://windscribe.com/features/firewall/)

## Original project

[Source code](https://github.com/Windscribe/Desktop-App) · [Original README](https://github.com/Windscribe/Desktop-App/blob/master/README.md) · [Further reading](https://windscribe.com/knowledge-base/articles/getting-started-with-windscribe-on-windows)
