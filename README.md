# Editorial themes for adocBook

Two themes for [adocBook](https://github.com/mcpride/adocbook) after the
[Editorial](https://html5up.net/editorial) design by HTML5 UP: headings in
Roboto Slab, coral lines under the title and the menu bar, and a sidebar with
the chapters in capitals.

- **Editorial Light** is white, like the original.
- **Editorial Dark** is the same in dark grey, with the same coral. When it's
  printed, it uses the colours of Editorial Light, because browsers don't print
  backgrounds.

The title of the page is in the menu bar, after the title of the book, not
above the text. When printing, it's above the text again, because the menu bar
isn't printed. A footer with copyright, imprint and so on can go at the end of
the sidebar, like in Editorial. The text uses the whole width of the page,
instead of the narrow column of the built-in themes.

This directory is a sample book that uses them. To see it, run this here:

```sh
adocbook serve --open
```

## Files

- `theme/editorial.css` holds both themes. All its rules only apply while one
  of them is selected, so the other themes keep working.
- `theme/head.hbs` adds "Editorial Light" and "Editorial Dark" to the theme
  menu, puts the title of the page in the menu bar and the footer in the
  sidebar.
- `theme/header.hbs` holds the footer. This file belongs to the book: the
  sample footer in it is only an example.
- `theme/fonts/` holds Roboto Slab. It's part of the book, so readers don't load
  anything from Google.

## Using them in another book

Copy the `theme` directory into the book, next to `book.toml`, and add this to
`book.toml`:

```toml
[output.html]
default-theme = "editorial-light"
preferred-dark-theme = "editorial-dark"
additional-css = ["theme/editorial.css"]
```

"Auto" in the theme menu then chooses Editorial Light or Editorial Dark, like
the reader's system.

If the book already has a `theme/head.hbs`, add the script from this one to it.
If it already has a `theme/header.hbs`, add the `<template>` from this one to
it.
If it has its own `theme/index.hbs`, add the menu entries there instead:

```html
<li role="none"><button role="menuitem" class="theme" id="mdbook-theme-editorial-light">Editorial Light</button></li>
<li role="none"><button role="menuitem" class="theme" id="mdbook-theme-editorial-dark">Editorial Dark</button></li>
```

On Windows, Roboto Slab needs an adocBook that includes the fix for fonts in
`theme/fonts/`. With an older one, the headings fall back to another serif font.

## The footer

The footer is the `<template id="editorial-footer">` in `theme/header.hbs`. Its
content can be any HTML. It's at the end of the sidebar; while the sidebar is
closed, for example on phones, it's at the end of the page instead. It isn't
printed. Without the template, there's no footer.

`theme/header.hbs` is a Handlebars template, so the footer can differ by
language, and links to pages of the book start with `{{ path_to_root }}`:

```hbs
<template id="editorial-footer">
{{#if (eq language "de")}}
    <p>© 2026 Ihr Name. Alle Rechte vorbehalten.</p>
    <p><a href="{{ path_to_root }}impressum.html">Impressum</a></p>
{{else}}
    <p>© 2026 Your name. All rights reserved.</p>
    <p><a href="{{ path_to_root }}imprint.html">Imprint</a></p>
{{/if}}
</template>
```

The footer is there in the other themes too, because it belongs to the book.

## Changing them

The colours and the heading font are variables at the top of `editorial.css`.
To change them without editing the themes, add a CSS file after it, for
example:

```css
.editorial-light, .editorial-dark {
    --editorial-accent: #3b8bd0;
    --editorial-toc-title: none;   /* no heading above the chapters */
    --editorial-top-space: 3rem;   /* space above the menu bar */
    --editorial-title-space: 2rem; /* space between the menu bar and the text */
    --content-max-width: 1200px;   /* the text is as wide as the page otherwise */
}
```

The space at the top is only there on screens that are wide enough for the
sidebar. There the menu bar stays at the top while scrolling, instead of hiding
when you scroll down.

The title of the book is left out of the menu bar when there isn't room for
both titles. To leave it out always:

```css
html .menu-title .editorial-page-title + .editorial-book-title {
    display: none;
}
```

To keep the title of the page above the text, set `titleInMenuBar` in
`theme/head.hbs` to `false`.

## Licenses

- The design is based on [Editorial](https://html5up.net/editorial) by HTML5 UP,
  under the [Creative Commons Attribution 3.0](https://html5up.net/license)
  license. The sample footer credits it; keep a credit like that somewhere in
  the book.
- Roboto Slab is under the Apache License 2.0, see
  `theme/fonts/ROBOTO-SLAB-LICENSE.txt`.
