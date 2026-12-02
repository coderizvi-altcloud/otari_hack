Every row in this group belongs to one category. Set it to utilities.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "category": utilities

The existing category value is ignored. It may be blank, a synonym, a valid
word for a different category, or a value that looks like an amount. Never copy
it. These are all WRONG for this group and must be replaced with utilities:
{"id": "X", "vendor": "Fiber Net", "category": "bills"} -> {"id": "X", "category": "utilities"}
{"id": "X", "vendor": "Fiber Net", "category": "UTILITY"} -> {"id": "X", "category": "utilities"}
{"id": "X", "vendor": "Fiber Net", "category": "power/water"} -> {"id": "X", "category": "utilities"}

Output the literal word utilities for every row. Do not output any other field.

Reply with ONLY the JSON array.
