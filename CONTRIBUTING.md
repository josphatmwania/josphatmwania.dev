# Contributing

The rules here come from MkulimaApp's `CONTRIBUTING.md`, adapted for a static site.

## Workflow

### Issues first

Every change starts from a GitHub issue. The title names the area and the outcome, for example `projects: add Gror screenshots`.

### Branches

```text
feature branch ──PR──▶ dev ──PR, after checking on a phone and a laptop──▶ master
```

- Branch from `dev`, naming it `feature/<area>`, `fix/<area>`, `chore/<area>` or `docs/<area>`.
- Open pull requests against `dev`. `master` only receives `dev` through a release PR, and `master` is what gets deployed.
- Delete your branch once it has been merged.

### Commits

Use [Conventional Commits](https://www.conventionalcommits.org), with the scope set to the section or area:

```text
feat(projects): add Gror screenshots
fix(header): menu closes after picking a link
chore(repo): set editor defaults
```

- The subject says what changed, in the present tense, with no trailing full stop.
- If there is a body, it says why. The diff already shows what.
- Make one logical change per commit.
- Don't add co-author or "generated with" trailers.

### Pull requests

1. Say what changes and why, in a few plain sentences.
2. Link the issue: `Closes #N` or `Part of #N`.
3. Add a checklist of how you checked it. Tick only what you actually did:

```markdown
- [x] Light and dark theme look right (Chrome, laptop)
- [x] Menu opens and closes (Android phone)
- [ ] Lighthouse accessibility score is still 100
```

Add Before and After screenshots for any visual change.

## Code rules

- **No hard-coding:** colours, radii and type sizes come from the custom properties at the top of `styles.css`. Don't put hex values in rules.
- **Accessibility:** use real `<a>` and `<button>` elements. Icon-only buttons get an `aria-label`. Touch targets are at least 44px. Text contrast is at least 4.5:1 in both themes.
- **Motion:** anything that moves also needs a `prefers-reduced-motion` rule.
- **Comments:** only explain a reason the code can't show. Delete any comment that repeats the code.
- **Copy:** write it yourself, in plain words. Don't reuse wording from other people's portfolios.
- **Weight:** no frameworks or trackers. Compress images before adding them (WebP or PNG, under 200 KB each).
