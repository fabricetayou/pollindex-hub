# PollIndex Hub

The community home of **PollIndex** — the bilingual, offline-first PWA
that catalogues every Pollinations resource: models, agents,
applications.

This repository is not the app — the app and its code live at
[fabricetayou/pollindex](https://github.com/fabricetayou/pollindex).
This is where the community's word lives: **bug reports, feedback and
feature requests are all welcome here, as issues.**

## What PollIndex does

A Progressive Web App that turns the public Pollinations sources into a
browsable catalogue, stored on your device:

- **Models and agents** — a field-by-field search panel (owner,
  category, input/output modalities, capabilities, creation dates…),
  result cards, and a detail view exposing every field of the source.
- **Applications** — the app of the week and the full community
  directory, with the same search panel (owner, category, platform,
  language, BYOP, GitHub repository, submitted dates), cards and detail
  views of every source field — the two sources joined by their URL.
- **Offline first** — the three public Pollinations sources are fetched
  and stored in IndexedDB on the device (every 2 hours by default,
  resumed when the network returns); the catalogue keeps reading
  offline, in the browser or installed as an app. A second mode
  downloads the complete base — the community's notes, aggregates and
  newest words too, kept under a texts' budget — so every resource's
  panel serves the community's word offline as well.
- **Bilingual** — the interface opens in English by default; French is
  one click away, and the chosen language persists in the URL.

## Where it stands

PollIndex is young — a functional proof of concept, submitted to the
community for review. On its way: the localized content grows — the
resources' own words (the descriptions, up to the models') are being
harvested, translated and carried to the two languages of the
interface; and the community feedback lives end to end — every
resource's view carries its panel (the note, the aggregate under its
warning, the comments and the feedback), the word is signed (the
signer's name leading to their GitHub, an optional word supporting a
note), every signer has a public profile and gathers resources into
public or private collections, the try link of every model and agent
sits beside "Continue with <app>" (the carrier app, the model
preselected — a private blacklist striking the forbidden ones), the
complete download carries it to the device, and the appearance
submission serves the developer (the page at `/submit`: the
catalogue check, the official upstream submission form, this hub's
application information template). The user menu lives: the signed
account's name takes the guest's place at the header, the menu
carrying the consumption (the session key's information, the Pollen
balance, the recent detailed usage — sign-in with Pollinations,
visitors use their own balance, no key ever pasted), the sync and
display options, saved in the app — the light or dark theme among
them, the dark one dressing the catalogue in plum night and the
narrowest screens holding the header whole (two rows, no
overflow). The home is a landing — the totals of the catalogue and
the movement of its last passage, told by the change tracking that
passes about once an hour — and the statistics have their own page
(`/statistics`): the totals, the movements listed resource by
resource, the history of the passages. The About menu tells the rest:
*About PollIndex* (what the project is, where its data comes from,
what it keeps, the conditions of use and the terms of service) and
*Contact* (the issue forms, the specific links, the conduct). Two RSS
feeds serve the change tracking — the catalogue’s movements and the
models you choose to follow, from the footer. The interface speaks
nine tongues — French, English, Spanish, German, Hindi, Italian,
Arabic, Chinese and Japanese — chosen at the footer, the document
following the tongue (Arabic reads from right to left). The
history of the passages reads in two figures on the statistics page
— the totals over time and the movements by passage. Planned
next: the resources’ own translations. The try section already
serves all four pages — text, images, audio and video, in alpha, all
on the visitor's own balance.

The public roadmap — what already lives, what is planned, what is
anticipated — lives in this repository, at [`TODO.md`](TODO.md). The
public release history — what each version of the app brought, one
file per release — lives at [`VERSIONS/`](VERSIONS/).

The anticipated ideas are open on purpose: export of search results
(JSON, CSV, Excel, PDF), personal collections. If one of them
matters to you, say so here — the community's word weighs on what
becomes of them.

## Say your word

Open an issue for anything: a bug you hit, something the catalogue
should show and does not, a feature you wish existed. Helpful details
to include:

- what you did, what you expected, what happened instead;
- your browser and device — or “installed as a PWA”, if that is how
  you run it;
- whether you were online or offline when it happened.

The issue forms guide the way — [pick the one that fits](https://github.com/fabricetayou/pollindex-hub/issues/new/choose):
a bug, a feature, an application's information, a line of the docs,
or the general word. The house rules live at
[`CONTRIBUTING.md`](CONTRIBUTING.md) — the guide GitHub itself shows
at the foot of a new issue. French is welcome too: the app is
bilingual, the maintainer reads both.

PollIndex is an independent community project around
[pollinations.ai](https://pollinations.ai) — the app repository holds
the code, this hub holds the conversation.
