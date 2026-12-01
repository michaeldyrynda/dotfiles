---
name: writing-podcast-show-notes
description: "Writes podcast episode show notes from a transcript: a description for Transistor.fm and YouTube, a list of things to link, YouTube chapter markers, and 10 episode title options. Use when given an episode transcript (SRT, VTT, or text) and asked for show notes, an episode description, chapters, or titles. Not for producing the transcript itself."
---

# Writing podcast show notes

Use only the contents of the transcript. Do not add facts from your own knowledge, the web, or earlier conversations, even when you recognise a person, product, or event. If the transcript does not say it, it does not go in the notes.

## Read the transcript

- For an SRT or VTT file, read it all, keeping each cue's start time; the timestamps drive the chapters.
- Transcripts are machine-generated, so names and products can be misheard (for example a surname spelled several ways, or a phrase that makes no sense in context). Use the most consistent spelling in the transcript, and list anything you are unsure of under "Check before publishing" rather than correcting it from memory.
- A long run of repeated filler, such as "Yeah. Yeah. Yeah." for a minute or more, usually means the transcriber looped and dropped the real conversation. Tell the user the time range before writing anything; if the audio is available, re-transcribe that range and patch the transcript first.
- Ignore the intro and sign-off when choosing highlights, but include them in the chapters.

## Produce these sections, in this order

Put each section's content in its own fenced `text` block with a Copy label (such as ```` ```text copy Copy Description ````), so each one pastes straight into Transistor.fm or YouTube.

### 1. Description

A summary of the episode, two or three short paragraphs, used as both the Transistor.fm description and the YouTube video description. Describe what the hosts discuss; do not open with "In this episode" every time, and do not invent opinions or conclusions they did not reach.

### 2. Show notes links

A bulleted list of everything mentioned that a listener might want a link for: products, services, packages, tools, companies, events, articles, videos, other podcasts, and people. Give each item its name and a few words on the context it came up in. Do not write URLs; the user adds them, and a guessed URL is often wrong.

### 3. Chapters

Chapter markers for YouTube, also pasted into the audio description.

- One line per chapter: the timestamp, a space, then a short title. Use `mm:ss`, or `h:mm:ss` once the episode passes an hour.
- The first chapter is `00:00`, because YouTube ignores chapters that do not start there. Make at least three chapters, each at least 10 seconds long.
- Place each timestamp at the cue where the topic actually starts, not at a round number.
- Titles are in sentence case: "Rebuilding the conference badge printer", not "Rebuilding the Conference Badge Printer". Proper nouns keep their capitals.
- Start a new chapter for each distinct topic, usually 10 to 20 for a 45-minute episode.

### 4. Episode titles

Ten options. Each title is a comma-separated list of exactly three highlights from the episode, and each highlight is several words, such as "Electric car road trips, Thanksgiving in Canada, shipping a Rust side project". Draw the highlights from what the hosts spent time on or found memorable, and vary which highlights each option uses.

### 5. Check before publishing

Only when needed: misheard words or names you could not resolve from the transcript, with their timestamps.
