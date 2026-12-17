# Zestre Archive Format — v0.1 (draft)

A **Zestre chest** is a plain folder (or a ZIP of that folder) holding a family's
recordings, writings and the stories made from them. It must remain understandable
and usable in decades, without Zestre software, without network access and without
any company existing.

## 1. Goals

- **Human-first:** a person with only a web browser or a file explorer can open it.
- **Open formats only:** no proprietary codecs or containers.
- **Self-describing:** every chest explains itself in plain language.
- **Non-destructive:** original recordings and writings are never altered; stories
  are built on top of them.
- **Verifiable:** integrity can be checked with standard tools.
- **Honest provenance:** what a person recorded or wrote is clearly separated from
  anything produced with machine assistance.

## 2. Folder structure

    zestre-chest/
    ├── README.txt              Plain-language explanation of what this is and how to open it
    ├── index.html              Self-contained offline viewer (no external resources)
    ├── manifest.json           Machine-readable index of the chest
    ├── people.json             Family members and relationships
    ├── recordings/
    │   ├── <id>.flac           Audio preservation master (lossless)
    │   ├── <id>.opus           Audio access copy (small, plays in browsers)
    │   ├── <id>.mkv            Video preservation master (FFV1 + FLAC in Matroska), optional
    │   ├── <id>.mp4            Video access copy (H.264 + AAC), plays everywhere
    │   ├── <id>.vtt            Time-aligned transcript (WebVTT, UTF-8)
    │   └── <id>.json           Recording metadata
    ├── writings/
    │   ├── <id>.md             Imported or written text (Markdown, UTF-8)
    │   └── <id>.json           Metadata, including where the text came from
    ├── stories/
    │   ├── <id>.json           Episode recipe: ordered clips from recordings
    │   └── <id>.mp4            Rendered episode (access copy)
    ├── media/                  Photos (JPEG/PNG) and scanned documents (PDF/A)
    ├── sealed/                 Encrypted letters for later (see §6)
    ├── exports/
    │   └── family.ged          Family tree export (GEDCOM) for interoperability
    └── CHECKSUMS.sha256        SHA-256 checksum of every file

## 3. General rules

- Text: UTF-8. Dates: ISO 8601 (`2027-06-01`). Identifiers: lowercase ULIDs.
- All JSON files include `"zestre_format": "0.1"`.
- No file in the chest may require network access to be read.
- `index.html` must work when opened directly from disk (`file://`).

## 4. Recording metadata (`recordings/<id>.json`)

| Field | Required | Description |
|---|---|---|
| `id` | yes | Unique identifier |
| `kind` | yes | `audio` or `video` |
| `participants` | yes | People who speak in the recording, with consent (see §7) |
| `recorded_at` | yes | Date/time of recording |
| `language` | yes | BCP 47 tag, e.g. `ro`, `en`, `hu` |
| `title` | no | Title given by the speaker |
| `prompt` | no | Question that prompted the recording, if any |
| `for` | no | Intended recipient(s), person ids |
| `topics` | no | Free tags: `ancestors`, `values`, `memories-of-you`… |
| `people_mentioned` | no | Person ids |
| `origin` | yes | Always `"recorded"`; synthetic audio or video is not permitted |
| `transcript` | no | Object describing the transcript (see §5) |
| `sharing` | yes | Who may see or hear it, and when |

## 5. Provenance of machine-assisted content

Anything produced with machine assistance (transcripts, translations, summaries,
suggested tags, suggested edits) must be labelled:

    "transcript": {
      "file": "01j8….vtt",
      "method": "machine",
      "model": "<open model name and version>",
      "reviewed_by_human": true
    }

The viewer must visibly distinguish people's own words (the audio, video and their
own writing) from machine-produced text. Machine-generated text is never presented
as something a person said or wrote.

## 6. Letters for later (sealed content) — open design question

Some letters are meant to be opened later ("at 18"). There is no purely technical
way to enforce a future date offline, so Zestre relies on **people, not servers**:

- A sealed letter is encrypted with a standard, openly specified tool
  (candidate: `age`).
- The decryption key is split among trustees chosen by the parent
  (candidate: Shamir's Secret Sharing, *k-of-n*, e.g. any 2 of 3 trustees).
- `manifest.json` records, in plain language, the parent's wish for when and to
  whom the letter should be opened, and who the trustees are.
- Trustee shares can be printed on paper (with QR codes) and kept physically.

Open questions for v0.2: share recovery if a trustee dies; an NGO as optional
trustee; usability for non-technical families.

## 7. Conversations and participants

A recording may have several speakers. Each participant is listed with their
consent. For a minor, consent is given by a guardian and flagged for review when
the child becomes an adult:

    "participants": [
      { "person": "p-ana",  "role": "speaker" },
      { "person": "p-luca", "role": "speaker", "minor": true,
        "consent_by": "p-ana", "review_at_adulthood": true }
    ]

## 8. Writings

Text imported from other platforms keeps a record of its origin, so the family
knows where it came from and when it was brought home:

    {
      "zestre_format": "0.1",
      "id": "w-01",
      "title": "Journal, spring 2022",
      "file": "writings/w-01.md",
      "author": "p-ana",
      "source": {
        "platform": "Google Docs",
        "original_format": "docx",
        "imported_at": "2027-08-02"
      }
    }

Formatting is converted to Markdown. Where conversion loses something (comments,
complex layout), the original exported file may be kept alongside in `media/`.

## 9. Stories (episodes)

An episode is **non-destructive**: a recipe pointing to clips in the original
recordings, plus a rendered copy. If the rendered file is ever lost or unplayable,
the recipe can recreate it from the originals.

    {
      "zestre_format": "0.1",
      "id": "ep-01",
      "title": "Three things I believe",
      "author": "p-ana",
      "clips": [
        { "source": "recordings/03.mp4", "in": 12.4, "out": 41.0 },
        { "source": "recordings/05.mp4", "in": 3.0,  "out": 27.5 }
      ],
      "rendered": "stories/ep-01.mp4",
      "editing": {
        "method": "transcript-based",
        "ai_suggestions_accepted": 4,
        "ai_suggestions_rejected": 7,
        "approved_by": "p-ana",
        "approved_at": "2027-11-03"
      }
    }

The author's approval is required before an episode is marked final.

## 10. Integrity and preservation

- `CHECKSUMS.sha256` lists every file; it can be verified with `sha256sum -c`.
- Recommended: two copies in different places (e.g. a USB drive with a family
  member, a copy held by a trusted person or partner NGO), checked yearly.
- Video masters are large; when storage is limited, the access copy (`.mp4`) alone
  is acceptable, and this choice is recorded in `manifest.json`.

## 11. Versioning

Changes follow semantic versioning. A reader for version *N* must be able to open
every chest written in versions ≤ *N*.
