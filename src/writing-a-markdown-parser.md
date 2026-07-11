# Writing a Markdown Parser from Scratch

The parser is the core of Doxite. Before there could be a site generator, there needed to be a way to turn Markdown into a structured HTML representation.

## The basic idea

Doxite’s parser works in two layers:

1. **Block parsing** — detect larger structures like headings, lists, blockquotes, paragraphs, and fenced code blocks.
2. **Inline parsing** — parse formatting inside text blocks, such as _bold_, _italic_, `inline code`, [links](https://google.com), and images.

![images](https://picsum.photos/100)

That separation turned out to be important. If everything is handled in one pass, the logic becomes messy very quickly.

## Block parsing

At the block level, the parser reads Markdown line by line and classifies each line into one of a few categories:

- heading
- blockquote
- unordered list
- ordered list
- fenced code block
- paragraph

For example, a line beginning with `#` becomes a heading, while a line beginning with `- ` becomes an unordered list item.

Some blocks are multi-line, so the parser needs to keep consuming lines until the block ends. Code fences, blockquotes, and lists all fall into that category.

## Inline parsing

Once a block of text is identified, Doxite runs an inline parser over it. That parser handles:

- *bold*
- _italic_
- `inline code`
- [links](https://example.com)
- ![images](https://picsum.photos/80)

For example, this Markdown:

```markdown
This is _bold_, _italic_, `code`, a [link](https://google.com), and an 
![image](https://picsum.photos/90).
```

renders into HTML that looks like:

```html
<p>
  This is <b>bold</b>, <i>italic</i>, <code>code</code>, a
  <a href="https://google.com">link</a>, and an
  <img src="https://picsum.photos/90" alt="image" />.
</p>
```

## AST-style rendering

Instead of directly concatenating HTML strings during parsing, Doxite builds HTML node objects and renders them afterwards.

That gives a few advantages:

- rendering logic is isolated from parsing logic
- the output structure is easier to test
- it becomes easier to add transformations later

## Tradeoffs

The parser is intentionally lightweight. It is not trying to implement every Markdown edge case. The focus is on building something:

- deterministic
- understandable
- fast enough for a small SSG
- easy to extend later

That means there are places where Doxite behaves more like a custom Markdown dialect than a standards-complete CommonMark parser.

## Example constructs currently supported

### Inline formatting

This sentence contains *bold text*, _italic text_, `inline code`, a [link](https://example.com), and images.
![image](https://picsum.photos/70)

### Blockquote

> A parser is easier to evolve when block parsing and inline parsing are clearly separated.

### Ordered list

1. Tokenize the input
2. Parse blocks
3. Parse inline syntax
4. Render HTML

## Next step

Once the parser existed, the obvious next question was: how do you turn it into a real static site generator?

That’s what the next post covers: [From Parser to Static Site Generator](from-parser-to-ssg.html).

You can also go back to [Why I Built Doxite](why-i-built-doxite.html) or return to the [home page](index.html).
