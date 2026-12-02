<p align="center">
  <a href="https://biskit.design"><img src=".github/cover.png" alt="Biskit: 1,360 icons on a 24 px grid" width="100%"></a>
</p>

<h1 align="center">Biskit icons</h1>

<p align="center"><b>1,360 line icons on one 24 px grid, with a 1.5 px stroke. Free under MIT.</b></p>

<p align="center">
  <a href="https://biskit.design/icons"><b>Browse and search</b></a> ·
  <a href="https://biskit.design/docs/website">Docs</a> ·
  <a href="https://www.figma.com/community/file/1709750512787180611">Figma file</a> ·
  <a href="https://biskit.design/docs/mcp">MCP for coding agents</a> ·
  <a href="https://biskit.design/request">Request an icon</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/preview-dark.svg">
  <img alt="A grid of Biskit line icons" src=".github/preview-light.svg" width="100%">
</picture>

## Use an icon

### Copy the SVG

Every icon is one plain file: `icons/<name>.svg`. Strokes use `currentColor`, so an inline icon takes the
text colour around it. On [biskit.design/icons](https://biskit.design/icons) you can search by meaning, set size, colour and
stroke, and copy it as SVG or as a component for React, Vue, Svelte, Angular and React Native.

```html
<svg width="20" height="20" viewBox="0 0 24 24" fill="none" xmlns="http://www.w3.org/2000/svg" style="color: #111">
  <!-- contents of icons/search.svg -->
</svg>
```

### React

```bash
npm i github:alekseevnn/biskit-icons
```

```jsx
import { SearchIcon, ArrowRightIcon } from '@biskit/icons';

<SearchIcon />                      // 24 px, currentColor
<SearchIcon size={16} />            // the stroke scales with the size: 1 px at 16
<SearchIcon strokeWidth={2} />      // set the stroke yourself
<SearchIcon title="Search" />       // accessible name; without it the icon is aria-hidden
<ArrowRightIcon className="text-blue-600" />
```

One named export per icon (`<Name>Icon`, tree-shakable ESM, types included), no dependencies; `react` >= 18
is a peer dependency. The package installs straight from this repository; it is not on the npm registry yet.

### From a CDN

```html
<img src="https://cdn.jsdelivr.net/gh/alekseevnn/biskit-icons/icons/search.svg" width="24" height="24" alt="">
```

An `<img>` cannot take a colour from CSS: it draws black. For coloured icons inline the SVG or use the sprite.
Pin a release in production: `https://cdn.jsdelivr.net/gh/alekseevnn/biskit-icons@1.2.0/icons/search.svg`.

### Sprite

`dist/sprite.svg` holds every icon as `<symbol id="biskit-<name>">`. Put it in the page once, then:

```html
<svg width="24" height="24"><use href="#biskit-search"/></svg>
```

### Coding agents (MCP)

The Biskit MCP server lets Claude, Cursor, VS Code and Codex find an icon by meaning and write its SVG into
your code instead of guessing a name. It is free with an account: get a key and the one-click setup for
your client at [biskit.design/docs/mcp](https://biskit.design/docs/mcp).

```bash
claude mcp add --transport http biskit https://biskit.design/mcp --header "Authorization: Bearer <your key>"
```

Tools: `search_icons` (by name, tag or meaning), `list_icons` (a category, a page at a time), `get_icon`
(SVG at any size).

### Figma

The same 1,360 Line icons are a free file on [Figma Community](https://www.figma.com/community/file/1709750512787180611): make your own copy, and every icon
is a component named as it is here.

## What is in here

| Path | What |
|---|---|
| `icons/<name>.svg` | 1,360 icons, 24 × 24, stroke 1.5, round caps and joins, `currentColor` |
| `icons.json` | Name, category, tags, description and former names (`aliases`) of every icon |
| `dist/react/` | The React components (`@biskit/icons`) |
| `dist/sprite.svg` | All icons as symbols |
| `dist/icons.json` | Iconify-style `{ name: { body } }` for your own tooling |

## Rules of the set

- **Grid.** One 24 × 24 keyline grid for every icon, so they sit level next to each other.
- **Stroke.** 1.5 px at 24, round caps and joins. The stroke is part of the drawing and scales with it, so
  16 px gives 1 px and 32 px gives 2 px.
- **Names.** kebab-case, the object first, then the modifier: `folder-add`, `mail-check`, `bell-off`,
  `arrow-up-right-circle`. A number marks another drawing of the same thing: `trash`, `trash-2`.
- **Renames.** A renamed icon keeps its old name in `aliases`, and the site and the MCP server still answer to it.

## Categories

| Category | Icons | Category | Icons |
|---|---|---|---|
| [AI](https://biskit.design/icons/ai) | 39 | [Health & Science](https://biskit.design/icons/health-science) | 18 |
| [Arrows](https://biskit.design/icons/arrows) | 112 | [Home & Tools](https://biskit.design/icons/home-tools) | 33 |
| [Awards](https://biskit.design/icons/awards) | 11 | [Media](https://biskit.design/icons/media) | 107 |
| [Charts & Data](https://biskit.design/icons/charts-data) | 28 | [Nature & Space](https://biskit.design/icons/nature-space) | 22 |
| [Communication](https://biskit.design/icons/communication) | 84 | [Navigation & Places](https://biskit.design/icons/navigation-places) | 45 |
| [Crypto](https://biskit.design/icons/crypto) | 24 | [People](https://biskit.design/icons/people) | 41 |
| [Design & Layout](https://biskit.design/icons/design-layout) | 97 | [Security](https://biskit.design/icons/security) | 29 |
| [Development](https://biskit.design/icons/development) | 41 | [Shapes](https://biskit.design/icons/shapes) | 12 |
| [Devices](https://biskit.design/icons/devices) | 71 | [Shopping](https://biskit.design/icons/shopping) | 59 |
| [Education](https://biskit.design/icons/education) | 12 | [Sports & Games](https://biskit.design/icons/sports-games) | 14 |
| [Emoji & Reactions](https://biskit.design/icons/emoji-reactions) | 51 | [Text](https://biskit.design/icons/text) | 40 |
| [Essentials](https://biskit.design/icons/essentials) | 108 | [Time](https://biskit.design/icons/time) | 21 |
| [Files & Documents](https://biskit.design/icons/files-documents) | 95 | [Transport](https://biskit.design/icons/transport) | 21 |
| [Finance](https://biskit.design/icons/finance) | 81 | [Weather](https://biskit.design/icons/weather) | 23 |
| [Food & Drink](https://biskit.design/icons/food-drink) | 21 |  |  |

## More styles

Every icon is also drawn in **Bold** and **Twotone** on the same skeleton, so styles stay in step when you
switch. Those are [Biskit Pro](https://biskit.design/pricing) (Figma library, private package, MCP export) and are not in
this repository.

## Requests and fixes

- **Need an icon?** [biskit.design/request](https://biskit.design/request) or an [issue](https://github.com/alekseevnn/biskit-icons/issues).
  Say where you would use it: requested icons go into the regular updates.
- **Something drawn wrong?** Open an issue with the name and the size you use it at.
- **Pull requests.** This repository is generated from the Biskit source, so edits to files here are overwritten
  by the next release. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

[MIT](LICENSE). Use the icons in personal and commercial work, change them, ship them in a product. Keep the
licence notice with copies of the set and credit Biskit with a link to [biskit.design](https://biskit.design); with
[Pro](https://biskit.design/pricing) attribution is not needed.

Made by [Nick Alekseev](https://alekseevn.com).
