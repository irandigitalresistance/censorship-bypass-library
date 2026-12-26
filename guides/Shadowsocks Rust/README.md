# [Shadowsocks Rust](https://github.com/shadowsocks/shadowsocks-rust)

[Censorship Bypass Library](../../README.md#proxies) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

The Rust edition of Shadowsocks supports different kinds of app traffic. A page can load normally while an audio check breaks up on the same network.

## What you need

A service that uses Shadowsocks Rust, a browser and an approved calling app with a private network audio test.

## Getting started

1. Ask the administrator for the supported app and account. Get the app from its official publisher.
2. Select the assigned account and start the connection. Confirm the browser and calling app both use it.
3. In the calling app’s audio settings, find a network test that plays a sample without calling another person.

## Try it on your network

1. Open a familiar public page and check that the text appears.
2. Run the audio test once and listen for gaps.

## What the result means

Clear text and broken audio show that the two activities had different results. A device or audio problem can also cause gaps.

**When you finish**

End the test and disconnect. Remove any temporary microphone permission.

## Technical notes

### How it works

The Rust implementation can relay TCP streams and UDP datagrams. TCP delivers bytes in order and retries lost data. A real-time audio app using UDP may play the next sound before a late packet arrives. Some audio tests use TCP instead, so identify the actual transport first.

### What to check

If the call statistics are available, compare packets received, packets lost and jitter over the same interval. Jitter describes variation in arrival timing. In WebRTC statistics `jitter` is in seconds, although many apps display milliseconds.

### Example

With 980 packets received and 20 lost over one interval, estimated loss is 20 out of 1,000, or 2%. A `jitter` value of 0.030 seconds is 30 ms. Neither number locates the loss along the path.

Technical reference · [WebRTC statistics and units](https://www.w3.org/TR/webrtc-stats/)

## Original project

[Source code](https://github.com/shadowsocks/shadowsocks-rust) · [Original README](https://github.com/shadowsocks/shadowsocks-rust/blob/master/README.md)
