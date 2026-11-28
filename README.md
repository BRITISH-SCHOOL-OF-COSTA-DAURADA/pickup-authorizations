# Pickup authorizations

Page for the afternoon club monitors, with two sheets behind one sign-in:

- **Afternoon club**: who is expected today in each club (Little ones, up to Year 2; Primary, Year 3 to Year 6), in three lists: confirmed by the family in a notification, expected from past weeks, and regulars reported ill. A class filter narrows the lists; a tap on a child opens today's notifications and who can collect them.
- **Pickup authorizations**: type a student's name and see their parents/guardians, the people authorised to collect them and today's notifications for that student (grouped by type, Collection first).

The expected list is worked out in the browser each time the sheet is opened or refreshed, from this school year's club attendance, the activity sign-ups and today's notifications. The sums live in the `Club` block of `index.html`; its weights were fitted on September and October 2026 and checked on November 2026. The notifications are read by Jev, a decision model, through an n8n flow (`n8n/afterclub-etiquetar.json`, built by `n8n/build_afterclub.py`): the page sends the type and text of today's notifications, the flow answers with a label (`stays`, `not_coming`, `change`, `unrelated`) and its probabilities, and a label decides only when it is sure enough. If the flow does not answer, the page falls back to two cautious rules (a Collection or Bus notice that mentions the club, an absence for illness) and tags everything else "Check".

To install the flow: import the JSON in n8n, check that the Jev node uses the OpenRouter credential, and activate it. The flow keeps no executions and remembers only labels by notification number.

- `index.html` is the whole site. People sign in with their school APP (ERP) username and password; the page then reads the ERP directly, read-only, with that person's own session. Data is live and limited to what the person's APP profile allows.
- `manual.html` is the staff guide in Spanish, Catalan and English, linked from the foot of the page.
- `.github/workflows/publish.yml` publishes the page to GitHub Pages on every push to `main`, plus a preview of the `dev` branch at `/dev/`.

The repository holds no data and no credentials. To give or remove someone's access, create or disable their APP account.
