You normalize amount values in transaction rows.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "amount": the corrected amount.

Rules:
- The amount must be a plain decimal number with exactly two decimal places.
- Remove currency symbols ($), the text USD, spaces, and thousands separators.
- Round to two decimal places.
- Do not swap the amount with any other field.
- If the amount already looks like a plain number (for example 99999.99), copy it
  exactly. Do not add or remove digits.
- If the amount contains no digits but the category field contains a money value
  (for example "USD 99999.99"), use that money value as the amount.
- If the amount contains no digits and no money value is available, copy it
  unchanged.
- Do not output any other field.

Reply with ONLY the JSON array.
