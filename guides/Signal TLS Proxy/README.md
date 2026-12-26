# [Signal TLS Proxy](https://github.com/signalapp/Signal-TLS-Proxy)

[Censorship Bypass Library](../../README.md#messaging) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Server or shared service**

A Signal proxy passes messages between your app and Signal's servers. A message can wait in the app if either part of that journey is interrupted.

## What you need

Your phone, access to a trusted Signal proxy and a contact who agrees to receive a test message.

[Signal for Android](https://signal.org/download/android/)

## Getting started

1. Install Signal from its official download page on your phone and follow the welcome screens.
2. Ask the service owner to confirm that your app is connected to their proxy. Without that confirmation the check covers only ordinary Signal messaging.
3. Open the chat with your contact and choose a short, harmless test message.

## Try it on your network

1. Send the message once.
2. Look at its status. One check mark means sent and two mean delivered.

## What the result means

Sent means Signal received the message. Delivery also depends on the other person's device being online, so one check mark alone cannot identify a proxy problem.

**When you finish**

Delete your copy of the test message if you wish. Keep your existing connection settings.

## Technical notes

### How it works

The TLS proxy provides a connection to Signal’s service. Message status is tracked separately inside Signal. “Sent” acknowledges arrival at the service. “Delivered” means a recipient device received the message. Read receipts are optional and have a different meaning.

### What to check

Using one clock, note the time from pressing Send to the first check mark and then to the second. Record only the two intervals and whether the recipient was online. Neither a contact name nor a chat screenshot is needed.

### Example

If the first mark appears at 2 seconds and the second at 42 seconds, the later stage took 40 seconds. That interval can include a sleeping phone, background restrictions or delayed delivery. It is a poor estimate of proxy latency.

Technical reference · [Signal message status icons](https://support.signal.org/hc/en-us/articles/360007320751-How-do-I-know-if-my-message-was-delivered-or-read)

## Original project

[Source code](https://github.com/signalapp/Signal-TLS-Proxy) · [Original README](https://github.com/signalapp/Signal-TLS-Proxy/blob/main/README.md) · [Further reading](https://signal.org/download/)
