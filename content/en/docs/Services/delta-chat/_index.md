---
title: "Delta.Chat"
date: 2025-05-07T03:00:00+04:00
weight: 4
description: >
  E-mail-based messenger with end-to-end encryption
---

**[Delta.Chat](https://delta.chat) is a messenger based on the email protocol.**

Delta.Chat will use [your mail server set up](/docs/Services/email/) by SelfPrivacy.
If your conversation partner doesn't use Delta.Chat, it will be just an ordinary email correspondence for him.

{{< imgproc delta_chat Fill "1144x833" />}}

- [Official project website](https://delta.chat)
- [FAQ](https://delta.chat/en/help)
- [Source code (Github)](https://github.com/deltachat/)

## Recommended clients
- [Official client](https://delta.chat/en/download) (GNU/Linux, Android, Windows, macOS, iOS)


## Features of Delta.Chat

- Regular email client with all the features of IM.
- Reliable end-to-end encryption (e2e), provided a personal [email server]({{< ref "email.md" >}}) is used by both interlocutors or a personal key exchange, such as via QR code.
- Can use any email server, but then you lose control over the meta-information and [risk](https://s.zholnay.name/@kirill/106351532683026396) key-swapping [man-in-the-middle attack](https://en.wikipedia.org/wiki/Man-in-the-middle_attack).
- Slightly slower than usual messengers
- First message is not encrypted because public encryption keys are sent with it.
- There are problems with sending files > 5-7MB.
- There are no convenient channels (chats for mass discussions and sending out information).
