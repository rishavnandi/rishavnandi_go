---
title: "Local Meeting Transcription with Hosted Summaries"
date: "2026-10-31"
description: "Transcribes audio on your own machine and sends the transcript text to a hosted model for a summary."
category: 'Writeup'
writing: false
published: true
tags: ["go", "htmx", "speech", "privacy", "homelab"]
---

Upload a recording to a web page and get a transcript with speaker labels, plus a summary. A Go server runs the recognition locally, so the audio stays on that machine. Only the transcript text goes to a hosted model, which writes the summary.

## The upload

The form posts a file, a language, and optionally a summary model. htmx sends it as multipart form data and puts the new job card at the top of the list.

The server writes the recording to `jobs/<id>/source.mp3` and sends the job id to a channel. One worker reads from that channel. The recogniser uses every core, so a second job would slow both jobs down. The job card polls every three seconds and shows the current stage.

The queue survives restarts. The worker re-queues any job still pending on disk.

## Decode

ffmpeg converts the upload to 16 kHz mono PCM WAV, the input format both recognisers read. It accepts MP3, WAV, M4A, and any other format ffmpeg can open. ffprobe reports the duration for the card.

The WAV is temporary and gets deleted when the job ends. `transcript.json` keeps the word timings.

## Two engines, chosen by hand

The language selector has two options: English, and Hindi / Hinglish. The selection picks the recogniser.

English goes to `needle`, which runs Cactus Whistle. It is a 16.9 MB model and finishes a 13-minute meeting in 15 seconds.

Hindi and Hinglish go to `nemo-speech`, which runs Nemotron 3.5. It is over a gigabyte and needs 8 minutes 11 seconds for the same 13 minutes.

The choice is manual because neither engine covers both. Whistle has no Hindi. Given Hindi audio, it returns confident nonsense. A wrong transcript still looks like a transcript, not an error. Its decoder confidence does not separate the languages cleanly enough to automate the choice.

Whisper would handle both, but it forces one language on the whole file. On a Hinglish recording, it drops whichever half it did not pick. Nemotron detects the language per utterance and keeps both.

A wrong selection does not crash. It produces a plausible page of wrong words.

## What the numbers say

All measurements come from the target machine: four ARM cores, no GPU.

| Engine | 13 min English meeting | Per hour of audio | FLEURS English | AMI meetings |
|---|---|---|---|---|
| Whistle | 15 s | ~70 s | 12.6% WER | 25.0% WER |
| Nemotron 3.5 / English | 8 m 11 s | ~38 min | 6.8% WER | 9.3% WER |

Whistle runs thirty times faster and uses 74 MB instead of a gigabyte. It makes about twice as many word errors on clean English and nearly three times as many on real meetings. On the sample meeting, it dropped the names of the two people assigned an action item. Nemotron is more accurate. Use Whistle when the meeting is in English and you need the result now.

## Who spoke

After recognition, `da` runs Desert Ant's Who on the same WAV. It works from the audio alone, so both language paths use it. It knows only that two voices differ. It does not know their names. Labels are numbers, assigned in order of first speech. Each speaker change starts a new line, so the transcript reads as a conversation, and the summariser can see who agreed to what.

On ten minutes of the AMI recordings, it scored 10.3% diarization error. It found all four speakers in 16 seconds and put 87.8% of the reference words on the right person.

Speaker labels are optional. If the diarizer fails, the job logs the error, keeps the transcript, and continues.

## The summary

The job calls `opencode run` with a free OpenCode Zen model. No API key or bill is involved. The default model is `opencode/big-pickle`. Free models change often, so the form offers a picker filled from the live list. A model must be available to the account and free to appear. The job records which model ran.

The prompt asks for four sections: a summary, key decisions, a table of action items with owner and due date, and open questions. It asks the model to answer in the same mix of languages as the transcript and not to invent anything missing from it.

A failed summary does not fail the job. The transcript is kept, and the error appears beside it.

Long meetings exposed a bug. The model's file tool returns at most 2000 lines and does not report the rest. A two-hour meeting was summarised from its first part, with no sign of the missing content. Transcripts now split at 1500 lines. Each part is summarised separately, then merged. An integration test covers this, because the failure is silent.

## What leaves the box

Recordings, transcripts, summaries, and job state stay in `DATA_DIR` on the machine. Recognition runs locally.

The summary is the only step that sends content out. Transcript text goes to the free hosted model. Desert Ant's licence check sends one request a month per model, with an install ID and app name, never content. After the first download, the models run offline.

The app binds to `127.0.0.1:8080`, so the internet cannot reach it. `tailscale serve` exposes it on a tailnet. It runs on `loki`, an Oracle ARM machine with four cores and 24 GB of memory.

Code: [github.com/rishavnandi/meeting_transcriber](https://github.com/rishavnandi/meeting_transcriber).
