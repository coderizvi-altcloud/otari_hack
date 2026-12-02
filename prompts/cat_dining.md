Every row in this group belongs to one category. Set it to dining.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "category": dining

The existing category value is ignored. It may be blank, a synonym, a valid
word for a different category, or a value that looks like an amount. Never copy
it. These are all WRONG for this group and must be replaced with dining:
{"id": "X", "vendor": "Taco Lane", "category": "restaurants"} -> {"id": "X", "category": "dining"}
{"id": "X", "vendor": "Taco Lane", "category": "Food & Dining"} -> {"id": "X", "category": "dining"}
{"id": "X", "vendor": "Taco Lane", "category": "eating out"} -> {"id": "X", "category": "dining"}

Output the literal word dining for every row. Do not output any other field.

Reply with ONLY the JSON array.
