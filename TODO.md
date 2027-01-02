# TODO

The public roadmap of PollIndex — the bilingual, offline PWA that
catalogues every Pollinations resource: models, agents, applications.
What already lives, what is on its way, what is anticipated — the file
is kept current as the releases land; the fine-grained tracking stays
internal, in the French `specs/` of the app repository. The anticipated
entries are explorations, not commitments: their implementation is not
yet planned, and the discussion is open.

Last updated: 2027-01-01.

## What already lives

- **The catalogue of models and agents** — the field-by-field search
  panel, the cards, the views of every source field — bilingual
  (French/English), consultable offline end to end.
- **The synchronization** — the three Pollinations sources fetched and
  stored on the device (IndexedDB): models and agents, the app of the
  week, the full directory; a 2-hour default interval, resumption
  when the network returns. The harvest is focused on the chosen
  language — the localized descriptions of the interface's own tongue
  alone are kept (the source tongue holds none: its words already
  serve), the total weight follows; switching the language warns that
  the next sync will run for the newly chosen one. Two modes live at
  the engine: the Pollinations data alone (the default) and the
  complete base — Pollinations and the community's notes, aggregates
  and newest words, kept on the device under a texts' budget (half a
  megabyte, the oldest words leaving first) so every resource's panel
  serves its notes and words offline. The interval, the language
  scope and the mode rule at the user menu, saved in the app.
- **The applications, dressed** — the app of the week and the community
  directory join the models and agents: their field-by-field search
  panel serving both pools (owner, category, platform, language, BYOP,
  GitHub repository, submitted dates), their cards (the weekly's rank,
  requests and last seen; the directory's presence suite — top of the
  week, BYOP, repository, stars, requests over 24 h), their views of
  every source field — the two sources joined by their URL, bilingual,
  offline.
- **The PWA shell** — installable, precached; the PollIndex identity,
  the version and the release date at the footer, the language kept
  persistent in the URL — the interface speaking nine tongues
  (French, English, Spanish, German, Hindi, Italian, Arabic, Chinese,
  Japanese), English by default, the footer choosing among them, the
  document following the tongue and its direction (Arabic from right
  to left).
- **The Pollinations sign-in** — the official connect flow (BYOP) on
  the home page: the app presents itself with its app key, each
  visitor signs in to their own Pollinations account and spends from
  their own balance; no key is ever pasted — as a guest, the full
  catalogue remains.
- **The try pages (text, images, audio, video)** — “Try” replaces
  “Tests”: a prompt and a model per page (a text, a model and a voice
  for the speech), the models served from the synced catalogue;
  connected, every try spends the visitor’s own balance (BYOP) — the
  text page also serves guests on the anonymous tier, the image,
  audio and video pages ask for the sign-in (the platform requires a
  key). The text list also carries the **agents** in their own group
  (the chat endpoint serves them exactly like the models), and every
  model or agent view links its try page, the model preselected.
  Alpha.

- **The profiles and the collections** — every signer has a public
  profile (`/profile?u=<subject>`): the name as signed (leading to
  GitHub), the notes and the words they signed (each leading to its
  resource's view), the public collections alone. The signed visitor
  gathers resources into collections — public or private — from any
  resource's view (the community panel's picker) and rules them at
  `/collections`: create, rename, change the visibility, delete, remove
  an item; another's collection id answers 404, never telling whether
  it exists. A profile or a collection item opens the resource's view
  directly.

- **"Continue with <app>" and the private blacklist** — beside the try
  link of every model and agent, the link that continues with the
  carrier app (the app of the week), the model preselected; the signed
  visitor can forbid an app for a resource — it leaves their list of
  the apps available for it — or restore it, the struck link telling.
  The blacklist is private: it never travels in any public read.

- **The appearance submission** — the developer's page at `/submit`,
  linked under the applications page's intro: the check first (is your
  application already there? — the search serves the synchronized
  catalogue, matching the name or the address of both pools, the
  directory and the weekly top; each match opens its view and names its
  source), then the two channels — the official Pollinations submission
  form upstream (a new application joins the directory there, the next
  synchronization carrying it into the catalogue) and this hub's
  "application information" template (a wrong or stale field once
  listed; the two sources join by the application's URL).

- **The user menu** — the signed-in account's name takes the guest's
  place at the header; the menu carries the account (the GitHub link,
  "My profile", "My collections"), the **consumption** — the session
  key's own information (name, type, expiry, budget), the Pollen
  balance and the recent detailed usage, read from the platform with
  the visitor's own session (the consent asking to read it since
  this release; a session signed before stays gracefully limited and
  the menu invites to sign in again) —, the **synchronization
  options** (the interval from 10 minutes to 7 days, the language
  scope, the Pollinations-only or complete-base mode) and the
  **display options** (the card fields: the name and the id always
  stay, the owner, category, dates, safety and presence suites
  follow the visitor's choice — everything on by default; the
  **theme**: the light dress of always or the dark one in plum
  night, worn before the first paint), all saved in the app and
  ruled by the guest the same. The narrowest screens hold the
  header whole (two rows, no overflow) and the menu anchors under
  it.

- **The home and the statistics** — the home is a landing: a hero on
  the deep plum (the brand, the word, two calls, the totals of the
  catalogue in gold numerals), the movement band telling the last
  passage of the **change tracking** (the chips of its movements,
  each leading to the section that lists its resources), the three
  doors of the catalogue, the official sign-in. The statistics have
  their own page at `/statistics` (the entry at the menu stands
  after “Try”): the totals of the last passage, its movements listed
  section by section — the new and the gone of each pool, the ones
  back in service and the ones that went down, each present resource
  leading to its view —, the history of the passages, and what the
  device holds (the synchronization panel). The **change tracking**
  passes about once an hour with the harvest: the Pollinations
  sources are compared to the mirror of the previous passage and
  what moved is written in an extensible table — the flat numbers
  and the lists of the moved resources, in two JSONB objects a new
  metric or a new movement extends without the schema moving. The
  health is the source’s own status (healthy on one side, down or
  degraded on the other); a missing source fails the passage
  without writing anything.

- **The About menu and the contact** — the Resources page left: its
  menu opens on click and closes at the chosen type (the same
  mechanics for every submenu — a click elsewhere, Escape or a
  navigation closes it too). The **About** menu carries *Pollindex*
  — `About PollIndex`, ten sections drawn from the whole project:
  what it is, where its data comes from, the Pollinations account and
  the tries, what the app keeps (no cookie, no tracker, no
  advertising; the community’s word and the aggregates on the
  server, the catalogue on the device), the community’s word, the
  conditions of use, the terms of service, the version in force —
  and *Contact* — the five issue forms of this hub with the list
  gathering them, the specific links (the app live, the upstream app
  submission, the platform’s own issues), what does not belong here,
  the conduct and the global contact.

- **The feeds** — two RSS feeds serve from the change tracking, linked
  at the footer after the release: the **movements** (every passage that
  moved the catalogue, the listed resources, the links to the sections)
  and the **models** — the changes of the models and agents (new,
  changed with the fields that moved, gone, back in service, went
  down). The list of followed models lives in the feed’s address
  (`?ids=…`): a single model is a list of one, the choice is made in
  the reader; every model’s view carries its own feed’s address. Ten
  watched fields (the price, the description, the context, the
  modalities, the endpoints, the tools, the reasoning, the paid mark)
  are kept at each passage and compared at the next.
- **The graphs of the changes** — the history of the passages reads in
  two figures on the statistics page: the catalogue’s totals over time
  (three lines, a point per passage) and the movements by passage
  (stacked bars — additions, recoveries, changes, failures,
  departures), drawn in SVG with no dependency, the tooltips carrying
  the numbers, the colours following the theme, in nine tongues.

## In progress

- **The localized content** — the resources' own words join the two
  languages of the interface: the localizable content of the
  catalogue — the descriptions, up to the models' — flows through
  its dedicated pipeline: an hourly harvest lifting the changed
  ones into the database, an hourly translation carrying them to
  French (the queue flowing), and the sync fusion carrying them to
  the device, focused on the chosen language: the French
  descriptions join the catalogue views, and the sync panel shows
  the localized count and the total size of the local data, plain
  to see.
- **Community feedback** — the community's word on each resource now
  has its harvest and its synthesis: a note from 1 to 5 per voter per
  resource (idempotent — a new note replaces the old, the voter counted
  once), aggregated as raw score, N, mean and the Wilson lower bound of
  the positive share; the public synthesis serves the aggregates alone
  — never a textual feedback — under a periodic cache, carrying its
  method and the warning (unverified user feedback, distinct from the
  benchmarks — a score reads only with its number of votes).
- **The community panel** — at the foot of every resource's view: the
  note widget (a star per point, the visitor's note kept, its
  withdrawal), an optional word joined to the note, the aggregate (mean,
  votes, Wilson, raw score) under the warning, and the three tabs — all
  the reactions (the notes' distribution and the signed notes: the
  signer's name leading to the profile), the comments and the feedback,
  each written from the panel and read live. The word is signed: the
  visitor signs in through the official Pollinations connect flow on the
  home page (the `profile` scope asked at the consent screen), the
  session carries the notes and the words, a guest is invited to sign
  in. The feedback's finer structure and the moderation await the
  author's word.

## Planned

- **The resources’ own translations** — the localization pipeline
  translates the descriptions into French today; the other tongues
  of the interface will receive theirs.

## Anticipated

Ideas on the horizon — explorations whose implementation is not yet
envisioned; the community's word weighs on what becomes of them.

- **Export of search results** — carrying the filtered selection out:
  JSON for integrations, CSV and Excel for analysis, PDF for sharing —
  the catalogue's findings, ready to serve elsewhere.
- **Collections** — gathering models, agents and applications into
  named, personal collections: a workspace of one's own, possibly
  shareable.

## Contribute

The roadmap lives here, and so does the conversation: bug reports,
feedback and feature requests are all welcome as issues — open one,
and the community's word weighs on what becomes of the anticipated
ideas.
