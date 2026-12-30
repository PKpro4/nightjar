# Nightjar

An unofficial Android messenger that links to your WhatsApp account as a
companion device. Rust core, and an interface made of particles.

![Sample chats in Nightjar](screens.png)

> **Not connected to WhatsApp or Meta.** Using an unofficial client can break
> WhatsApp's terms, and accounts can be suspended for it. Use it at your own risk.

## Install

1. Open [the latest release](https://github.com/PKpro4/nightjar/releases/latest) on your phone.
2. Download the file ending in `arm64-v8a.apk`. (`x86_64` is for emulators and some Chromebooks.)
3. Open it and allow the installation. Android 8 or newer.

Nightjar then looks here for new versions by itself. For the first update Android asks
once to allow installs from Nightjar. From Android 12 on, later ones install while the
app is closed; older versions ask each time.
Google Play Protect may still ask to scan a version it has not seen yet. This can be changed under Settings, Updates. **Version 0.4.1 and older cannot do this yet**, so
install 0.5.0 over it once. Your chats and settings stay.

## What it does

- **Photo editor**: arrows, circles, boxes, pen, marker, text, emoji, numbers, spotlight, blur, crop, filters.
- **Attach**: gallery, camera, documents, audio, voice, location, contacts, polls, events, stickers, GIFs, view once.
- **Videos** show moving scenes and a strip of frames before you open them.
- **Links** show picture, title and channel, for sent ones too.
- **Groups**: create, manage, invite links, mentions, pinned messages, disappearing messages.
- **Status**: post text, photos and videos, reply, see who has seen yours.
- **Keeps** deleted messages and every earlier version of edited ones.
- **Ghost mode** hides read receipts, typing and online.
- **Send later**, app lock, 17 languages, light and dark, many views and backgrounds, and Mirk, a little monster.

## Not there yet

Calls, channels, communities, live location, payments, and WhatsApp's own backup.
