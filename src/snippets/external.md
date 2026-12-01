# Use with external tools
Currently the best ways to communicate is using

1. Preprocessing. The tool should generate Typst file
2. Read values from a compiled document with `typst eval --in`. See [command-line queries](https://typst.app/docs/reference/introspection/query/#command-line-queries).
3. WebAssembly plugins. See the docs [there](https://typst.app/docs/reference/foundations/plugin/).

For examples of WebAssembly plugins, see [packages](../packages/index.md).

## Check that a line still fits

A shell script can use `typst eval --in` to check the layout of a document. Save this line in `terms.typ`. The two labels mark its first and last words.

```typ
#set page(width: 14em, margin: 1em)
#box[Payment]<first> due on #box[receipt]<last>
```

The boxes have the same text style. When their words share a line, their top edges have the same vertical position on the same page.

```sh
typst eval --in terms.typ '{
  let first = locate(<first>).position()
  let last = locate(<last>).position()
  assert(first.page == last.page and first.y == last.y, message: "payment terms wrapped")
}'
```

Try changing the page width to `8em`. The last word moves to a second line and the command exits with an error.
