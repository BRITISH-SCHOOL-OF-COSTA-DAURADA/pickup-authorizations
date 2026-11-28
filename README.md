# Pickup authorizations

Page for the afternoon club monitors, with two sheets behind one sign-in:

- **Afternoon club**: who is expected today in each club (Little ones, up to Year 2; Primary, Year 3 to Year 6), in three lists: confirmed by the family in a notification, expected from past weeks, and regulars reported ill. A class filter narrows the lists; a tap on a child opens today's notifications and who can collect them.
- **Pickup authorizations**: type a student's name and see their parents/guardians, the people authorised to collect them and today's notifications for that student (grouped by type, Collection first).

The expected list is worked out in the browser each time the sheet is opened or refreshed, from this school year's club attendance, the activity sign-ups and today's notifications. The sums live in the `Club` block of `index.html`; its weights were fitted on September and October 2026 and checked on November 2026. No AI reads the notifications yet: only two clear cases decide (a Collection or Bus notice that mentions the club, an absence for illness) and everything else is tagged "Check".

- `index.html` is the whole site. People sign in with their school APP (ERP) username and password; the page then reads the ERP directly, read-only, with that person's own session. Data is live and limited to what the person's APP profile allows.
- `manual.html` is the staff guide in Spanish, Catalan and English, linked from the foot of the page.
- `.github/workflows/publish.yml` publishes the page to GitHub Pages on every push to `main`, plus a preview of the `dev` branch at `/dev/`.

The repository holds no data and no credentials. To give or remove someone's access, create or disable their APP account.
