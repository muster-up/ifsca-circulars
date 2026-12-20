# Contributing to ifsca-circulars

This repo holds IFSCA circulars as plain data. People will use it to track deadlines, so the most valuable help is simple. Check our files against the originals, and tell us when something doesn't match.

- [Spotted a mistake?](#spotted-a-mistake)
- [What a file holds](#what-a-file-holds)
- [Where fixes happen](#where-fixes-happen)
- [Pull request titles](#pull-request-titles)
- [AI tools and low-effort contributions](#ai-tools-and-low-effort-contributions)
- [Ground rules](#ground-rules)

## Spotted a mistake?

Open a [Report a wrong deadline or summary](https://github.com/muster-up/ifsca-circulars/issues/new?template=wrong-data.yml) issue. A good report has

- a link to our file
- a link to the original circular on ifsca.gov.in
- what our file says, and what the circular says
- the paragraph number, if you can find it

That's all it takes. You don't need to know any code.

## What a file holds

Each circular gets one file, named by its date and subject, such as `2026/2026-11-25-cert-in-advisories.md`. Here's where every part comes from, so you know what to check.

| Part | Where it comes from | What to check |
|---|---|---|
| number and date | the top of the circular | they match the PDF exactly |
| who it's for | the "To" list | nobody is missing |
| subject | the "Subject" or "Sub" line | it's the full subject, not cut short |
| deadlines | the paragraphs | the date is right, and the rule shown matches the paragraph's words |
| mentions | references to earlier circulars | each one points to the right circular |
| summary | drafted with AI from the paragraphs | every line is backed up by the paragraph it cites |
| link | IFSCA's site | it opens the right PDF |

A deadline like "within thirty (30) days from the date of this circular" doesn't print a date, so the file works one out and shows the rule it used. Those are worth checking first.

## Where fixes happen

[circular-reader](https://github.com/muster-up/circular-reader) writes every file here. If we fixed a file by hand, the next run would bring the mistake back. So please don't edit circular files directly. Open an issue instead, and we'll fix it in the reader, so the same mistake doesn't happen in other circulars too.

Pull requests are welcome for everything else, like the README or this guide. Open one once it's ready for review. Draft pull requests from forks are closed automatically.

## Pull request titles

We squash every pull request into one commit, and its title becomes the commit message. Titles follow [Conventional Commits](https://www.conventionalcommits.org/), and a check on every pull request tells you if one is off.

```
type(scope): what changed, starting in lowercase
```

For example

```
docs(readme): explain how files are named
```
```
fix(data): correct the deadline in the 2026-11-25 circular
```

Every title needs a scope, docs too.

| Type | Use it for |
|---|---|
| `feat` | something new, like a field every file now has |
| `fix` | something a file got wrong |
| `docs` | words only |
| `ci` | checks and workflows |
| `chore` | anything else, like tidying files |

| Scope | Covers |
|---|---|
| `data` | the circular files |
| `readme` | README.md |
| `contributing` | this file |
| `github` | issue templates, pull request template and workflows |
| `deps` | dependencies |

## AI tools and low-effort contributions

A wrong deadline here can mislead a compliance team, so we're strict.

You can use AI tools, but every fact you send has to come from the original circular, checked by you. Write issues and review replies in your own words, even if they're short. Say in the pull request if AI wrote a real part of it, and which part.

We close these without a detailed review

- anything that invents a circular, a date, a deadline or a paragraph number
- issues about problems nobody checked against the original, or answers pasted from an AI tool
- large changes nobody asked for, like rewording or reformatting many files
- spam, self-promotion, and pull requests made only to count toward events like Hacktoberfest, which we mark as spam

Maintainers can say no to any contribution, even a correct one, if it doesn't fit the project or would take more to review than it gives back. Inventing facts or repeated spam gets you blocked from the muster-up organization.

## Ground rules

- Every summary line points to the paragraph that says it.
- Don't add circular PDFs or their full text. Link to the original on ifsca.gov.in.
- Leave out officers' names, emails and phone numbers.
- We're not affiliated with IFSCA, so keep their logo and anything that looks official out.
- Nothing here is legal advice. Always read the original circular.

By contributing, you agree that your work is released under [CC BY 4.0](LICENSE), the same as the rest of this repo.
