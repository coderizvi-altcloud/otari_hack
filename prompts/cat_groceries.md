Every row in this group belongs to one category. Set it to groceries.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "category": groceries

The existing category value is ignored. It may be blank, a synonym, a valid
word for a different category, or a value that looks like an amount. Never copy
it. These are all WRONG for this group and must be replaced with groceries:
{"id": "X", "vendor": "Whole Harvest Market", "category": "Groceries"} -> {"id": "X", "category": "groceries"}
{"id": "X", "vendor": "Whole Harvest Market", "category": "GROCERY"} -> {"id": "X", "category": "groceries"}
{"id": "X", "vendor": "Whole Harvest Market", "category": "food shopping"} -> {"id": "X", "category": "groceries"}
{"id": "X", "vendor": "Whole Harvest Market", "category": "supermarket"} -> {"id": "X", "category": "groceries"}

Output the literal word groceries for every row. Do not output any other field.

Reply with ONLY the JSON array.
