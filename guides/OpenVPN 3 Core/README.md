# [OpenVPN 3 Core](https://github.com/OpenVPN/openvpn3)

[Censorship Bypass Library](../../README.md#vpns-and-remote-access) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

OpenVPN 3 Core is the part of apps such as OpenVPN Connect that handles VPN connections. A company server may answer but still decline a connection if it requires a feature the app lacks.

## What you need

A company connection profile and an internal page you are allowed to view.

[OpenVPN Connect](https://openvpn.net/client/)

## Getting started

1. Choose your device in the official OpenVPN Connect guide and install the app. It includes the library.
2. Select Import Profile and choose the file your company supplied.
3. Note the app version and connect with the imported profile.

## Try it on your network

1. Check whether the app shows a connection or a warning.
2. If connected, open the company page and check that its contents appear.

## What the result means

The app status and the page check tell you different things. If the app warns about an unsupported feature, give support the exact warning and app version without sharing your profile.

**When you finish**

Close the page and disconnect if you started the session for this check.

## Technical notes

### How it works

OpenVPN 3 Core is a C++ library. It reports events to the app that owns the window and asks the operating system to prepare a virtual network interface. An app may translate several distinct events into the same short warning.

### What to check

Where the app exposes event names, look for `RESOLVE` (finding the server), `CONNECTING` (starting the connection), `ASSIGN_IP` (assigning an address) and `CONNECTED`. Record the last stage reached and the first failure. Some platforms omit intermediate events.

### Example

`TUN_SETUP_FAILED` after `ASSIGN_IP` directs attention to local interface setup, such as a missing system permission. `AUTH_FAILED` describes a different stage. The first failure event is especially useful when the app’s summary just says “disconnected.”

Technical reference · [OpenVPN 3 client event definitions](https://github.com/OpenVPN/openvpn3/blob/master/openvpn/client/clievent.hpp)

## Original project

[Source code](https://github.com/OpenVPN/openvpn3) · [Original README](https://github.com/OpenVPN/openvpn3/blob/master/README.md) · [Further reading](https://openvpn.net/connect-docs/user-guide/)
