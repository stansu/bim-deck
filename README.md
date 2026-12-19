# BIM adoption decision — 5-page interactive deck

> 🌐 English | [繁體中文](README.zh-TW.md)

**Live: <https://stansu.github.io/bim-deck/>**

A five-page decision deck for management, built as a static website. Works on phone, tablet and desktop; no build step, no external fonts or tracking scripts, and it opens offline.

- Source: <https://github.com/stansu/bim-deck> (public; `noindex` and `robots.txt` included)
- Publishing source: `/docs` on the `main` branch

> This is a public demonstration deck. The figures are estimates/ranges, not a quote. Review it for confidential company details before reusing it.

## Deep links

| Purpose | URL |
| --- | --- |
| Page 2 (problems and goals) | `/?p=2` |
| Page 3, tool roles | `/?p=3&t=tool` |
| Page 3, timeline | `/?p=3&t=plan` |
| Page 4 (cost and calculator) | `/?p=4` |
| Page 5 (decision) | `/?p=5` |

## Content

| Page | Topic | Interaction |
| --- | --- | --- |
| 1 | Cover and three key numbers | — |
| 2 | Four leaks eating gross margin | **Now / 12 months later** toggle changes the same cards |
| 3 | One model, three things | **Outputs / Tools / Timeline** tabs |
| 4 | Year-one cost NT$498k, payback in 17 months | **Calculator**: drag annual case volume and hours saved; updates savings and payback live |
| 5 | Four things to decide today | **Check + copy decision summary** for messages or meeting notes |

Also: dot navigation on the right, progress bar, keyboard ← → ↑ ↓ PageUp/Down Home/End, native mobile swipe, `prefers-reduced-motion`, and print styles (one A4 per page).

## Preview locally

```bash
cd docs
python3 -m http.server 8000
# open http://localhost:8000
```

Opening `docs/index.html` directly also works, but a local server is closer to deployment.

## Updating

```bash
git add docs && git commit -m "update deck" && git push
```

GitHub Pages rebuilds from `main` / `/docs` within about a minute.

## Change the URL or make it private

- **Another repo/account:** `git remote set-url origin <new URL>`, then reset Pages in Settings.
- **Back to private:** free accounts do not serve Pages from private repositories; the site goes offline but content remains.
- **Custom domain:** add `CNAME` in `docs/` and point DNS to `stansu.github.io`.

## Structure

```
docs/
├── index.html      content (five <section class="page">)
├── style.css       visual design and responsive rules (CSS variables at top)
├── app.js          navigation, tabs, calculator, copy summary
└── .nojekyll       prevent Jekyll processing
```

## Changing numbers

- **Page text:** edit `docs/index.html`.
- **Cover numbers:** `.stats` in `index.html`.
- **Calculator:** the constants at the top of `app.js` (`COST_Y1`, `OPEX_Y2`, `HOURS_PER_CASE`, `RATE`, `REWORK_PER_CASE`, `NEWBIZ_PER_CASE`).
- **Colours:** `:root` in `style.css` (`--navy`, `--teal`, `--clay`).

The figures match "BIM adoption plan v2.0" and `BIM工具選型與成本試算.xlsx`: year-one cost NT$498k (cash NT$220–310k), year-two benefit NT$1.24M, payback in 17 months.

## Known limits

- No tracking or external fonts; relies on system Noto Sans TC / PingFang TC / Microsoft JhengHei.
- `:has()` is used only for a "highlight after check" decoration; older browsers lose that visual cue but not functionality.
- Content is estimates and ranges, not a quote.

## Tests and verification

This is a static site with no automated tests. Manual checks:

- Serve locally and test the deep links `?p=2`, `?p=3&t=tool`, `?p=3&t=plan`, `?p=4`, `?p=5`.
- Test tab switching, the annual-volume / hours-saved calculator, check-and-copy decision summary, printing (one A4 per page), keyboard navigation and mobile swipe.
- Confirm `prefers-reduced-motion` and the absence of external fonts/tracking.

Before reusing real company data, confirm there is no confidential content.

## License

No license file yet. See the repository for the current status.
