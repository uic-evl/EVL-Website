# people.csv: status and alumni

Two columns decide where a person appears on the People page (`_layouts/profiles.liquid`).

- **status** is the person's current role at EVL: `faculty`, `staff`, `affiliate`, `student`, `visiting`, `emeritus`, `friend` or `alumni`. It picks the section they are listed in. Set it to `alumni` only when the person leaves EVL.
- **alumni** holds the EVL degrees the person earned, for example `PhD 14` or `BS 23, MS 24`. Adding a degree never changes `status`.

Rules:

- A current faculty member, staff member, affiliate, visiting researcher, emeritus or friend who holds an EVL degree is listed in their own section and also in the alumni list, with a link back to that section. Example: a faculty member with `PhD 14` in the alumni column.
- A current student is not listed under alumni, even with an earlier EVL degree (an MS graduate now in the PhD program stays a `student`). They join the alumni list when they leave.
- Someone who leaves without an EVL degree (a postdoc, say) gets `status` `alumni` and an empty alumni column.
- The alumni count on the history page (`_includes/history/metrics.liquid`) follows the same rule.
