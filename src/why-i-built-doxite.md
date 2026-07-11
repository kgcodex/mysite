# Why I Built Doxite

Most static site generators feel like magic boxes: you write Markdown, run a build command, and a complete website appears. That’s convenient, but it also hides the most interesting part — how the system actually works.

I built *Doxite* because I wanted to understand the full pipeline behind a static site generator from first principles:

- how Markdown is parsed
- how inline syntax becomes HTML
- how blocks like headings, lists, quotes, and code fences are recognized
- how the final HTML pages are assembled

I didn’t want to wrap an existing Markdown library and call it done. The goal was to build something small enough to fully understand, but still practical enough to evolve into a usable developer tool.

## What I wanted from the project

I wanted the project to have a few clear properties:

- a custom Markdown parser instead of a library wrapper
- an HTML node-based rendering system
- a small CLI for initializing and building sites
- a simple project structure where content lives in Markdown files
- an implementation that is easy to read, extend, and test

That meant making some tradeoffs. I’m not trying to build a fully CommonMark-compliant parser from day one. Instead, Doxite focuses on the subset of Markdown that is most useful for a lightweight docs/blog generator:

- headings
- paragraphs
- blockquotes
- ordered and unordered lists
- fenced code blocks
- inline formatting like _bold_, _italic_, `code`, [links](https://example.com), and images.
- ![images](https://picsum.photos/120)

## Why not just use an existing library?

There are already great Markdown libraries in Python. If the goal was purely shipping a product as fast as possible, I’d probably use one of them.

But this project is as much about systems understanding as it is about the final tool. Writing the parser forced me to think about:

- stream parsing vs tokenization
- how to handle malformed syntax
- how to separate block parsing from inline parsing
- how to represent HTML as an AST instead of string concatenation

That learning is the main reason Doxite exists.

## Where Doxite is today

Right now, Doxite already has:

- a working Markdown parser
- support for the main block and inline constructs I wanted
- an HTML node rendering pipeline
- a basic CLI with `doxite init`, `doxite build`, `doxite serve`.

The next step is turning that parser into a full static site generator.

If you want to see how the parser was built, continue to [Writing a Markdown Parser from Scratch](writing-a-markdown-parser.html).

Or go back to the [home page](index.html).
