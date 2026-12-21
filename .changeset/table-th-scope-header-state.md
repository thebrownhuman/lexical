---
'@lexical/table': patch
---

[fix] Import `<th scope="col">` as a header row cell and `<th scope="row">` as a header column cell

A heading with `scope="col"` now gets `TableCellHeaderStates.ROW` and one with `scope="row"` gets `TableCellHeaderStates.COLUMN`, the same flags the same table gets when it has no `scope` attributes. Before, the two were swapped, so inserting a column between imported column headings (or a row between imported row headings) added a data cell instead of a heading.

Verify: tables imported from HTML whose `<th>` cells carry a `scope` attribute, and code that reads the header state of such cells.
