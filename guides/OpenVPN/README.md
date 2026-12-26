# [OpenVPN](https://github.com/OpenVPN/openvpn)

[Censorship Bypass Library](../../README.md#vpns-and-remote-access) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**App or utility**

OpenVPN can connect your laptop to a workplace network so you can read an internal noticeboard. The connection may fail if your saved settings no longer match the workplace service.

## What you need

A work account, a connection file from the support team and permission to read the office noticeboard.

[OpenVPN Connect](https://openvpn.net/client/)

## Getting started

1. Get the OpenVPN client approved for your device from your workplace software catalog.
2. In the client, choose the option to import a profile and open the file from support.
3. Select the work connection and sign in with your own account.

## Try it on your network

1. Wait for the connected status.
2. Refresh the workplace noticeboard and check the date of the latest notice.

## What the result means

A current notice confirms access to that page. If sign-in fails, ask support to check the profile and account before changing network settings.

**When you finish**

Close the noticeboard and disconnect when you finish work. Keep the profile file private.

## Technical notes

### How it works

In a typical TLS-based OpenVPN session, a control channel handles authentication and exchanges settings. A separate data channel carries the IP packets used by the noticeboard. The device also needs a route to the office network and a way to resolve internal names.

### What to check

Read the first relevant event in the client log. `AUTH_FAILED` means the service rejected authentication or a related server-side check. A name lookup error after the connection starts points to a different stage. Keep credentials and full logs private.

### Example

A successful VPN connection followed by `HTTP 403` from the expected noticeboard means the web service responded and denied that request. Check the web account’s access. Repeating the VPN login would test an earlier stage.

Technical reference · [OpenVPN 2.6 manual](https://openvpn.net/community-docs/community-articles/openvpn-2-6-manual.html)

## Original project

[Source code](https://github.com/OpenVPN/openvpn) · [Original README](https://github.com/OpenVPN/openvpn/blob/master/README) · [Further reading](https://openvpn.net/connect-docs/get-connection-profile/)
