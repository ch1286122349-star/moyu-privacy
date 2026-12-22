---
title: Repliglot
lang: en
---

# Privacy policy

[中文](./) · [Español](es)

Effective date: 2026-12-22

This page applies to versions 0.2.x. For version 0.3.0 and later, see the [new privacy policy](https://repliglot.sorpresita.com.mx/privacy?lang=en).

## What Repliglot reads

Repliglot runs only after you accept the notice on the settings page. On web.whatsapp.com (and Teams on the web, if you turn it on) it reads:

- The text of the messages in the chat you have open, the senders' names, the times and the chat name.
- When drafting replies, what you have already typed in the message box and your discussion with the AI in the panel.

It does not read your chat list, contacts, or the content of images, voice messages or files. If you use another extension that transcribes voice messages, the transcripts it adds to the page are read as messages.

## Where it goes

| Your choice | Destination |
|---|---|
| Chrome's built-in translator | Stays on your computer |
| Claude | Sent with your own key, straight from your browser to Anthropic's API (api.anthropic.com) |

For how Anthropic handles this content, see its [commercial terms](https://www.anthropic.com/legal/commercial-terms) and [privacy policy](https://www.anthropic.com/legal/privacy).

The developer has no server and never receives your messages, key or usage. Repliglot has no analytics, sells no data and is not used for advertising.

### What is sent when you choose Claude

- Translation: the message, up to 10 messages before it and 2 after it, the chat name and the senders' names.
- Drafts: up to 40 recent messages, their times, the chat name, the senders' names, what you have typed in the message box, your discussion with the AI and your “About me and how to reply” text.
- Drafting ahead is on by default: opening a chat sends messages automatically, without any key press. You can turn it off or limit the number per day in the settings.

## Where it is stored

These are kept in your browser's local storage, unencrypted: settings, Claude key, translation cache (about 5,000 entries; older ones are deleted automatically) and daily usage counts. Drafts and discussions with the AI are kept in the browser's session storage and are deleted when you close the browser. Anyone who can use your computer account may be able to read them. Do not enter a key on a shared computer.

## How to turn it off and delete data

- Untick “I understand and agree to turn it on” in the settings: reading and sending stop, requests in progress are cancelled and drafts are deleted. The translation cache and key stay on your computer until you remove Repliglot.
- Remove Repliglot from the browser: all local data is deleted.
- Delete the key in the Claude Console: the key stops working.

## Other people's messages

Chats contain what other people wrote. Before sending them to an AI, make sure you are allowed to. For work chats, check your company's rules first.

## Use of user data

Repliglot's use of user data complies with the Chrome Web Store User Data Policy, including the Limited Use requirements.

## Contact

For questions, write to [support@sorpresita.com.mx](mailto:support@sorpresita.com.mx?subject=Repliglot). Do not include your key in the email.
