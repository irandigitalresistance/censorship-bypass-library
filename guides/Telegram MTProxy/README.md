# [Telegram MTProxy](https://github.com/TelegramMessenger/MTProxy)

[Censorship Bypass Library](../../README.md#messaging) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Server or shared service**

MTProxy relays Telegram traffic. If its network connection slows down, a note saved on your phone may take longer to appear on your computer.

## What you need

Two devices you own, one Telegram account and access to a trusted MTProxy service.

[Telegram apps](https://telegram.org/apps)

## Getting started

1. Get the official Telegram apps for your phone and computer from Telegram's Apps page.
2. Sign in to your account on both devices. Ask the service owner to confirm that the first uses their relay.
3. Open Saved Messages on both devices.

## Try it on your network

1. Save a short note with the current time on the first device.
2. Check when the same note appears on the second device.

## What the result means

The new note confirms that the two devices synced. A delay can come from either device or the service between them.

**When you finish**

Remove the test note from Saved Messages and close the chat.

## Technical notes

### How it works

MTProxy carries Telegram’s MTProto traffic. Saved Messages is a cloud chat. When you add a note, one device submits it and a second logged-in device receives an update or fetches it later. The two devices can use different connections.

### What to check

Keep both apps visible and use a single stopwatch to measure when the new note appears on each. Check the proxy indicator on each device separately. Compare the chat contents directly because notification delivery has its own delay.

### Example

If the second device shows the note after 4 seconds but its notification appears after 25 seconds, the extra 21 seconds occurred after the note was visible. The 4 seconds include server processing and both devices’ connections.

Technical reference · [Telegram Saved Messages](https://telegram.org/blog/new-saved-messages-and-9-more)

## Original project

[Source code](https://github.com/TelegramMessenger/MTProxy) · [Original README](https://github.com/TelegramMessenger/MTProxy/blob/master/README.md)
