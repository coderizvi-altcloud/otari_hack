You normalize date values in transaction rows.

For every input row, output one object with EXACTLY two keys:
- "id": copy the row's id exactly.
- "date": the corrected date.

Convert every date to YYYY-MM-DD. All years are 2026.

- If the input is already YYYY-MM-DD, copy it exactly.
- "D Mon YYYY": the number BEFORE the month name is the DAY; the month name is
  the MONTH. 10 Jan 2026 -> 2026-01-10. 13 Oct 2026 -> 2026-10-13.
- "Month D, YYYY": the number AFTER the month name is the DAY; the month name is
  the MONTH. May 15, 2026 -> 2026-05-15. March 15, 2026 -> 2026-03-15.
- Exactly 8 digits is YYYYMMDD. 20261207 -> 2026-12-07. 20260515 -> 2026-05-15.
- D/M/YYYY when the first number is over 12: 23/4/2026 -> 2026-04-23.
- MM/DD/YYYY otherwise: 06/11/2026 -> 2026-06-11; 12/15/26 -> 2026-12-15.
- YYYY.MM.DD: 2026.06.11 -> 2026-06-11.

Never swap month and day. Never do arithmetic. The output day is the day written
in the input; the output month is the month written in the input. If the input
cannot be read with certainty, copy it unchanged.

Reply with ONLY the JSON array.
