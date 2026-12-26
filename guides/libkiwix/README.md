# [libkiwix](https://github.com/kiwix/libkiwix)

[Censorship Bypass Library](../../README.md#shared-and-offline-content) · [فارسی](./README.fa.md) · [Technical notes](#technical-notes)

**Part of an app or service**

Kiwix uses this library to let you read a collection of articles without internet access. You can only read what was included in the edition you downloaded.

## What you need

Kiwix Reader, enough free space and an internet connection for the first download.

[Kiwix apps](https://kiwix.org/en/applications/)

## Getting started

1. Install the official Kiwix Reader for your phone or computer. It includes libkiwix.
2. Browse the library in your language. Find a small collection, check its size and wait until the download finishes.

## Try it on your network

1. Open an article from the collection and remember its title.
2. When you can safely disconnect, turn off internet access briefly. Reopen the collection, search for the title and open another article as well.

## What the result means

If both articles open, the collection is available offline. A link leading to an outside website may still need the internet.

**When you finish**

Reconnect your device. Keep the collection for later or remove that download in the app to reclaim space.

## Technical notes

### How it works

Kiwix readers use libkiwix to work with local collections. A `ZIM` archive contains a snapshot of articles and selected resources. Opening a known article by its title and finding a word anywhere in the text can use different indexes. Some editions omit pictures or a full-text index to reduce size.

### What to check

Record the collection name, language, edition date and whether it includes images. While offline, compare opening a known title, following an internal link and searching for a word in the article body. Keep external links outside this comparison.

### Example

If a title and an internal link both open but a word in the article returns no search results, check the collection’s search index and language. This shows why an offline search can fail even with readable article data.

Technical reference · [OpenZIM archive library](https://github.com/openzim/libzim)

## Original project

[Source code](https://github.com/kiwix/libkiwix) · [Original README](https://github.com/kiwix/libkiwix/blob/main/README.md) · [Further reading](https://get.kiwix.org/en/solutions/applications/)
