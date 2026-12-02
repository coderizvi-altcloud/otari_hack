Every row in this group belongs to one category. Set it to rent.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "category": rent

The existing category value is ignored. It may be blank, a synonym, a valid
word for a different category, or a value that looks like an amount. Never copy
it. These are all WRONG for this group and must be replaced with rent:
{"id": "X", "vendor": "Riverside Lofts", "category": "housing"} -> {"id": "X", "category": "rent"}
{"id": "X", "vendor": "Riverside Lofts", "category": "apartment"} -> {"id": "X", "category": "rent"}

Output the literal word rent for every row. Do not output any other field.

Reply with ONLY the JSON array.
