# What’s Next for Doxite

Doxite already has the most important low-level component: a custom Markdown parser that can turn Markdown into HTML. It also has the beginnings of a CLI.

The next phase is about turning those pieces into a coherent tool.

## Immediate next steps

### 1. Internal template handling

Right now the template system is intentionally simple. The plan is to keep a built-in base template inside the package and inject rendered page content into it.

That keeps the initial user flow clean while still allowing Doxite to produce complete HTML pages.

## Medium-term goals

After the build flow works, the next useful features are:

- `doxite watch` for rebuilding automatically during development
- frontmatter support for page metadata
- better page title / metadata injection
- more polished project scaffolding

## Parser improvements I may revisit

The parser is already good enough for the first release, but there are still areas that could be improved later:

- paragraph grouping rules
- more explicit block termination behavior
- additional Markdown constructs
- cleaner quote rendering semantics

The important thing is that the parser architecture is already good enough to build on.

## Why I’m happy with the current direction

One thing I like about Doxite is that it has stayed small. It’s easy for a project like this to grow into a complicated half-framework. I’d rather keep it opinionated and understandable.

If Doxite becomes a tool where someone can:

1. initialize a project
2. write Markdown files
3. build a static site
4. understand how the whole thing works

then it will have achieved exactly what I wanted from it.

## Read the full series

- [Why I Built Doxite](why-i-built-doxite.html)
- [Writing a Markdown Parser from Scratch](writing-a-markdown-parser.html)
- [From Parser to Static Site Generator](from-parser-to-ssg.html)

Or return to the [home page](index.html).
