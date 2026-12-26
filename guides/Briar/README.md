# [Briar](https://code.briarproject.org/briar/briar)

[Censorship Bypass Library](../../README.md#messaging) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**App or utility**

Briar lets two people exchange messages directly. Nearby contacts can sometimes keep chatting during an internet outage, but a distant contact may get the message later.

## What you need

Two people who agree to the test, each with an Android phone and Briar installed. You can start on the same Wi-Fi network.

[Get Briar](https://briarproject.org/download-briar/)

## Getting started

1. Get Briar from its official download page. Each person creates their own account on their own phone.
2. Meet in person and choose the nearby contact option. Scan each other’s codes with the phones, then check that the right name appears.

## Try it on your network

1. While both apps are open, send a harmless word to the other person. Ask them to reply with a different word.
2. Compare what each person actually received. A message on your own screen alone does not confirm delivery.

## What the result means

Two different messages arriving confirm two-way delivery. If mobile data or another connection was also available, you cannot tell which path the phones used from this check alone.

**When you finish**

Delete the test conversation if you both want to. Keep your account password somewhere safe.

## Technical notes

### How it works

Briar synchronizes messages between contacts. Nearby devices can exchange data over Bluetooth or Wi-Fi, and internet communication can use Tor. An optional Briar Mailbox can hold messages when contacts are online at different times. Several paths can be available during the same conversation.

### What to check

For the two-way test, note when each message first appeared on the receiving phone, whether both apps were open and whether a mailbox was involved. Use elapsed times on one clock where possible. Record availability of each connection separately from evidence of actual use.

### Example

If the first word arrives after 3 seconds and the reply reaches the sender after another 12, the full exchange took 15 seconds including typing time. Two nearby phones sharing Wi-Fi could still have used another available connection.

Technical reference · [How Briar synchronizes messages](https://briarproject.org/how-it-works/)

## Original project

[Source code](https://code.briarproject.org/briar/briar) · [Original README](https://code.briarproject.org/briar/briar/-/blob/master/README.md) · [Further reading](https://briarproject.org/quick-start/)
