# skrub slide theme

One shared RevealJS theme for every deck in this repo, so all the talks look
the same and a fix only has to be made once.

## How decks get it

`_quarto.yml` at the repo root points the `revealjs` format at these files:

- `theme/style.css` (`css`)
- `theme/title-slide.html` (`template-partials`)
- `theme/progress-sections.html` (`include-after-body`)

Quarto resolves those paths relative to the repo root (the folder with
`_quarto.yml`), so any deck under `slides/<deck>/` picks the theme up without
extra config. Render from the repo root, e.g.
`pixi run quarto render slides/talk-30-min/slides.qmd`.

The title-slide logos are referenced as `../../theme/images/...` so they load
from the rendered HTML in `slides/<deck>/slides.html`.

## Custom classes

Use them in the Quarto markdown:

| Markdown | What it does |
| --- | --- |
| `[words]{.emph}` | Blue, bold inline text |
| `[words]{.accent}` | Orange, bold inline text |
| `[words]{.muted}` | Grey, slightly smaller text |
| `[0.12]{.badge .badge-orange}` | Orange pill |
| `[new]{.badge .badge-blue}` | Blue pill |
| `[beta]{.badge .badge-navy}` | Navy pill |
| `::: {.card}` … `:::` | Neutral card with a navy top edge |
| `::: {.card-orange}` … `:::` | Orange card |
| `::: {.card-blue}` … `:::` | Blue card |
| `[Heading]{.card-title}` | Card heading (use this instead of `###`, see below) |
| `::: {.takeaway}` … `:::` | Orange "key point" strip |
| `# Act 1 {.section-navy}` | Dark navy divider slide (white text, full-slide background) |

Also supported: the usual `.smaller` / `.bigger` text classes, `.columns`,
callouts, `{.incremental}`, and auto-animate.

### Card headings

Do **not** put a `###` heading inside a card. Pandoc's section-divs turns it
into a new section, and Reveal then shows it as a slide of its own: the card
splits and the heading ends up on a separate slide (with a blank card left
behind).

Use a `card-title` span for the first line instead:

```markdown
::: {.card-blue}
[Two consequences]{.card-title}

- Nothing forces those steps to respect the split.
- You must copy them at prediction time.
:::
```

The span looks exactly like an `h3` inside a card. Raw HTML `<h3>` also stays
inside the card if you need real heading markup.

### Graph reveal

`graph-reveal` fades an SVG in step with a highlighted code block. Wrap the
image stack in `.graph-reveal` and add `.g-step-1` … `.g-step-5` to the
individual SVGs. Put the code block in a `::: {.decl-pipeline}` fragment with
`code-line-numbers` steps; each code step reveals the next graph step. The
machinery is generic and does not mention any particular model.

## Title slide

`theme/title-slide.html` shows the title, subtitle, author, institute and date,
followed by the three logos: **skrub**, **probabl** and **Inria**
(`theme/images/`). The Inria wordmark is sized by width and the probabl mark is
made a little smaller because it reads heavier than the skrub splash.

## Progress bar

`theme/progress-sections.html` replaces Reveal's thin line with one clickable
segment per level-1 `#` heading. A segment is sized by the number of slides in
that section and fills as the talk advances. Slides before the first `#` become
a single "Introduction" segment. There is nothing to configure: add or remove
`#` headings and the bar follows.

## Rendering notes

Render from the repo root so Quarto finds `_quarto.yml` and the shared theme:

```bash
pixi run quarto render slides/<deck>/slides.qmd
pixi run render-intro-2026      # shortcut for the 2026 intro deck
```

A folder whose name starts with `_` does not get the project settings, so the
theme is not applied there. Use a normal folder name for a new deck.

Decks with executed cells set `freeze: auto`: the results are stored in
`_freeze/` and re-used until the source changes. The copied reveal.js files
under `_freeze/**/libs/` are regenerated on render and are git-ignored; only
the small `execute-results/*.json` files matter.

If `skrub`'s `.skb.draw_graph()` fails with a graphviz plugin error, run
`pixi run dot -c` once to register the plugins, then render again.

## Opting out

A deck that wants to stand alone can set its own `css:`,
`template-partials:` or `include-after-body:` in its front matter; those win
over the project settings for that document. Leaving them out gives the shared
theme.
