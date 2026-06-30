When the **Boolean operators** search option is checked, you can combine multiple search patterns in the **Search for** field using Boolean operators, evaluating them as a single operation.

Each search pattern is run independently. A sub-search evaluates to `true` if a match is found, or `false` if no match is found. The results of all sub-searches are then logically combined: the full set of matches is returned only when the overall expression evaluates to `true`.

If matches from two different sub-searches overlap, they are merged into a single match.

The Boolean expression is evaluated within the scope of one line of a text file, or across the whole file when the **Multiline** option is selected.

### Operators

dnGrep supports the following Boolean operators (case-insensitive), listed in order of precedence:

| Operator | Type | Description |
|----------|------|-------------|
| **NOT** | Unary | Inverts the value of the following expression. |
| **AND** | Binary | Returns `true` if both operands are `true`. |
| **NAND** | Binary | Equivalent to `not (A and B)`. |
| **XOR** | Binary | Returns `true` if exactly one operand is `true`. |
| **OR** | Binary | Returns `true` if either operand is `true`. |
| **NOR** | Binary | Equivalent to `not (A or B)`. |

Using precedence, compound expressions are evaluated as follows:

```
A or B and C         is   A or (B and C)
A and B or C and D   is   (A and B) or (C and D)
A and B and C or D   is   ((A and B) and C) or D
not A and B or C     is   ((not A) and B) or C
```

Parentheses can be used to change the order of evaluation:

```
A or B and C         is not equal to   (A or B) and C
A and B or C and D   is not equal to   A and (B or C) and D
```

Note that `not A` is a valid expression, but `A not B` is not a valid expression. A binary operator is required between terms:

`A and not B` or `A or not B`

### Quoting Search Patterns

To include Boolean operators, parentheses, or whitespace within a search pattern, enclose the pattern in back quotes or angle brackets. These delimiters were chosen to minimize interference with regular expression syntax.

```
`apples and oranges` or bananas
<apples and oranges> or bananas
`apple ` or ` orange`
<apple > and < orange>
`((\"".+?\"")|('.+?'))` and `\d+`
<((\"".+?\"")|('.+?'))> and \d+
```

### Early Exit

The Boolean expression is evaluated after each sub-search completes. If the remaining patterns cannot change the outcome — that is, the expression will evaluate to `false` regardless — the search stops and moves on to the next line or next file. Conversely, if the expression is already guaranteed to evaluate to `true`, the remaining sub-searches are still run to capture all remaining matches.

### Negative Expressions

With the **NOT**, **NAND**, and **NOR** operators, an expression can evaluate to `true` even when no matches are found. In that case, dnGrep marks the entire line (including empty lines) as a match, or the entire file when **Multiline** mode is active.

### Replace

If the search type is **Text**, the Replace function is also available with Boolean operators.

Replace is not available for **Regex** searches with Boolean operators. Regex replace involves many special cases that make it unsuitable for use with combined result sets.

&nbsp;

![](https://github.com/dnGrep/dnGrep/wiki/Images/boolean-operators.png)
