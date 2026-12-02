# bagz

My agent skills (Claude Code and compatible agents). Each skill is a folder in `skills/` with a `SKILL.md`.

| Skill | What it does | Use it when |
|---|---|---|
| [`bro-explain`](skills/bro-explain/SKILL.md) | Turns a topic or a decision to analyse into a short multi-page HTML guide in my house style, written straight away without a confirmation step: visual first (each section is one idea around one diagram, chart or table), sidebar with the pages and their sections, isometric architecture maps, sequences, comparisons, light and dark theme. | "guide", "explainer", "explain X", "walk me through", "analyse", "should I…", "which is better", "HTML doc", "page to present" |
| [`swag-it-out`](skills/swag-it-out/SKILL.md) | Proposes a UI for a project or a feature with several variants to compare, either as a standalone HTML mockup or as throwaway variants inside the running app. Builds the variants itself, explains them in an info panel on the picker, and calls my usual design skills: `design-taste-frontend`, `better-ui`, `emil-design-eng`, and `web-design-engineer` for web projects. | "mockup", "mock up the UI", "propose a UI for…", "how could this screen look", "try variants in the app" |
| [`bless-this-pr`](skills/bless-this-pr/SKILL.md) | Approves a GitHub PR with a GIF. | "FDA", "approve this PR" |
| [`feds-knockin-pr`](skills/feds-knockin-pr/SKILL.md) | Reviews a GitHub PR the way I do: scrutiny that depends on the kind of PR, questioning comments and suggestions, and nothing posted until I approve the draft. | "review this PR", "look at this PR" |

## Install a skill

Clone the repo, then put the skill folder in your `.claude/skills` folder. There are two ways: copy it, or link it.

```bash
git clone https://github.com/saliougaye/bagz.git
mkdir -p ~/.claude/skills
```

**Copy.** A snapshot: the installed skill does not change until you copy it again.

```bash
cp -R bagz/skills/bro-explain ~/.claude/skills/
```

**Symlink.** The installed skill is the folder in the clone, so `git pull` updates it with no extra step.

```bash
ln -s "$(pwd)/bagz/skills/bro-explain" ~/.claude/skills/bro-explain
```

Do not move or delete the clone while the link is in use. Replace `bro-explain` with `swag-it-out` to install the other skill.

`~/.claude/skills/` makes the skill available in every project. To use it in one project only, use that project's `.claude/skills/` instead.

To update a copy, pull the repo and copy the folder again (replace the old one first). A symlink only needs `git pull`.

Then run `/bro-explain`, or just ask for a guide: the skill triggers on its own.

## Requirements

| Skill | Needs |
|---|---|
| `swag-it-out` | The design skills it calls (`design-taste-frontend`, `better-ui`, `emil-design-eng`, `web-design-engineer`) installed in the same environment. If some are missing, it offers to install them with `npx skills` (needs Node). If you say no, it carries on without them. |
| `bless-this-pr` | GitHub CLI (`gh`) logged in |

The guides themselves need only a browser and open from `file://`; fonts load from Google Fonts and fall back to system fonts offline.

## License

[MIT](LICENSE).
