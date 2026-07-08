# Balance

A productivity app that starts from your **whole life structure**, not a blank
to-do list. You keep a four-**category** framework of everything that matters
(Necessities, Work, Relationships, Hobbies), each broken into **subcategories**,
and your daily list is generated from it.

Built to the v3 product spec. It's a productivity app with wellness elements —
the mechanism is structural; "balance" is the outcome, not the language used at
you. No guilt mechanics, no streak-shaming, no clinical claims.

## Stack

- **Next.js 14** (App Router, server actions) + **React** + **TypeScript**
- **Tailwind CSS** for styling
- **better-sqlite3** — local SQLite file at `data/balance.db` (single-user prototype)
- **Electron** — optional native macOS shell around the same Next.js app

## Run it

```bash
npm install
npm run dev
```

Open http://localhost:3000. On first launch the app seeds a fully-populated
**example framework** and drops you into onboarding — edit it down to your life,
then "show me today."

To re-seed a clean example framework at any time: delete `data/balance.db` and
reload, or use **Reset example** on the onboarding screen.

```bash
npm run seed   # rebuild the example framework from the CLI
```

### Desktop app (macOS)

```bash
npm run electron   # run the Electron shell against a local build
npm run dist:mac   # package a distributable .dmg into release/
```

`electron/main.js` boots the Next.js server on a local port and loads it in a
native window; packaged builds keep their SQLite data under the app's
`userData` directory instead of `data/`.

## Navigation (4 top-level screens)

| Screen | Cadence | What it does |
|---|---|---|
| **Today** (`/today`) | Daily | Flat executable list with **prev/next day** navigation. Named **routines** (Morning/Night) fold under their own name; remaining auto items fold under a generic "Routine (N)" bucket. Essential + manual/ad-hoc items show individually (essential surfaces even when part of a routine). Drag to reorder; check off to log. |
| **Framework** (`/framework`) | On-demand | The differentiator: your whole life as **3 levels — Category → Subcategory → Task**, expandable (everything starts collapsed). Click a category or subcategory to open its own page; expand a task to see/add its reminders. Subcategories can be drag-reordered within a category. Delete is a **soft-delete with a timed Undo**. |
| **Goals** (`/goals`) | Long-term | Longer-term aims, each tied to a category or subcategory. They also surface on that framework area's page. |
| **Calendar** (`/calendar`) | Time-block | Day view with the to-do list alongside. **Drag a to-do onto the grid** to time-block it, or click an empty slot to block manually. Prev/next day navigation. |

Every category lists its clickable subcategories in the tree. **Relationships** and
**Hobbies** also keep a custom Category page reached by clicking the category name:
`/framework/relationships` (people sorted most-overdue-first — check-ins surface as
**overdue** past **1.5×** the desired frequency but, in v4, are **not** auto-added to
Today) and `/framework/hobbies` (~20 seeded hobbies with static portal resources,
opt-in daily practice).

## Data model (`lib/types.ts`)

- **Node** — framework unit. `kind` is `subcategory` (a Subcategory: a structural
  level directly under a category, with its own page) or `item` (a Task). Has pillar
  (the Category), category (denormalized to its subcategory's name), `subcategory_id`,
  type, cadence, `auto_populate`, status, `last_touched_at`, and `deleted_at`
  (soft-delete window).
- **Type** — `daily` and `recurring` items auto-populate onto Today by cadence;
  `ongoing` is continuous effort with no cadence (pulled onto Today by hand) and
  is also how top-level **entities** are stored: a person under Relationships or
  a hobby under Hobbies is a depth-0 `ongoing` item, rendered without a type
  badge; ordinary typed tasks can still be nested underneath it. `one_off` never
  auto-populates.
- **TodoItem** — a row on Today's List; denormalizes label/pillar/priority and
  carries an optional `routine_id` for grouping.
- **Routine** — a named, user-authored set of item Nodes with its own cadence
  (join table `routine_items`).
- **Goal** — a longer-term aim tied to a pillar + category (+ optional subcategory).
- **CalendarEvent** — a time block; optionally references the `todo_item_id` it was
  dragged from.
- **Log** — completion record written when a Node-linked item is checked.
- **Person** — Relationships pillar, backed by a check-in Node named after them.

## Project layout

```
app/
  today/ framework/ goals/ calendar/ onboarding/
  framework/[pillar]/         the Category landing (custom People / Hobby views, else a subcategory grid)
  framework/[pillar]/[sub]/   the Subcategory page (Tasks / Goals / Notes)
components/          client UI per screen
lib/
  types.ts           domain types, pillars, categories, hierarchy helpers
  db.ts              SQLite connection + schema
  repo.ts            queries, auto-populate, routines, goals, calendar, soft-delete
  actions.ts         server actions (mutations)
  cadence.ts         recurrence matching ("does this fire today?")
  dates.ts           date helpers
  seed.ts            the realistic example framework (real product work)
  hobbies-data.ts    static hobby catalog + portal resources
```

## Explicit non-goals (per spec)

No wearable/calendar/health APIs, no nutrition DB, no AI insights/auto-prioritization,
no social features, no notifications engine, no real auth, no finances pillar.
All deferred — see the spec's §8/§9. (The Electron shell is a thin native wrapper
around the same local prototype, not a distributed/multi-user app.)
