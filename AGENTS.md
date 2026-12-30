# Instructions for coding agents

Read this before changing anything. What the theme must do is in
[REQUIREMENTS.md](REQUIREMENTS.md); how to use and set it up is in README.md, and
[CONTRIBUTING.md](CONTRIBUTING.md) has the detailed coding standards.

## WordPress skills

Before changing this repo's code, read and follow:
- `.claude/skills/wp-block-themes/SKILL.md`: theme.json, templates, parts, style variations and debugging.
- `.claude/skills/wp-patterns/SKILL.md`: pattern headers, block markup, design tokens and escaping.

## Commands

| Command | What it does |
|---|---|
| `composer install` / `npm ci` | Install the development tools |
| `composer lint` | PHP syntax of every file |
| `composer phpcs` / `composer phpcbf` | WordPress Coding Standards / fix what can be fixed |
| `composer security` | Every security finding (escaping, input, nonces, SQL) |
| `composer phpstan` | Static analysis |
| `npm run lint` | CSS lint |
| `npm run validate:theme-json` | `theme.json` and `styles/*.json` against their schema |
| `composer make-pot` | Refresh the translation template in `languages/`; commit it after text changes |
| `bin/presubmit/run.sh` | Theme Check, then every page type rendered with `WP_DEBUG` (WordPress Playground) |

There is no build step. CI runs all the checks on every pull request, plus the
security sniffs on the lines the change touches.

## Layout

- `style.css`: the theme header only. Styles go in `theme.json` and `assets/css/`.
- `theme.json`: settings and styles (palette, fonts, sizes, spacing, layout).
- `functions.php`: assets, the menu location, block styles, pattern categories and
  small block filters.
- `assets/css/theme.css`: layout, block styles and icons (front end and editor);
  `dark.css`: the dark palette; `editor.css`: editor-only tweaks.
- `assets/js/theme.js`: the light and dark toggle. `assets/fonts/`: bundled fonts.
- `templates/`, `parts/`: block markup (HTML, no PHP).
- `patterns/`: `page-*.php` are full pages, `hidden-*.php` hold the templates' own
  text, the rest are sections.
- `languages/`: translation template. `styles/`: style variations (none yet).
- `bin/`: developer scripts. `.github/`: CI, release and deploy workflows.
- `.distignore` decides what ships: anything not listed there is in the zip.

## Theme rules

- No plugin territory: custom blocks, post types, taxonomies, shortcodes and settings
  pages belong in a plugin.
- Use the `theme.json` presets for colours, spacing and font sizes, not fixed values.
- Text a visitor reads goes in a pattern, translated and escaped. Templates and parts
  are HTML and can't be translated, so they include a `hidden-*` pattern.
- Pattern slugs start with `shaili/`, PHP functions with `shaili_`, and CSS classes
  and handles with `shaili-`.
- Right-to-left languages are supported: use logical CSS properties.
- Load nothing from other sites, and list every bundled image, icon or font with its
  licence under `== Resources ==` in `readme.txt`.

## Rules for this repo

- Every change starts with a GitHub issue, one per change, with a type label
  (`enhancement`, `fix`, `security`, `maintenance`).
- Work on a branch and open a pull request that closes the issues (`Closes #N`, one
  line each). It is squash-merged; `main` is protected.
- Releases are automatic: a merge that changes the shipped files makes one. Never edit
  the version in `style.css` or the changelog in `readme.txt` by hand; the changelog
  comes from the closed issues' titles.
- Escape output late; validate and sanitize any input.
- No credits to an AI tool in commits or pull requests, and never write the phrases
  that skip CI in a pull request title or body.

## Repo standard
This repo follows [WP Repo Standard](https://github.com/wpgenius/wp-repo-standard). In every session, whatever the task, run this once before your final message:

    grep -ohE 'linked-issue@[0-9a-f]+ # v[0-9.]+|plugin version: [0-9.]+' .github/workflows/linked-issue.yml .github/standard-version

If the `linked-issue` version is newer than the `plugin version`, end your message with one line: WP Repo Standard has an update (from the `plugin version` to the `linked-issue` version; these are the standard's versions, not this project's), and `/wp-repo-standard:adopt` takes it, after updating the WP Repo Standard plugin. Never run it without a yes. If they're equal, say nothing.

Claude Code only: if you have no `wp-repo-standard` skills in this session, the plugin isn't installed on this computer. End your message with one line that offers it, and install it only after a yes (skip this if the user has said no before):

    claude plugin marketplace add wpgenius/wp-repo-standard && claude plugin install wp-repo-standard@wpgenius
