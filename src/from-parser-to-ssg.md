# From Parser to Static Site Generator

Building the parser was only the first half of the problem. A parser can turn Markdown into HTML, but a static site generator needs to do much more than that.

It needs to:

- discover content files
- parse and render them
- wrap them in a page template
- copy static assets
- write the final site structure to an output directory

## The target workflow

The experience I want from Doxite is intentionally simple:

```bash
doxite init my-site
```

Then the user writes Markdown files inside a content directory, adds assets to a public directory, and eventually runs a build command to generate the final site.

The project structure is intentionally minimal:

```text
my-site/
├── public/
└── src/
    └── index.md
```

## The build pipeline

The pipeline I’m building now looks like this:

1. Find every Markdown file in `src/`
2. Parse the file into HTML nodes
3. Render those nodes into HTML
4. Inject the generated HTML into a base page template
5. Write the final HTML into the output directory
6. Copy everything from `public/` into the generated site

That is the point where Doxite stops being “just a parser project” and becomes a usable SSG.

## Why keep the template internal?

One design choice I like is keeping the base template inside the package instead of exposing it to the user immediately.

That means the user experience stays simple:

- write Markdown in `src/`
- put assets in `public/`
- run the build

Internally, Doxite can still inject the rendered content into a common HTML shell. That gives a clean default experience and keeps the early CLI focused.

## What the parser already enables

The parser already supports the pieces needed for a blog/docs site:

- headings
- paragraphs
- lists
- blockquotes
- fenced code blocks
- inline links and images

For example, a post can include code like this:

```python
def build_site() -> None:
    print("Building site...")
```

or a quote like this:

> The parser is the hard part. Once the rendering works, the rest of the SSG becomes mostly file orchestration.

## Where the complexity shifts

Once the parser is done, the complexity moves away from text parsing and into:

- CLI design
- file discovery
- routing and output paths
- template rendering
- copying static assets
- testing the build flow end-to-end

That’s a much more manageable kind of complexity.

## Continue reading

The next step for Doxite is polishing the build flow and turning the current prototype into something publishable.

That’s what I talk about in [What’s Next for Doxite](whats-next-for-doxite.html).

You can also go back to [Writing a Markdown Parser from Scratch](writing-a-markdown-parser.html) or return to [Home](index.html).
