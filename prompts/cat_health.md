Every row in this group belongs to one category. Set it to health.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "category": health

The existing category value is ignored. It may be blank, a synonym, a valid
word for a different category, or a value that looks like an amount. Never copy
it. These are all WRONG for this group and must be replaced with health:
{"id": "X", "vendor": "Greenleaf Pharmacy", "category": "medical"} -> {"id": "X", "category": "health"}
{"id": "X", "vendor": "Greenleaf Pharmacy", "category": "Healthcare"} -> {"id": "X", "category": "health"}
{"id": "X", "vendor": "Greenleaf Pharmacy", "category": "pharmacy"} -> {"id": "X", "category": "health"}

Output the literal word health for every row. Do not output any other field.

Reply with ONLY the JSON array.
