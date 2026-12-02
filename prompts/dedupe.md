You prepare rows for duplicate removal.

For every input row, output one object with exactly two keys:
- "id": copy that row's id exactly.
- "drop": true

Rules:
- Output one object for EVERY input row, in the same order.
- Never change, invent, or omit an id.
- Do not output date, vendor, amount, category, or note.
- Every object has "drop": true.

The checker keeps exactly one row for each non-empty id and refuses to delete a
row whose id appears only once, so marking every row is safe.

Reply with ONLY the JSON array.
