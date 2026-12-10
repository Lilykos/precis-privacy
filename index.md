---
title: Précis Privacy Policy
---

# Privacy Policy for Précis

Last updated: 2026-12-05

Précis ("the app") turns meeting recordings into transcripts, summaries, chapters and action items, and lets you ask questions about a meeting. This policy says what the app does with your data. It is written for the app as it ships; if that changes, this page changes first.

**Developer:** Lilykos (independent developer). **Contact:** open an issue at [github.com/Lilykos/precis-privacy/issues](https://github.com/Lilykos/precis-privacy/issues).

## The short version

- The developer does **not** receive, store or see your recordings, transcripts, chats or API key. The app has no account, no analytics, no advertising and no tracking.
- To transcribe and summarise a recording, the app sends data **from your iPhone** to **OpenRouter**, using **your own OpenRouter API key**. OpenRouter passes it to the AI providers you selected. You are asked to agree before the first upload.
- Everything else (recordings, transcripts, summaries, chats, settings) stays on your iPhone.

## What is sent, and to whom

When you import a recording and the app processes it, or when you ask a question in chat, the app sends:

| What | Why |
|---|---|
| The audio of the recording, in parts (so, the whole recording) | To transcribe it |
| The transcript, including the speaker names you set | To find chapters, write the summary and action items, and match speakers |
| Your chat messages, together with the transcript | To answer your questions |

These requests go over HTTPS to **OpenRouter** (openrouter.ai), an AI gateway. OpenRouter forwards them to the provider of the model you chose in Settings:

- **Speech to text:** the speech model you chose. By default ElevenLabs (Scribe) or Deepgram (Nova-3); you can pick another speech model OpenRouter offers.
- **Summaries, chapters, action items and chat:** the models you chose in Settings → AI setup. By default Anthropic (Claude); the ready-made setups also offer OpenAI (GPT), and with *Custom* you can pick any model OpenRouter offers (for example from Google, Mistral, DeepSeek or Meta). The model's company is shown next to each model in the app.

**Retention is opt-in, per model.** Some models have no such provider. Choosing one of them asks you first ("Use a model that may keep data?"). Only the model you allow is sent without that routing, so its providers may keep and use what you send to it, including the audio if it is a speech model. Your choice applies to that model only; any other model asks again. You can see the models you allowed in Settings, remove one, or remove them all. Withdrawing your agreement to send data to AI providers removes all of them. Requests to any other model keep zero-data-retention routing. OpenRouter's list is what the app relies on: the app cannot check what a provider does with the data. Your OpenRouter privacy settings can also allow providers that keep data for safety review (Safety Retention); the list includes those providers, and they are used only if your account allows them.

Because the app uses your own OpenRouter key, OpenRouter links the requests to your OpenRouter account and shows usage and cost there. The developer has no access to that account.

Recordings can contain other people's voices. Make sure you are allowed to record and process the meeting, and that the other participants know.

## What is stored on your iPhone

- **Recordings and transcripts:** a copy of each imported recording, plus its transcript, summary, chapters, action items, speaker names and chat history, in the app's private storage.
- **Your OpenRouter API key:** in the iOS Keychain, on this device only (it is not included in backups or synced to other devices).
- **Settings:** your model, language, appearance and icon choices, and whether you agreed to share data with AI providers.
- **Sample meetings:** a demo meeting (with a synthetic, computer-voiced recording) that ships with the app so you can try it without a key. It is stored like your own meetings, is never sent anywhere and can be removed from Settings.
- **Shared recordings:** when you share a recording to Précis from another app, the share extension copies it to a private shared folder of the app, from where the app imports it and removes it.
- **iCloud Drive copy (only if you turn it on):** a text copy of each ready meeting, in your own iCloud Drive (see the next section).

The app does not use the microphone, location, contacts, photos or any other personal data on your device. It reads only the files you pick or share.

## Copy to iCloud Drive (optional, off by default)

If you turn on **Save to iCloud Drive** (Settings → iCloud Drive, or the offer on first use), the app keeps a text copy of every ready meeting in a **Précis** folder in your iCloud Drive:

- **What is copied:** the summary, to-dos, chapters, transcript (with the speaker names you set) and your questions and the answers to them, each as a Markdown file (`Summary.md`, `To-dos.md`, `Chapters.md`, `Transcript.md`, `Ask.md`), with a little front matter (title, date, duration, speaker names and an id).
- **What is not copied:** recordings, your OpenRouter API key, your settings and anything of the sample meetings.
- **Where it goes:** to your own iCloud Drive, on your iPhone's iCloud account. Precis does not receive it. Apple stores the files in iCloud. They are end-to-end encrypted only if you turn on **Advanced Data Protection** (Settings → your name → iCloud → Advanced Data Protection); otherwise Apple can access them, as with other iCloud Drive files. Anyone or any app that can open your iCloud Drive (for example on your Mac, or a sharing link you create) can read them.
- **Changes:** the copy is one-way. Précis rewrites a meeting's files when the meeting changes, so edits you make to the files are replaced. Turning the copy off stops the updates.
- **Deleting it:** Settings → iCloud Drive → turn off and choose *Turn Off and Delete Folder*, or *Delete the Précis folder from iCloud…*; or delete the folder in the Files app. Deleted files stay in iCloud Drive's Recently Deleted for 30 days. Deleting a meeting in Précis also deletes its folder.

## Backups

The app's recordings, transcripts and settings are in the app's storage, so they are included in iCloud and computer backups of your iPhone, according to your iOS settings. The API key is not included in backups. The Précis folder in iCloud Drive (if you turned on the copy) is a separate copy in your iCloud Drive, not a backup of the app.

## Deleting your data

- **A meeting:** swipe it away in the meetings list. The recording, its audio parts, transcript, summary, action items and chat are deleted from the app. Safety copies of your library that the app keeps when it updates, or when it cannot read the library, are removed after 30 days (the newest update copy is kept until a newer one is made), so a deleted meeting can remain in them for up to 30 days.
- **Your API key:** Settings → OpenRouter → API key → Remove Key. You can also revoke the key at openrouter.ai.
- **Everything:** delete the app. This removes the recordings and settings. The Keychain may keep the API key after the app is deleted, so remove the key in the app first.
- **Data at OpenRouter and the AI providers:** the developer cannot delete it, because the developer never has it. With zero-data-retention routing, providers should not keep it. For a model you allowed that may keep data, its provider may keep it. For anything else contact OpenRouter or the provider directly.
- **Withdrawing consent:** Settings → Data sharing → Withdraw Consent. The app then stops starting new uploads until you agree again.
- **The iCloud Drive copy:** Settings → iCloud Drive → turn off the copy, and choose whether to delete the Précis folder, or delete it there at any time. Deleting a meeting in the app deletes its folder too.

## Children

The app is not directed at children.

## Your rights

Because the developer holds none of your data, there is nothing to access or erase on the developer's side. If you are in the EU/UK or another region with data protection rights, you can exercise them with OpenRouter and the providers above, or ask any question about this policy at [github.com/Lilykos/precis-privacy/issues](https://github.com/Lilykos/precis-privacy/issues).

## Changes

If this policy changes in a way that matters (for example a new provider), this page will show the new date and describe it.
