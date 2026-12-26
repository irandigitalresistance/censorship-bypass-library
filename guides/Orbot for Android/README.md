# [Orbot for Android](https://github.com/guardianproject/orbot-android)

[Censorship Bypass Library](../../README.md#relay-networks) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**App or utility**

Orbot lets you send traffic from selected Android apps through Tor. One app can be connected while another still uses your phone’s usual connection.

## What you need

An Android phone and a browser you can use for a temporary check. The phone must let Orbot manage a VPN connection.

[Orbot for Android](https://orbot.app/en_GB/download/) · [Tor connection check](https://check.torproject.org/)

## Getting started

1. Install Orbot for Android from the project’s download page. Open it and select the option for routing apps through Orbot.
2. Choose your test browser, start Orbot and review Android’s connection prompt. Wait until Orbot reports that it is connected.

## Try it on your network

1. Open check.torproject.org in the browser you chose.
2. Read the message at the top. There is no need to copy or share the address displayed on the page.

## What the result means

A positive message applies to this browser request. If Orbot says connected but the page reports otherwise, check that the browser is among the selected apps.

**When you finish**

Stop Orbot after your test. Restore any phone connection you temporarily replaced.

## Technical notes

### How it works

In Android VPN mode, Orbot uses the operating system’s `VpnService` interface to receive traffic from selected apps and pass it to Tor. The Android VPN icon, Tor’s connection progress and the route taken by one browser request describe three different things.

### What to check

Confirm the exact browser app and Android profile used for the test. A link opened inside another app can use its embedded web view or a separate browser. Read the Tor check result in the selected browser and keep the displayed address private.

### Example

A positive result in a personal browser applies to that request. A work-profile browser can have the same icon and name but different VPN coverage. Record the profile category and result without listing your installed apps.

Technical reference · [Android per-app VPN behavior](https://developer.android.com/develop/connectivity/vpn)

## Original project

[Source code](https://github.com/guardianproject/orbot-android) · [Original README](https://github.com/guardianproject/orbot-android/blob/master/README.md)
