---
name: intellistory-review
version: 0.1.0
description: |
  Send work to a person for review in IntelliStory and act on what comes back: package
  takes into a review playlist with a brief on every file, check uploads before they go
  out, hand over a link that opens, wait for the verdicts, then work the retakes. Use when
  the user says "send it for review", "make a playlist", "show me the takes", "what did
  they say", "pick up the notes", "work the retakes", or when a version is ready for a
  person's eyes.
argument-hint: "[project] [file ids | 'new work'] [--wait]"
allowed-tools: Bash
---

# IntelliStory — Review

A person reviews in the IntelliStory player: full screen, a verdict per file (approve,
retake, reject), notes and draw-overs, then **Send to agent**. Your job is to give them
something worth judging, a link that opens, and to act on exactly what they said.

## 1. Choose what goes out

- `get_new_work(project_id)` lists recent files nobody has decided on. Send your **best**
  candidates, two or three options at most, never every iteration.
- A newer take in the same slot that has a verdict settles the older ones; don't resend them.
- One review round per version. Group what belongs together: a batch of stills, a sequence,
  the takes behind a cut.

## 2. Check every file before it goes out

For anything you uploaded or imported (`upload_media`, `insert_generated_file`), read it back
with `get_review_context(file_id)` and confirm, before it reaches a playlist:

- it is on the right shot or asset, with the right pass type;
- the kind, size and duration match what you made (a 2 s clip that should be 8 s is a failed
  upload, not a take);
- the thumbnail or media URL loads.

A file that fails any check is fixed or left out. It never goes to review with a known fault.

## 3. A brief on every file

Every file in a playlist carries a **review brief**, so no item reads "No notes from the agent
on this version". Pass `briefs` to `create_playlist` / `add_to_playlist`, one per file:

| Field | What to write |
|---|---|
| `intent` | what this version is for |
| `changed` | what is different from the previous version |
| `why` | the note or problem it answers, **quoted** when it answers a note |
| `how` | how it was made: model, settings, references, in prose |

After the fact, `update_generated_file(file_id, notes)` adds the same brief to one file.
Comparison takes (the approved neighbour, the previous take) go in `reference_file_ids`:
the player shows them as REFERENCE and never asks for a verdict on them.

## 4. Create the playlist and hand over the link

```
create_playlist(project_id, name, file_ids, briefs, reference_file_ids?, review_type?)
  → playlist_id, play_url
```

- `name` says what the batch is ("Ch. 3 keyframes, round 2"); `description` says what to look
  for and which earlier verdicts this round answers.
- Give the person `play_url`, or `review_url` from `submit_for_review` for a single version.
- **Links:** put a link on its own line or in backticks, never directly before punctuation or
  an underscore, and never inside italics. Short codes can end in `_` or `-`, and chat
  formatting will eat them. Before you hand a short link over, check it with
  `resolve_share_link(code)`.

## 5. Wait for the verdicts

`wait_for_review({ playlist_id })` blocks until the person presses **Send to agent** (up to
300 s per call; on `timeout`, call again or come back later). `get_review_feedback()` is your
inbox for rounds sent while you were away.

A round gives you:
- `to_fix[]`: retakes and rejects, each with its note and any draw-overs (`annotations[]`,
  one marked frame each; read them with the note);
- `approved[]`: done; record the approved version where the project expects it;
- `undecided[]`: leave these alone; don't ask about them unless the person does.

## 6. Work the retakes

- Fix what the note says, nothing else. Quote the note in the new version's `why`.
- A costly retake (video, anything over a few dollars) waits for the person's go-ahead:
  estimate first (`estimate_only: true`) and say the price.
- Send the fixes as the next round, with the earlier take as a reference file.

## How to make a public link

When someone asks for a public link (no login required):
- **One file, still, video, audio, or 3D model:** call `create_media_link({ file_id })` (use `get_media_link({ code })` to inspect an existing link, `revoke_media_link({ code })` to turn it off early). Hand over the returned `short_url` (not the raw `url`).
- **A script, outline, premise, or treatment document:** call `create_document_link({ project_id, doc_type })` (manage via `list_document_links` / `revoke_document_link`).
- **Always hand over the returned `short_url` verbatim on its own line** with no trailing punctuation. Never construct a `/v/` or `/d/` URL by hand or substitute a `*.up.railway.app` host.

## Don't

- Don't send a file without a brief, or a round with an open check failure.
- Don't put verdicts or notes anywhere but IntelliStory; the player is where they live.
- Don't resubmit a take the person moved past.

## References

- `references/ag-versions.md`: versions, pass types, uploads, review states
- `references/ag-ids-and-refs.md`: ids, short codes, references
- `references/ag-failure-modes.md`: what goes wrong and how to tell
