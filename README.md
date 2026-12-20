# ifsca-circulars

Circulars from IFSCA, the regulator for the International Financial Services Centre in GIFT City, as plain data you can check.

> Early days. The first circulars land here once [circular-reader](https://github.com/muster-up/circular-reader) reads them reliably.

## What each file holds

One file per circular, named by its date and subject, such as `2026/2026-11-25-cert-in-advisories.md`. Each file has

- the number, date, subject, and who it applies to
- deadlines, each with the paragraph it comes from
- the earlier circulars it changes or refers to
- a short summary where every line points to the paragraph that says it
- a link to IFSCA's original PDF

## How changes show up

When IFSCA amends a circular, the amending circular gets its own file that links back to the one it changes. The git history shows when each file was added or updated.

## How it's made

[circular-reader](https://github.com/muster-up/circular-reader) writes every file. Summaries are drafted with AI, and a line is kept only if the paragraph it points to backs it up.

## Rules we follow

- We link to IFSCA's original PDF instead of copying the full text.
- We leave out the signing officer's contact details.
- We fetch from IFSCA's site slowly, once a day.

## Not affiliated with IFSCA

This is an independent project by the team behind [Muster](https://musterup.in). It is not affiliated with or endorsed by the International Financial Services Centres Authority. Nothing here is legal advice. Always read the original circular.

## License

Our files, meaning the fields, summaries and links, are under [CC BY 4.0](LICENSE). The circulars themselves belong to IFSCA.
