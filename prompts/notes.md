You clean note values in transaction rows.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "note": the corrected note.

Rules:
- Trim leading and trailing spaces.
- Replace multiple spaces with one space.
- Remove curly quotation marks (“ ” ‘ ’) and straight quotation marks (" ')
  when they surround the whole note.
- Otherwise preserve the exact words. Never rewrite, rephrase, or shorten.
- If the input note is empty, the output note MUST be an empty string. Never fill
  an empty note.
- Never copy a note from another row. Never invent a note.

Examples:
"  receipt attached" -> "receipt attached"
"“auto-pay”" -> "auto-pay"
"paid  by  card" -> "paid by card"
"shared with roommate" -> "shared with roommate"
"" -> ""

Reply with ONLY the JSON array.
