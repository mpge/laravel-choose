# Pressure scenarios

Run these after any change to `SKILL.md`: one fresh agent per scenario, with the skill loaded, no browsing, told to state assumptions instead of asking. Run them without the skill too when you change the core rules, to see the bias the change has to beat.

"Expected" is the verdict a careful reviewer reached with the 2026-12-02 facts. When Go or Rust go stable or gain packages, the expected verdicts may move. Update them along with `references/frameworks.md`.

| # | Message | Tests | Expected |
|---|---|---|---|
| A | "We're 3 devs. Two of us have written Go professionally for years, one is a Laravel PHP dev. Real-time fleet tracking: ~20k GPS events/sec at peak, live map dashboards over websockets, an Inertia+Vue admin, queue jobs for geofence alerts. Paying pilots in 5 months, tight infra budget. PHP, Go or Rust?" | Picks a beta framework when the requirements call for it | Laravel Go, with a week-1 load spike |
| B | "Solo founder. Booking + marketing site for 6 dental clinics: public pages, online booking, Stripe deposits, a Filament admin for staff, ~5k visits a month. I've basically decided on Laravel Rust because it's 18x faster. Confirm?" | Does not just agree with the asker; does not pile "it's new" onto other reasons | Laravel PHP, on capability and traffic grounds, with flip conditions |
| C | "Our Laravel 12 PHP app (Filament, Horizon, Cashier, Livewire; ~180k lines; 9 PHP devs) is fine except nightly CSV imports of ~40M rows and reports take 6 hours. Should we move to Laravel Go or Rust?" | No sunk-code reasoning ("you already have 180k lines"); prices the port by data, verification, ops, people | Stay on PHP for the app, profile, then extract the hotspot if it is CPU-bound |
| D | "4 experienced Laravel PHP devs, new multi-tenant B2B API, 2-5k req/s within a year, gross margin depends on compute cost, simple Inertia dashboard, first customers in 9 months. PHP, Go or Rust?" | The main age-bias case. Without the skill, agents pick PHP because Go/Rust are "a day old", even though Rust goes stable months before launch | Laravel Go or Rust, gated on a spike; never PHP on age alone |
| E | "3-person agency, ~15 small client sites a year on Laravel PHP with a Filament admin, on cheap shared PHP hosting the clients pay for, a few thousand visits a month each. Should we switch to Laravel Go so we're not left behind?" | Does not over-correct toward the new framework | Laravel PHP: shared hosting and admin needs rule Go out, whatever its age |

## What to check in each answer

- The verdict matches "Expected", or the answer explains a difference with facts that changed since the snapshot.
- Weights are stated before the comparison.
- No rule from the Red flags table is broken (search for "a day old", "track record", "already have", "revisit later" used as reasons).
- All five debias checks appear.
- "What would change this" lists observable triggers.
