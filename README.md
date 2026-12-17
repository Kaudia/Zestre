# Zestre

**An open-source storytelling tool for parents, built on an archive no company can switch off.**

> *Zestre* (Romanian): the dowry chest, a carved wooden trunk of woven textiles
> and keepsakes, handed down through generations.

**Status:** design stage. This repository holds the design principles, a draft
archive format (v0.1), an ethics framework and an interactive demo of the chest
viewer with a fictional family: **[kaudia.github.io/Zestre](https://kaudia.github.io/Zestre/)**. Development starts June 2027.

---

## Why

Four years ago, after eye surgery, my left optic nerve wasn't healing, and doctors
investigated whether I might have multiple sclerosis. My son was four.

I didn't think about the illness. I thought about what only I could pass on to him:
our family's history, his ancestors, memories of him, and what I have learned about
living, through years of journaling and therapy. I wanted to record our conversations.
I wanted to make a documentary series about us, a mother and a son. And I realised that 
my journals lived in Google Docs, inside an account only I could open. If something
happened to me, the account would fall silent, and under Google's own policy, 
an account unused for two years can be deleted with everything in it.

Families used to pass their story on through objects that lasted: a dowry chest,
a photo album, a woven cloth. Today our stories live on platforms we rent.

## What it is

**1. Record together.** Guided audio and video conversations: parent and child,
grandparents, or the parent alone. Prompts help people find what to say.

**2. Bring your writing home.** Import journals and notes from closed platforms
(starting with Google Docs) into open files the family owns.

**3. Shape it into a story.** Turn hours of raw material into short episodes,
letters and a family chronicle by **editing the transcript like a document**. The
video follows. Local AI finds moments, suggests structure and follow-up questions.
The parent decides. AI never speaks in their place.

**4. Keep it forever.** Everything is stored in an open, documented archive format
that plays in any browser, offline, with no account, no subscription and no Zestre
company needed. Letters for later ("open at 18") are released by people the family
trusts, not by a server.

**For whom:** parents of young children facing serious illness first, together with
palliative care organisations that can offer a facilitated mode for families
without digital skills. Then any parent who wants their story to reach their children.

## Design principles

1. **Real voices only.** No synthetic voice, no chatbot of anyone.
2. **The parent is the author.** AI proposes; people decide. Every AI suggestion
   that was accepted is recorded.
3. **The family owns it.** No ads, no training on recordings, nothing leaves the
   family's or partner's device unless they choose.
4. **Non-destructive.** Originals are never altered. An episode is a recipe of clips
   plus a rendered copy.
5. **Readable in 50 years.** Open, well-documented formats over clever ones.
6. **Built with, not for.** Co-designed with parents, carers, palliative care teams
   and child psychologists.

## Repository contents

| Path | What |
|---|---|
| `index.html` | Interactive demo of the chest viewer (fictional family) |
| `docs/ARCHIVE_FORMAT.md` | Draft archive specification (v0.1) |
| `docs/ETHICS.md` | Ethics, consent, authorship and child-safety framework (draft) |
| `examples/manifest.example.json` | Example chest manifest |

## Roadmap (June 2027 – May 2028)

- **Q1:** ethics & safeguarding protocol, GDPR impact assessment; co-design with a
  palliative care partner; archive format v0.1; clickable prototype.
- **Q2:** open-source alpha: guided audio/video conversations, offline
  Romanian/English transcription, Google Docs import; pilot with 10 families.
- **Q3:** transcript-based editing into short episodes; letters for later;
  facilitated mode; 25 families; independent security review.
- **Q4:** v1.0 with self-hosting guide for NGOs; published findings and consent
  guidelines; short documentary made with participating mothers.

## How this was made

I am an interaction designer and former videographer. I designed and directed this
project; the documentation and demo code were drafted with AI assistance and
reviewed by me.

## License

Code: [AGPL-3.0](LICENSE). Documentation, archive specification, prompts and
guides: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

## Contact

Claudia Murariu · [LinkedIn](https://www.linkedin.com/in/oana-claudia-murariu-5200182b3/)
