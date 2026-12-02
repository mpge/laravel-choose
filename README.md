<h1 align="center">laravel-choose</h1>

<h3 align="center">A Claude Code and Codex skill that picks Laravel PHP, Laravel Go or Laravel Rust for your project, and shows its working.</h3>

<p align="center">
  <a href="#install"><b>Install</b></a> ·
  <a href="skills/laravel-choose/SKILL.md"><b>The skill</b></a> ·
  <a href="skills/laravel-choose/references/frameworks.md"><b>Framework facts</b></a>
</p>

## What it does

Ask your agent "which Laravel should we use?" and it reads your project, pins down the requirements that matter (workload, timeline, team, the capabilities you need, cost, deployment), weighs them before looking at the frameworks, and recommends one of the three, or a split such as a PHP app with a Rust ingest service.

Without help, agents tend to give the same answer every time, for the wrong reasons:

- **"Go and Rust are new, so pick PHP."** The skill treats newness as a specific risk with a date on it. If the framework will be stable before your first users, it barely counts.
- **"You already have a lot of PHP."** Code is cheap now. The skill prices a change by what is still expensive: data migration, proving the new code behaves the same, operations and the team's skills.
- **"You said Rust, so Rust."** Or the agent's own default. The skill runs an equal-maturity test, a lean test, symmetric skepticism about every claim, a steelman of each option it rejects and a pre-mortem of the one it picks, and puts the results in the answer.

It also tells you what would change its mind, so you know when to ask again.

## Install

**Claude Code** (as a plugin):

```text
/plugin marketplace add mpge/laravel-choose
/plugin install laravel-choose@laravel-choose
```

Or copy the skill folder:

```bash
git clone https://github.com/mpge/laravel-choose
cp -r laravel-choose/skills/laravel-choose ~/.claude/skills/
```

**Codex**:

```bash
git clone https://github.com/mpge/laravel-choose
cp -r laravel-choose/skills/laravel-choose ~/.codex/skills/
```

Then ask your agent: *"Should this project use Laravel PHP, Go or Rust?"*

## What's inside

| File | What it does |
|---|---|
| [`SKILL.md`](skills/laravel-choose/SKILL.md) | The process: refresh facts, read the project, requirements and weights, price changes, maturity check, debias checks, the recommendation |
| [`references/frameworks.md`](skills/laravel-choose/references/frameworks.md) | Dated snapshot of status, capabilities, published benchmarks and where to refresh them |
| [`tests/scenarios.md`](tests/scenarios.md) | Pressure scenarios with expected verdicts, to re-run after changing the skill |

Laravel Go and Laravel Rust were in their first betas when this was written (December 2026). The skill checks the official pages before deciding, and the snapshot is updated as they move.

## License

MIT. See [LICENSE](LICENSE).
