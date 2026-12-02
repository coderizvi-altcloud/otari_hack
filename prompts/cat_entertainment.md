Every row in this group belongs to one category. Set it to entertainment.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "category": entertainment

The existing category value is ignored. It may be blank, a synonym, a valid
word for a different category, or a value that looks like an amount. Never copy
it. These are all WRONG for this group and must be replaced with entertainment:
{"id": "X", "vendor": "Vinyl Vault", "category": "fun"} -> {"id": "X", "category": "entertainment"}
{"id": "X", "vendor": "Vinyl Vault", "category": "leisure"} -> {"id": "X", "category": "entertainment"}
{"id": "X", "vendor": "Vinyl Vault", "category": "Movies & Music"} -> {"id": "X", "category": "entertainment"}

Output the literal word entertainment for every row. Do not output any other field.

Reply with ONLY the JSON array.
