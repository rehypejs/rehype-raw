# rehype-raw

[![Build][badge-build-image]][badge-build-url]
[![Coverage][badge-coverage-image]][badge-coverage-url]
[![Downloads][badge-downloads-image]][badge-downloads-url]
[![Size][badge-size-image]][badge-size-url]

**[rehype][github-rehype]** plugin to parse the tree (and raw nodes) again,
keeping positional info okay.

## Contents

* [What is this?](#what-is-this)
* [When should I use this?](#when-should-i-use-this)
* [Install](#install)
* [Use](#use)
* [API](#api)
  * [`Options`](#options)
  * [`unified().use(rehypeRaw[, options])`](#unifieduserehyperaw-options)
* [Compatibility](#compatibility)
* [Security](#security)
* [Related](#related)
* [Contribute](#contribute)
* [License](#license)

## What is this?

This package is a [unified][github-unified] ([rehype][github-rehype]) plugin
to parse a document again.
To understand how it works,
requires knowledge of ASTs
(specifically, [hast][github-hast]).
This plugin passes each node and embedded raw HTML through an HTML parser
([`parse5`][github-parse5]),
to recreate a tree exactly as how a browser would parse it,
while keeping the original data and positional info intact.

**unified** is a project that transforms content with abstract syntax trees
(ASTs).
**rehype** adds support for HTML to unified.
**hast** is the HTML AST that rehype uses.
This is a rehype plugin that parses the tree again.

## When should I use this?

This plugin is particularly useful when coming from markdown and wanting to
support HTML embedded inside that markdown
(which requires passing `allowDangerousHtml: true` to `remark-rehype`).
Markdown dictates how,
say,
a list item or emphasis can be parsed.
We can use that to turn the markdown syntax tree into an HTML syntax tree.
But markdown also dictates that things that look like HTML,
are passed through untouched,
even when it just looks like XML but doesn’t really make sense,
so we can’t normally use these strings of “HTML” to create an HTML syntax tree.
This plugin can.
It can be used to take those strings of HTML and include them into the syntax
tree as actual nodes.

If your final result is HTML and you trust content,
then “strings” are fine
(you can pass `allowDangerousHtml: true` to `rehype-stringify`,
which passes HTML through untouched).
But there are two main cases where a proper syntax tree is preferred:

* rehype plugins need a proper syntax tree as they operate on actual nodes to
  inspect or transform things,
  they can’t operate on strings of HTML
* other output formats (React, MDX, etc) need actual nodes and can’t handle
  strings of HTML

This plugin is built on [`hast-util-raw`][github-hast-util-raw],
which does the work on syntax trees.
rehype focusses on making it easier to transform content by abstracting such
internals away.

## Install

This package is [ESM only][github-gist-esm].
In Node.js (version 16+),
install with [npm][npmjs-install]:

```sh
npm install rehype-raw
```

In browsers with [`esm.sh`][esmsh]:

```html
<script type="module">
  import rehypeRaw from 'https://esm.sh/rehype-raw@7?bundle'
</script>
```

## Use

Say we have the following markdown file `example.md`:

```markdown
<div class="note">

A mix of *markdown* and <em>HTML</em>.

</div>
```

…and our module `example.js` looks as follows:

```js
import rehypeDocument from 'rehype-document'
import rehypeFormat from 'rehype-format'
import rehypeRaw from 'rehype-raw'
import rehypeStringify from 'rehype-stringify'
import remarkParse from 'remark-parse'
import remarkRehype from 'remark-rehype'
import {read} from 'to-vfile'
import {unified} from 'unified'

const file = await unified()
  .use(remarkParse)
  .use(remarkRehype, {allowDangerousHtml: true})
  .use(rehypeRaw)
  .use(rehypeDocument, {title: '🙌'})
  .use(rehypeFormat)
  .use(rehypeStringify)
  .process(await read('example.md'))

console.log(String(file))
```

…now running `node example.js` yields:

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <title>🙌</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
  </head>
  <body>
    <div class="note">
      <p>A mix of <em>markdown</em> and <em>HTML</em>.</p>
    </div>
  </body>
</html>
```

## API

This package exports no identifiers.
The default export is [`rehypeRaw`][api-rehype-raw].
It exports the additional [TypeScript][] type
[`Options`][api-options].

The `Raw` node type is registered by and exposed from
[`remark-rehype`][github-remark-rehype].

### `Options`

Configuration (TypeScript type).

###### Fields

* `passThrough` (`Array<string>`, optional)
  — list of custom hast node types to pass through (as in, keep);
  if the passed through nodes have children,
  those children are expected to be hast again and will be handled;
  this option is a bit advanced as it requires knowledge of ASTs,
  so we defer to the docs in [`hast-util-raw`][github-hast-util-raw]
* `tagfilter` (`boolean`, default: `false`)
  — whether to disallow irregular tags in `raw` nodes according to
  [GFM tagfilter][github-gfm-tagfilter];
  this affects the following tags,
  grouped by their kind:
  `RAWTEXT` (`iframe`, `noembed`, `noframes`, `style`, `xmp`),
  `RCDATA` (`textarea`, `title`),
  `SCRIPT_DATA` (`script`),
  `PLAINTEXT` (`plaintext`);
  when you know that you do not want authors to write these tags,
  you can enable this option to prevent their use from running amok

### `unified().use(rehypeRaw[, options])`

Parse the tree (and raw nodes) again,
keeping positional info okay.

###### Parameters

* `options` ([`Options`][api-options], optional)
  — configuration

###### Returns

Transform ([`Transformer`][github-unified-transformer]).

## Compatibility

Projects maintained by the unified collective are compatible with maintained
versions of Node.js.

When we cut a new major release,
we drop support for unmaintained versions of Node.
This means we try to keep the current release line,
`rehype-raw@7`,
compatible with Node.js 16.

## Security

The `allowDangerousHtml` option in [`remark-rehype`][github-remark-rehype] is
dangerous,
so see that plugin on how to make it safe.
Otherwise,
this plugin is safe.
Pass [`tagfilter`][api-options] to also prevent irregular tags,
such as `script`,
from running amok.

## Related

* [`syntax-tree/hast-util-raw`][github-hast-util-raw]
  — the utility that does the work
* [`remarkjs/remark-rehype`][github-remark-rehype]
  — turn markdown into HTML to support rehype
* [`rehypejs/rehype-sanitize`][github-rehype-sanitize]
  — sanitize HTML

## Contribute

See
[`contributing.md`][health-contributing]
in
[`rehypejs/.github`][health]
for ways to get started.
See [`support.md`][health-support] for ways to get help.

This project has a [code of conduct][health-coc].
By interacting with this repository,
organization,
or community you agree to abide by its terms.

## License

[MIT][file-license] © [Titus Wormer][wooorm]

<!-- Definitions -->

[api-options]: #options

[api-rehype-raw]: #unifieduserehyperaw-options

[badge-build-image]: https://github.com/rehypejs/rehype-raw/workflows/main/badge.svg

[badge-build-url]: https://github.com/rehypejs/rehype-raw/actions

[badge-coverage-image]: https://img.shields.io/codecov/c/github/rehypejs/rehype-raw.svg

[badge-coverage-url]: https://codecov.io/github/rehypejs/rehype-raw

[badge-downloads-image]: https://img.shields.io/npm/dm/rehype-raw.svg

[badge-downloads-url]: https://www.npmjs.com/package/rehype-raw

[badge-size-image]: https://img.shields.io/bundlejs/size/rehype-raw

[badge-size-url]: https://bundlejs.com/?q=rehype-raw

[esmsh]: https://esm.sh

[file-license]: license

[github-gfm-tagfilter]: https://github.github.com/gfm/#disallowed-raw-html-extension-

[github-gist-esm]: https://gist.github.com/sindresorhus/a39789f98801d908bbc7ff3ecc99d99c

[github-hast]: https://github.com/syntax-tree/hast

[github-hast-util-raw]: https://github.com/syntax-tree/hast-util-raw

[github-parse5]: https://github.com/inikulin/parse5

[github-rehype]: https://github.com/rehypejs/rehype

[github-rehype-sanitize]: https://github.com/rehypejs/rehype-sanitize

[github-remark-rehype]: https://github.com/remarkjs/remark-rehype

[github-unified]: https://github.com/unifiedjs/unified

[github-unified-transformer]: https://github.com/unifiedjs/unified#transformer

[health]: https://github.com/rehypejs/.github

[health-coc]: https://github.com/rehypejs/.github/blob/main/code-of-conduct.md

[health-contributing]: https://github.com/rehypejs/.github/blob/main/contributing.md

[health-support]: https://github.com/rehypejs/.github/blob/main/support.md

[npmjs-install]: https://docs.npmjs.com/cli/install

[typescript]: https://www.typescriptlang.org

[wooorm]: https://wooorm.com
