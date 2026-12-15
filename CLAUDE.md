# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Contents

Public web apps, served with GitHub Pages from the root of `main` (no build step). Split off from the private `Claude` repository so they can stay public.

| File | Description |
|---|---|
| `website-hoefsmid/` | Dutch static website (HTML/CSS/JS, no build) about the dream job of farrier (hoefsmid). Pages are listed in `js/menu.js`; `informatie-hoefsmid.pdf` is a generated PDF of all pages. Master copy lives in the claude.ai project files; this folder is a mirror pushed after every change |
| `rekenhulp/index.html` | Dutch single-file, mobile-first app to learn multiplication tables for someone with (suspected) dyscalculia, an 18-year-old in an MBO animal-care course. Explanations are deliberately short (dyscalculia research: working memory): one "rows of dots" model, at most 2 shown steps per fact, one step per tap, then the learner types only the final answer; the 6 hardest facts (6×6–8×8) are looked up, not derived. Day-based Leitner repetition, no timers, at most 2 new facts per session and none if the last session was under 80% correct. Also: mbo-rekenen for animal care with a built-in calculator (feed labels, ratio table, g/kg and ml/l, 50/25/10%, dosage, time), a plus/min-tot-100 check, read-aloud (speechSynthesis) and a tafelkaart. Branded "Rekenstal" with a horse/stable theme: the learner types her name on first launch (stored only in localStorage, never in the code), practice is a show-jumping course (each correct answer is a jump, a rosette per finished course), a "Galop naar het getal" number-line estimation game, and a "Voerronde" game (weigh feed for 4 horses with scoops on an animated dial scale; targets in kilo/gram, per 100 kg body weight, or half a daily ration). Served via GitHub Pages at /<repo>/rekenhulp/. Progress is kept in localStorage |

`index.html` at the root is the start page "Hoefslag": a game-style main menu (dark forge terminal, ember/white-hot/cyan state colours, boot animation once per session, glitch selection, line-art holograms, launch transition before navigating). It is one self-contained file (inline CSS and JS, Google Fonts only); the menu items and their panel texts are in the `DATA` object in the script, and the `href`s of the menu links are the real targets. Settings (sound, effects Vol/Rustig/Uit, text size, intro) are kept in `localStorage` key `hoefslag.v1`; sounds are synthesised with Web Audio and off by default; `prefers-reduced-motion` starts in Rustig. `?demo=1` gives a deterministic run with a fake cursor and key HUD for screen recordings. The other apps keep their own look. `.nojekyll` makes Pages serve the files as they are.

## Git Workflow

After every change to any file in this repository, commit and push to GitHub:

```bash
git add <changed-files>
git commit -m "short description of change"
git push
```

## Running

No build step. Open the HTML files directly in a browser, or use the GitHub Pages address.
