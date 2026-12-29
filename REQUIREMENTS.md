# Requirements

What this theme must do, for the people and the coding agents who change it.
Keep it short and true; update it in the same pull request as a change it describes.

## Purpose

A WordPress block theme for personal brand websites, with the site header as a
full-height sidebar and the content scrolling beside it.

## Users

- Consultants, coaches, speakers, writers and independent professionals who build
  their own site in the Site Editor.
- Their visitors, on any screen size, in light or dark mode.

## Must-have features

- Sidebar header: photo, name, tagline, availability card, call to action, icon menu
  and contact links. On phones it becomes a slim bar with a menu button.
- Light and dark mode: follows the visitor's system, with a toggle that remembers the
  choice.
- A three-pane reader for blog posts: sidebar, recent posts with the current one
  highlighted, and the post.
- Templates for blog, single post, page, archive, search and 404, plus "Page without
  title", "Wide page" and "Single post without post list".
- Page patterns (Home, Work, Speaking, Now) and section patterns.
- Block styles for paragraphs, groups, lists, separators and social icons, and icons
  added with a CSS class.
- Menu: one made in the Site Editor, else the classic "Sidebar menu", else a list of
  pages.
- Comments on posts and pages when they are open.
- Accessible: skip link, visible focus, AA contrast in both modes, named landmarks.
- Fully translatable, with right-to-left support.

## Out of scope

- Plugin territory: custom post types, shortcodes, custom blocks and other dynamic
  functionality.

## Supported versions

- WordPress 6.6 or later, tested up to 7.2.
- PHP 7.4 or later (CI checks 7.4 to 8.5).
- Node.js 22.12 or later for the development checks.

## Dependencies and outside services

- No runtime dependencies beyond WordPress; Composer and npm packages are for
  development only and don't ship.
- It does not connect to any outside service. Fonts (Fraunces and Inter) are bundled.

## Data stored

- In the visitor's browser: the light or dark choice (`shaili-theme` in localStorage).
  It is never sent to the server, and the theme sets no cookies.
- On the site: nothing of its own. Site Editor changes are saved by WordPress.
