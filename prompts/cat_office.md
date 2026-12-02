Every row in this group belongs to one category. Set it to office.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "category": office

The existing category value is ignored. It may be blank, a synonym, a valid
word for a different category, or a value that looks like an amount. Never copy
it. These are all WRONG for this group and must be replaced with office:
{"id": "X", "vendor": "Cable Depot", "category": "office supplies"} -> {"id": "X", "category": "office"}
{"id": "X", "vendor": "Cable Depot", "category": "Supplies"} -> {"id": "X", "category": "office"}
{"id": "X", "vendor": "Cable Depot", "category": "work"} -> {"id": "X", "category": "office"}
{"id": "X", "vendor": "Cable Depot", "category": "Office"} -> {"id": "X", "category": "office"}
{"id": "X", "vendor": "Cable Depot", "category": "USD 99999.99"} -> {"id": "X", "category": "office"}

Output the literal word office for every row. Do not output any other field.

Reply with ONLY the JSON array.
