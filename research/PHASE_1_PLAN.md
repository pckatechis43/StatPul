# StatPul — Phase 1 Plan: Competitor Analysis & Tier Validation

## Context

The repo branch is named `analyze-test-coverage-yobYX`, but that was not
the actual intent. The existing code (2 Swift files, ~50 lines, a
button-tap counter from 2017) is throwaway scaffolding and will be
replaced. The real question is **how to relaunch the StatPul concept**:
a digitized, interactive game program for live sporting events with
rosters, lineups, live stats, and native sponsor/ad inventory.

## Working thesis

> The original StatPul concept (digital game program + integrated
> sponsor inventory + in-venue fan engagement) is fundamentally a venue
> product. The first wedge is **minor-league sports** (affiliated MiLB,
> independent baseball, USL, ECHL, AHL) — not youth/HS, not college.

Why minor-league over the alternatives:

- **Single-decision-maker buyer** (team owner / GM), no athletic-
  department procurement committee.
- **In-stadium experience IS the business model** for MiLB and similar
  — they are already obsessed with the product we are selling.
- **Bounded universe** (~120 MiLB-affiliated teams + independent
  leagues + minor-league hockey/soccer). A focused sales push can
  canvass the entire market.
- **Real existing P&L line** — printed-program revenue + outfield/PA/
  scoreboard sponsorship is a stagnant revenue stream we'd modernize,
  not a new one we'd have to create.
- **Less defended** than college (Paciolan/Sidearm/Learfield), pro
  (league-owned apps), or youth/HS (TeamSnap/GameChanger/SportsEngine).

The youth/HS tier was considered and rejected for the first wedge: the
resulting product (team management + parent-facing view) is a different
business in a crowded market. It stays open as a possible v2 expansion
once a venue-tested product exists.

College stays on the table as the alternative if minor-league pain
turns out to be too small. Phase 1 will test this.

## Phase 1 — Competitor analysis & tier validation (~4 weeks)

Phase 1 either confirms the minor-league thesis with evidence or kills
it. No code is written until Phase 1 produces a written go/no-go memo.

### Deliverables

By the end of Phase 1, three documents must exist:

1. **Competitor map** — every relevant player, what they ship, what
   they don't, pricing where available, weaknesses.
2. **Market-gap memo** — where the unserved or underserved problem is,
   with cited evidence from interviews and competitor research.
3. **Go/no-go memo** — minor-league wedge confirmed (with first 3-5
   named target teams), or pivoted to college, or pivoted back to
   youth/HS, or project killed.

### Competitor study

#### Tier 1 — direct competitors (deep dives, ~1 page each)

- **Paciolan** (Learfield) — venue/ticketing/marketing platform
- **Ticketmaster Experiences / Live Nation Sports** — fan engagement
- **YinzCam** — white-label team-app builder, mostly pro
- **FanThreeSixty** — fan-data platform
- **Greenfly** — sponsor activation + athlete content distribution
- **Tappit** — in-venue payment + data
- **FEVO** — ticketing / social commerce, strong in minor-league
- **Sidearm Sports** (Learfield) — college team apps
- **INFLCR / Teamworks** — college NIL + content distribution

#### Tier 2 — adjacent / partial overlap (lighter analysis)

- TeamSnap, GameChanger, SportsEngine, LeagueApps, MaxPreps, Hudl
  (youth/HS — for v2 mapping)
- StubHub, SeatGeek (ticketing-adjacent fan engagement)
- 5-10 specific minor-league teams' current app stacks (who built it,
  what it does, App Store reviews)
- Wi-Fi captive-portal vendors (Cloud4Wi, Purple, Tanaza) — relevant
  if the captive-portal angle returns to scope

#### Tier 3 — reference comps (note, don't deep-dive)

- MLB Ballpark, NBA team apps, NFL team apps — sets the fan-experience
  expectation bar.

#### What to capture per Tier 1 competitor

- Tier served (pro / college / minor-league / youth-HS / cross-tier)
- Buyer persona + sales motion (self-serve / inside sales / RFP)
- Pricing if findable (G2, case studies, .gov RFPs, ex-customer posts)
- Feature footprint (screenshot the product page)
- Distribution model (direct, channel, partnership)
- Anchor customer logos + churn signals (Glassdoor sales-rep reviews)
- Recent funding / M&A (Crunchbase, PitchBook)
- Public weaknesses (App Store reviews, Glassdoor, customer X/LinkedIn)
- Where they **don't** compete vs. the StatPul thesis — the gap

#### Output format

- One ~1-page profile per Tier 1 competitor in
  `research/competitors/<name>.md`.
- One summary matrix at `research/competitors/_matrix.md`: tier, buyer,
  estimated ACV, feature areas covered, gap relative to StatPul thesis.

#### Sources

- Competitor websites, product pages, pricing pages
- G2, Capterra, Software Advice
- LinkedIn — sales-rep job descriptions reveal sales motion + ICP
- Crunchbase, PitchBook (trial), SEC filings (Learfield occasionally)
- App Store and Google Play review themes
- SportsBusiness Journal, SportTechie, Front Office Sports
- Trade-show attendee lists: TeamWorks Connect, Hashtag Sports, Sport
  Innovation Summit, MiLB Innovators Summit

### Customer-discovery interviews (12-15)

Fewer, more senior than a typical youth/HS discovery — qualifying the
thesis rather than asking what to build.

#### Target list

- **6-8 minor-league team GMs / ops directors** across MiLB, independent
  baseball, USL, ECHL, AHL
- **2-3 minor-league sponsor-sales heads** — they own the program/
  inventory P&L
- **2-3 college associate ADs** — counter-check the "should we go
  college instead" question
- **1-2 ex-vendors** (former Paciolan / YinzCam / Sidearm product or
  sales people) for honest read on the institutional sales motion

#### Sourcing

- LinkedIn Sales Navigator searches: "General Manager" + "minor league"
  / "MiLB" / "USL" / "ECHL" / "AHL"
- MiLB team directory pages (every team publishes its front office)
- Warm intros from any network contact in sports business
- Cold outreach with personalized email referencing each team's specific
  current program-and-sponsor setup

#### Script — minor-league GM version

1. Walk me through your current game-day fan-facing tooling —
   ticketing, program, sponsor activations, in-stand experience.
2. What's the printed program's role today? Growing, flat, or
   declining? Where does its revenue come from?
3. How do you sell sponsor inventory (outfield, PA reads, program ads,
   scoreboard, digital)? What's digital today, and how is it priced?
4. What's the single biggest in-venue-experience gap your fans
   complain about?
5. If a vendor offered a digital program + integrated sponsor inventory
   + live lineup/scores on fan phones, what would you need to see to
   evaluate it?
6. Who else at your org would touch the decision? Realistic budget
   range?
7. Who else have you talked to in this space? What's working / not
   working?

#### Output

- 12-15 one-page interview summaries in `research/interviews/`.
- One consolidated themes doc at `research/interviews/_themes.md`.

### Go / no-go criteria

Phase 1 ends with a written decision against these criteria.

**Greenlight minor-league** if:
- 4+ of 6-8 GMs describe a real, ranked pain in program + sponsor +
  in-venue experience.
- ACV signal is $5-25k/season range (validates a sales-led motion).
- No Tier 1 competitor is already shipping integrated digital-program
  + sponsor product to minor-league (gap confirmed).
- At least 2 GMs say "I'd pilot this next season."

**Pivot to college** if:
- Minor-league pain is real but budgets are too small.
- College ADs in counter-check show clear unmet need + bigger budget.
- Sidearm / INFLCR have a visible gap at the in-venue-program layer.

**Pivot back to youth/HS** if:
- Institutional pain isn't strong enough to justify enterprise sales.
- The founder doesn't want to staff a sales-led GTM.

**Kill the project** if:
- Phase 1 surfaces that the gap doesn't exist at any tier, or
- Every plausible buyer is already locked into an entrenched
  competitor with no real switching pain.

### Timeline

- **Week 1**: Tier 1 competitor deep dives.
- **Week 2**: Tier 2 competitor map + matrix + initial gap memo.
  Interviews begin in parallel.
- **Weeks 2-4**: Interviews run (typically 2-4 per week pace).
- **Week 4**: Synthesis + go/no-go memo.

## What stays deferred until Phase 1 decides

- Prototype scope and stack — different per tier.
- Tech architecture — venue-network integration vs. mobile-only.
- Revenue model specifics — ACV, sales motion, packaging.
- Test coverage of existing 2017 code — still N/A; that code will be
  deleted or fully replaced regardless of which tier wins.

## Open questions to confirm before kicking off Phase 1

1. Are you running the interviews yourself, or will the GTM person be
   someone else? Affects who builds rapport with each GM.
2. Budget for tools — LinkedIn Sales Navigator (~$100/mo), possible
   Crunchbase trial, possible SimilarWeb for competitor traffic data.
3. Any warm intros into minor-league front offices already in your
   network?
4. Geographic / league scope — start with one league (e.g. just MiLB)
   to keep interviews comparable, or sample across leagues from day
   one?

## Critical files / artifacts

- `research/competitors/` — one file per Tier 1 competitor, plus the
  summary matrix.
- `research/interviews/` — one file per interview summary, plus the
  consolidated themes doc.
- `research/DECISION.md` — the go/no-go memo. This is the document
  that determines whether Phase 2 (prototype) is built and against
  which tier.
- Existing `Digital Programs App/` — leave untouched during Phase 1.

## Verification

Phase 1 is verified when:

- [ ] Competitor map exists with one profile per Tier 1 competitor and
  a completed summary matrix.
- [ ] At least 12 interview summaries exist on disk.
- [ ] Themes doc cites specific quotes/observations, not vibes.
- [ ] `research/DECISION.md` exists with an explicit greenlight /
  pivot / kill call, and (if greenlight) names 3-5 specific target
  teams for the Phase 2 prototype.
