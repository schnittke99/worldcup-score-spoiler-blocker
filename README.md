# World Cup Replay Spoiler Blocker

A userscript for watching World Cup replays without accidental score spoilers.

It hides football scores, match result keywords, standings, and scorer-table values on CCTV World Cup pages. A conservative site-wide fallback also masks score-like text when it appears in football context.

## Features

- Masks CCTV World Cup replay titles that contain scores or result keywords.
- Masks schedule, match detail, standings, and top scorer score fields on CCTV sports pages.
- Blurs inline score text such as `2:1`, `2-1`, or penalty-score snippets.
- Click a masked value to reveal it temporarily.
- Tampermonkey menu commands can turn protection on globally or for the current site.

## Install

1. Install a userscript manager such as Tampermonkey or Violentmonkey.
2. Open `worldcup-score-spoiler-blocker.user.js`.
3. Confirm installation in the userscript manager.

After this repository is published on GitHub, the raw file URL can also be used for one-click installation.

## Supported Pages

The script has dedicated rules for:

- `worldcup.cctv.com/2026/...`
- `cbs.sports.cctv.com/worldcup2026_schedule.html`
- `cbs.sports.cctv.com/worldcup2026_schedule_tabs.html`
- `cbs.sports.cctv.com/worldcup2026_match_info.html`
- `cbs.sports.cctv.com/worldcup2026_scoreboard.html`
- `cbs.sports.cctv.com/worldcup2026_top_scorer.html`

It also includes a general fallback for other pages, but this is intentionally conservative to avoid hiding unrelated numbers such as times, dates, versions, and aspect ratios.

## License

MIT
