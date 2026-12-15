# Usability Panel

Run a simulated usability review on a pull request, branch, or product spec. Get a report that ranks likely points of friction, shows which segments hit them, and offers a ship, iterate, or block recommendation.

[See a sample report from a fictional product spec](examples/booking-reschedule.md).

## Install

[Download usability-panel.skill](https://github.com/grahac/usability-panel/releases/download/v1.0.0/usability-panel.skill) to upload it as a custom skill.

```text
/plugin marketplace add grahac/claude_skills
/plugin install usability-panel@grahac-claude-plugins
/usability-panel:usability-panel
```

For a manual install, copy [`skills/usability-panel/`](skills/usability-panel/) into your agent's skills directory. For an uploadable bundle, run `bash script/package-skills.sh usability-panel` in this checkout to build `dist/usability-panel.skill`.

## Run a review

Start with your current branch, or pass a pull request number or a local spec path. With the Claude Code plugin installed, use commands like these.

```text
/usability-panel:usability-panel 42
/usability-panel:usability-panel docs/reschedule-spec.md
```

On the first run, review and confirm the proposed customer segments. The skill creates a reusable panel of 30 fictional personas and selects the ones likely to encounter the change. If you provide screenshots or a running preview of the reviewed revision, it can use them as evidence. Results go in `docs/usability-panel/reviews/`.

Use the report to decide what to revise or test with real people. The personas and their feedback are simulated.

Usability Panel is part of [Charlie Graham’s skills collection](https://github.com/grahac/claude_skills). MIT licensed.
