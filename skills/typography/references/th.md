# Thai

- By default, use `“…”` for outer quotations and `‘…’` for nested quotations.
- Sample number and percentage formats are `12,345.6` and `25%`.
- Spaces often separate phrases in Thai. Avoid inserting spaces between every pair of words or joining separate phrases. Preserve existing line break opportunities marked with U+200B.
- In dates, preserve the calendar, year, and numeral system. Do not convert a Buddhist Era year. If a number and an abbreviated unit are separated by a space, make that space nonbreaking.

| Before | After |
| --- | --- |
| `"ฤดูร้อน"` | `“ฤดูร้อน”` |
| `5 กม.` | `5⍽กม.` |
| `5 มีนาคม 2569` | `5 มีนาคม 2569` |
