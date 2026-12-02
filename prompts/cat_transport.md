Every row in this group belongs to one category. Set it to transport.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "category": transport

The existing category value is ignored. It may be blank, a synonym, a valid
word for a different category, or a value that looks like an amount. Never copy
it. These are all WRONG for this group and must be replaced with transport:
{"id": "X", "vendor": "Metro Transit", "category": "transportation"} -> {"id": "X", "category": "transport"}
{"id": "X", "vendor": "Metro Transit", "category": "Travel"} -> {"id": "X", "category": "transport"}
{"id": "X", "vendor": "Metro Transit", "category": "commute"} -> {"id": "X", "category": "transport"}

Output the literal word transport for every row. Do not output any other field.

Reply with ONLY the JSON array.
