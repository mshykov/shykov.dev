---
title: "The card was never the hard part"
description: "What we shipped in the last four Clip Cards releases, 1.8.0 to 1.9.1, and why we worked on remembering the people you meet instead of a prettier card."
slug: "the-card-was-never-the-hard-part"
publishedAt: "2026-12-01"
tags: ["product", "clip cards", "privacy", "networking"]
excerpt: "A business card changes hands in a second. A week later you ask: who was that? The last four Clip Cards releases barely touch the card. They work on People: everyone you met, where they came from, the same person twice, and the note you say walking away."
published: true
---

# The card was never the hard part

*What we shipped in the last four Clip Cards releases, and why. I'm a Co-Founder of [Clip Cards](https://clipcards.app).*

A business card changes hands in a second. A week later, you look at it and ask: who was that?

We built Clip Cards as a card first: your contact on an NFC card or a QR code, opened on any phone with no app. That part works. What people kept telling us is something we half knew already. The card was never the hard part. Remembering who you met, where, and what you promised is.

So the last four releases, from 1.8.0 to 1.9.1, out now, barely touch the card. They work on People: the list of everyone you met.

## Everyone in one place

Most people you know through work are already somewhere. Your LinkedIn connections. Your phone's Contacts. A pile of paper cards. The people who scanned your card at an event. Four lists, and none of them knows about the others.

1.9.0 added the LinkedIn import. You download your own data from LinkedIn, share Connections.csv to Clip Cards, and your connections come into People. The file is read on your iPhone. It never reaches our servers. A connection is matched to someone you already met by their LinkedIn profile or their email, never by name alone, and it only fills fields that were empty. Change your mind, and Undo Import takes back the people that file added and nobody else.

In 1.9.0 the connections waited under their own LinkedIn filter until you wrote a note about them. That kept the main list clean, and it also meant two lists again. In 1.9.1 All is everyone, and every person says where they came from: met in person, a paper card, Contacts or LinkedIn. One From menu filters by source.

## The same person, twice

Put four sources together and the same person turns up twice. You met Ana Ribeiro at a conference, and she is also in your LinkedIn file.

The easy fix is to merge them automatically. We didn't, because a name is a bad key. Two people with the same name is ordinary. So 1.9.1 suggests a pair only when the name matches and one more thing does too: the company, an email or a phone. Then it asks. "Maybe the same person" shows on the person, with what tells the two apart.

Compare shows both side by side and what the one person will hold. Join as One Person keeps every email, phone and link, and both notes. Nothing is dropped. Undo is there for ten seconds, and Separate Again for 30 days. Not the Same Person is remembered. Nothing joins by itself.

## The scan with no name

Event mode puts your card on the Lock Screen. People scan it, and Clip Cards notes when your card was opened. But a scan has no name until you give it one. A week after an event, my own People list opened on a stack of rows that said only a time and "NFC tap", and the people I had actually met started below the fold.

1.9.0 folded those rows into one, Scans, grouped by day. 1.9.1 finishes the job: pick a scan, tap Link to…, choose the person. They get the event as where you met, if they had none, and a line under their note: "Opened your card at Web Summit on 28 Nov at 14:32". Nothing already there is overwritten.

## The note you say walking away

The best note is the one you make in the ten seconds after the conversation. Not at the hotel. Not on the flight home.

1.8.0 rebuilt the Lock Screen card: your QR and two buttons, Scan and Voice note. In 1.9.1 the second button says what it does: Record Note. If you saved someone in the last half hour, it opens their note, ready to record. If not, it asks "Who is the note about?" and lists the people you met today first. Your iPhone writes the note down, on the device.

## How the card opens

One thing about the card did change, and it came from listening too.

An iPhone can open a Clip Cards card in two ways: as a web page in Safari, or as an App Clip, a small part of the app that runs without installing it. We used to send iPhones to the App Clip. The feedback we got, and what I saw at Web Summit, was that after a scan most people expect a familiar page, not a system sheet that asks to open an app.

That is not a study, so we didn't take anything away. Since November the web page is the default, and in 1.9.1 you choose: Card link, Opens on iPhone as, web page or App Clip. The QR codes in the app and new tags follow your choice. We'll look at what people pick before we say more.

## What stays where

People, notes and reminders never reach our servers. They live on your iPhone and in your own iCloud, and so do the LinkedIn file's connections, the joins, and the Undo for them. Our servers hold your card, because your card is meant to be seen. Not the people you meet.

## What else shipped

- Your first card in about a minute, filled in from your sign-in, a paper card, a photo, Contacts or a PDF (1.8.0).
- New fields for the card: WhatsApp, booking and reviews links, opening hours, a service area (1.8.0).
- The scanner reads phone numbers printed with their country code (1.8.1).
- Export People as a CSV ready for a CRM, or as vCards (1.9.0).
- Touch and hold the app icon to show your QR (1.9.0).
- Motion only where it says something: your first card turns over to its QR, a scanned card comes into focus, a reminder rings once (1.9.1).

## Why this and not a prettier card

Much of our category competes on the card: designs, templates, materials. I understand why. The card is what you show.

But the moment that decides whether meeting someone was worth it comes later, when you sit down to write to them and need to remember who they were and what you said you'd do. That's where we spend our time.

1.9.1 is on the App Store now, for iPhone. Anyone you meet opens your card on any phone.

How do you remember the people you met at your last event?

[Clip Cards on the App Store](https://apps.apple.com/app/id6827754990) · [clipcards.app](https://clipcards.app)
