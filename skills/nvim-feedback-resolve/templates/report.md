# Report template

## Changes

```markdown
- Applied and verified the change to skip blank rows in `parse_rows` (`src/report/parse.py:55`). `pytest tests/test_parse.py` passed.
```

- Use one bullet per resolved change request. Confirm that the change was applied, cite where it was made, and name the check that verified it. When the code already satisfied the request, say so and give the evidence.

## Answers

````markdown
### `src/report/parse.py:42-47`

```python
for index in range(1, len(rows)):
    row = rows[index]
    if len(row) != len(names):
        raise ValueError(f"row {index} has {len(row)} cells")
    values = [float(cell) for cell in row]
    records.append(dict(zip(names, values)))
```

**Question**

> Why does this loop start at index 1?

**Answer**

The highlighted loop starts at index 1 because row 0 is the header. `read_header` reads that row to get the column names (`src/report/parse.py:31`). Starting at index 0 would send those names through the loop’s numeric conversion (`src/report/parse.py:46`).
````

- Use the located selection’s `<file>:<start_line>-<end_line>` as the heading. Use `<file>:<line>` for a single line.
- Show the exact highlighted text in a fenced block tagged with the file’s language when known. Use `anchor.selected_lines` for linewise selections, `anchor.selected_text` for characterwise selections, and one line per `anchor.selected_block` entry for blockwise selections. Make the fence longer than any run of backticks in the selection.
- Quote the question verbatim, with every line prefixed by `> `.
- Give the direct answer in the context of the highlighted excerpt. Cite `file:line` for supporting claims about the code.

## Unresolved

```markdown
- Feedback item `2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824` remains open because the highlighted code matches two locations in `src/report/parse.py` and the surrounding lines do not identify which one the comment refers to.
```
