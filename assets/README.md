<!--
title: '🎨 ASSETS'
description: 'Where this project keeps what presents it: a name ready for each kind, a folder made when its first file arrives, and the rules every file follows.'
type: index
-->

<div align="center">

# 🎨 ASSETS

<a name="top"></a>

**What this project shows the world, and one set of rules for all of it.**

_No folder until its first file. A name ready for each._

</div>

---

**Every repository has this folder, whatever the project.** Every project has
something to show: a logo, a screenshot, a diagram. And every repository that
draws its README with the [Markdown
Kit](https://github.com/tannergolden/markdown) needs a home for each file the
kit generates. So `assets/` is here from the first commit, holding only this
README, and a file never has to wonder where it goes.

---

## 📁 What Goes Where

<!-- AUTO-INDEX:BEGIN dir=. style=log exclude=banners,badges,trophies,elements -->

| Entry                    | Purpose    |
| :----------------------- | :--------- |
| [`README.md`](README.md) | This file. |

<!-- AUTO-INDEX:END -->

No folder ships, so nobody scrolls past folders their project will never use.
When the first file of a kind arrives, make its folder under the name below and
give it a `README.md` that logs the files inside it, the way this one does.
🗂️ Machined Indexes redraws the table above after every push to the default
branch, with a row for each folder.

| Folder           | For                                                                                                   |
| :--------------- | :---------------------------------------------------------------------------------------------------- |
| `branding/`      | Who the project is: logo, mark, wordmark, icon, favicon, palette, and the social preview card         |
| `screenshots/`   | What it looks like: captures of the product and the terminal, still or moving, in day and night pairs |
| `diagrams/`      | How it works: architecture, flow, sequence and data drawings that Mermaid in the text cannot express  |
| `html/`          | Pages that open in a browser: previews, demos, prototypes and embeds                                  |
| `illustrations/` | Drawn artwork: hero art, empty states, spot illustrations, a mascot                                   |
| `photos/`        | Photographs of hardware, setups, people and events, resized and stripped of metadata                  |
| `icons/`         | An icon set the pages use, beyond the project's own icon in `branding/`                               |
| `video/`         | Demos and walkthroughs, through Git LFS or a release asset rather than plain git                      |
| `audio/`         | Sound the project ships or demonstrates, through Git LFS like video                                   |
| `fonts/`         | Typefaces the artwork is set in, each beside its licence                                              |
| `mockups/`       | Wireframes and design comps, from before a feature was built                                          |
| `slides/`        | Talks and decks, the source beside a PDF export                                                       |
| `print/`         | Stickers, posters and swag, at print resolution, with the bleed marked                                |

---

## 🗂️ The Four Most Projects Make First

- **`branding/`**: the logo (`logo.svg`, and `logo-dark.svg` for the night
  theme), the mark alone (`mark.svg`), the wordmark (`wordmark.svg`), the icon
  and the sizes exported from it (`icon.svg`, `icon-512.png`), the favicon
  (`favicon.svg`, `favicon.ico`) and the palette (`palette.svg`, with its tokens
  in `palette.json`). The social preview a site shows when the repository is
  linked goes here as `social-preview.png`, at 1280 × 640 pixels and under 1 MB:
  set it under **Settings → General → Social preview**, which keeps only the
  upload. A logo is a trademark as well as artwork, and this repository's
  licence grants no right to the project's name or marks, so say in the
  folder's README what others may do with them, if anything.
- **`screenshots/`**: PNG, taken at 2x and cropped to what the sentence beside
  it describes. A GIF is a screenshot that moves: under 5 MB, a few seconds
  long, showing one thing; a longer recording goes in a release asset or on a
  video host. Blur or replace anything that is not public before a capture is
  committed, and where a command's output is the point, a code block says it
  better and stays searchable.
- **`diagrams/`**: only what a Mermaid block in the document cannot draw. Prefer
  a format that is both editable and drawable, such as
  `ingest-pipeline.drawio.svg`, so the file GitHub shows is the file you edit.
- **`html/`**: GitHub shows a committed `.html` file as its source, never as a
  page, so a page here opens through a viewer or GitHub Pages. Make each one
  self-contained, its CSS and scripts inline, and give a README that should
  show it a capture in `screenshots/`.

---

## 🧩 Drawn By The Markdown Kit

A page drawn with the [Markdown Kit](https://github.com/tannergolden/markdown)
gets these too. The kit makes each folder the first time it draws into it, and
makes `assets/` too when the repository has none: a repository that never uses
the kit never sees them, one that deletes `assets/` has its drawings back on the
kit's next run, and a README log leaves them out.

| Folder            | Holds                                                                                      |
| :---------------- | :----------------------------------------------------------------------------------------- |
| `banners/`        | The header, the footer and the row of links under it                                       |
| `badges/static/`  | Every badge whose value the settings write, and the shields.io badges localized            |
| `badges/dynamic/` | Every live badge, measured by the kit or set by a workflow: the only ones in gold          |
| `trophies/`       | The trophy case: the level and next-up cards, the trophies and the achievements            |
| `elements/`       | The body's drawings: the schematic, instruments, milestones, roster, certificate, placards |

> [!NOTE]
> **The kit owns the SVGs, not the folder.** It redraws them on every run and
> takes away any it no longer draws, and leaves every other file here alone,
> this README included. Change `.github/markdown.yaml` and let it redraw: a
> hand-edited SVG is overwritten on the next run.

---

## 📏 The Rules Every Folder Follows

1. **File by kind, never by page.** A file goes in the folder for what it is,
   whichever document shows it: a diagram is a diagram whether the README or a
   design document embeds it.
2. **Name in kebab-case.** Lowercase words joined by hyphens, with a variant as
   a suffix: `-dark` for the night theme, `@2x` for double density, `-512` for a
   size in pixels. A source and its export share a name:
   `ingest-pipeline.drawio` beside `ingest-pipeline.svg`.
3. **Keep the source.** Commit the editable original beside every export, or use
   a format that is both, like `.drawio.svg`, so the next change starts from the
   source rather than a copy of it.
4. **Draw for both themes.** Anything that sits on the page's background gets a
   `-dark` twin, shown with a `<picture>`.
5. **Choose the format by kind.** SVG for anything drawn, PNG for a screenshot,
   JPEG or WebP for a photograph, GIF for motion that plays inline.
6. **Mind the size.** Under 1 MB for an image and 5 MB for a GIF. Anything
   larger, and every video and audio master, goes through Git LFS or a release
   asset, decided before the first commit.
7. **Log every file.** Each folder's README logs what is in it. Write what each
   file is and the page that shows it in its row, and the row survives every
   regeneration. A file the project did not make names its source and its
   licence there.

A light and a dark image, as a page shows them:

```html
<picture>
  <source
    media="(prefers-color-scheme: dark)"
    srcset="assets/screenshots/dashboard-dark.png"
  />
  <img
    alt="The dashboard, with three healthy services"
    src="assets/screenshots/dashboard.png"
  />
</picture>
```

---

## 🔗 Referencing An Asset

Use a **repository-relative** path from the document doing the referencing. A
document at `docs/technical/Architecture.md` reaches a diagram here as
`../../assets/diagrams/ingest-pipeline.svg`, written as an image with alt text:

<!-- Shown as inline code rather than a live image: a link checker follows a
     real markdown image, and this example names a file that does not exist. -->

`![Architecture of the ingest pipeline](../../assets/diagrams/ingest-pipeline.svg)`

> [!IMPORTANT]
> **A profile README is the exception.** It renders off-repository, where a
> relative path resolves against the viewer's page and breaks. Those need an
> absolute `raw.githubusercontent.com` URL. Everywhere else, relative wins: it
> survives a fork, a rename, and a branch.

**Always write alt text.** It is what a screen reader announces and what shows
when an image fails to load, and it is the one accessibility requirement that
costs nothing to meet.

---

## 🚫 What Does Not Live Here

- **Assets the code loads.** An icon in an application bundle, a web page's
  stylesheet, a game's sprites: they live with the code that loads them. This
  folder holds what presents the project.
- **Build output.** Compiled or bundled images belong in the build directory and
  stay out of version control. The kit's drawings are the one exception,
  committed on purpose, because a README can show only what its repository
  serves.
- **Large binaries in plain git.** Git stores every version of a file forever. A
  file past a megabyte or two goes through Git LFS or an external host.
- **Anything you do not have the rights to redistribute.** A repository is a
  redistribution.

---

<div align="center">

**Sources here. Build output elsewhere. Alt text always.**

[↑ Back to Top](#top)

<br />

Built with ❤️ by the Engineering Team. Distributed under the terms in [LICENSE](/LICENSE).

</div>
