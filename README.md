# ifsca-circulars

Circulars from IFSCA, the regulator for the International Financial Services Centre in GIFT City, as plain data you can check.

> Every circular from 2026 is here so far. Older years come later.

## What each file holds

One page per circular, named by its date, its subject and IFSCA's number for it, such as `2026/2026-11-25-adherence-to-advisories-and-vulnerability-notes-978.md`. Each file has

- the number, date, subject, who it applies to, and when it comes into force
- deadlines, each with the paragraph it comes from and how its date was worked out
- a link to IFSCA's original PDF

Each file is a page for people. For code, [circulars.json](circulars.json) holds every circular's facts in one place, newest first. If the reader couldn't find something, its `missing` field says why. A scanned PDF has no text to read, so its page holds only what IFSCA's list says.

## How changes show up

When IFSCA amends a circular, the amending circular gets its own file that links back to the one it changes. The git history shows when each file was added or updated.

## How it's made

[circular-reader](https://github.com/muster-up/circular-reader) writes every file with plain rules, no AI. Each file says which version of the reader wrote it.

## Rules we follow

- We link to IFSCA's original PDF instead of copying the full text.
- We leave out the signing officer's contact details.
- We fetch from IFSCA's site slowly, once a day.

## Not affiliated with IFSCA

This is an independent project by the team behind [Muster](https://musterup.in). It is not affiliated with or endorsed by the International Financial Services Centres Authority. Nothing here is legal advice. Always read the original circular.

## License

Our files, meaning the fields and links, are under [CC BY 4.0](LICENSE). The circulars themselves belong to IFSCA.
