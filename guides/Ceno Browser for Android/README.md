# [Ceno Browser for Android](https://gitlab.com/ceno-app/ceno-android)

[Censorship Bypass Library](../../README.md#shared-and-offline-content) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**App or utility**

Ceno is an Android browser that can open a copy of a public article shared by another reader. If nobody has a recent copy, you may see an older version or no page at all.

## What you need

An Android phone and a public article you are comfortable sharing. In Public mode the addresses you visit can become public.

[Ceno Browser](https://ceno.app/en/download.html)

## Getting started

1. Follow the Android store link on the Ceno download page and install the browser.
2. Open Ceno and choose Personal mode for this first reading test. Avoid signing in or entering private information.

## Try it on your network

1. Open a public article you know and note its headline and date.
2. Open the same page in your usual browser on the same connection. Compare the headline, date and pictures.

## What the result means

A matching page shows that you could read it in Ceno. It does not tell you whether another reader supplied a copy.

**When you finish**

Close both tabs. Leave your usual browser as the default.

## Technical notes

### How it works

Ceno can assemble a public page from several sources. The main HTML document describes the article, while images, style sheets and scripts usually arrive as separate resources. Shared copies can have different ages. Public browsing can also make requested addresses and cached content available to other people.

### What to check

For the same public article, compare the edition date, a sentence that changed and one picture in both browsers. Check the source indicators in Ceno. If the article varies by language, sign-in or region, the two views may already differ at the publisher.

### Example

A current headline with yesterday’s picture can result from two resources being refreshed at different times. If both browsers show the older picture, you have less reason to attribute it to Ceno’s cache alone.

Technical reference · [Ceno public and personal browsing](https://ceno.app/user-manual/en/public-or-personal.html)

## Original project

[Source code](https://gitlab.com/ceno-app/ceno-android) · [Original README](https://gitlab.com/ceno-app/ceno-android/-/blob/develop/README.md) · [GitHub mirror](https://github.com/ceno-app/ceno-android) · [Further reading](https://ceno.app/download/)
