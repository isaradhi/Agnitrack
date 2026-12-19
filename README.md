# AgniTrack

Fire extinguisher audit and management pilot. A static web app (one `index.html`) with an optional Supabase backend for team login and shared data. No build step.

## Run it locally (no setup)

Open `index.html` through any static server, for example `npx serve .`. With `config.js` left empty the app runs in local mode: no login, data stays in your browser.

## Set up the shared team version

1. **Create a Supabase project** at supabase.com (free tier is enough).
2. **Run the schema.** SQL Editor, New query, paste `supabase/schema.sql`, Run.
3. **Create your team's logins.** Authentication, Users, Add user. Tick "Auto Confirm User".
   The first user you create becomes `admin`. Everyone after is `inspector`.
   Then Authentication, Sign In / Providers, turn off "Allow new users to sign up" so only people you add can log in.
4. **Add the keys.** Project Settings, API. Copy the Project URL and the `anon` public key into `config.js`.
   Do not use the `service_role` key anywhere in this repo.
5. **Push to GitHub, then deploy on Vercel.** Import the repo, Framework Preset "Other", leave build command and output directory empty, Deploy.
6. Open the Vercel URL and sign in.

Change a role later in the SQL Editor:

```sql
update public.profiles set role = 'admin' where email = 'name@company.com';
```

## Roles

| | Admin | Inspector |
|---|---|---|
| View everything | yes | yes |
| Add or edit clients, sites, AMC, extinguishers, import CSV | yes | no |
| Run inspections, change a unit's status, place map pins | yes | yes |
| Settings, audit snapshots, restore or erase data | yes | no (own name only) |

The database enforces this with row level security, not just the screens.

## Test scenarios

1. Admin signs in, loads sample data (or imports a CSV), and sees it on the dashboard.
2. Inspector signs in on a phone, searches a tag, runs an inspection with one failed critical check. The unit turns faulty.
3. Admin refreshes: the new inspection and the faulty status are there (the app also refreshes every 45 seconds).
4. Inspector tries to add a client: the button is hidden, and the database would refuse it.
5. Admin uploads a floor plan and places pins. Open the map on another device.
6. Admin opens Reports, saves an audit snapshot, and uses Print or save as PDF.
7. Print the QR labels, scan one from a photo, and open its inspection.
8. Go offline: the header shows "Not saved, retrying". Reconnect and it clears.

## What this pilot does not do yet

- Offline patrols. The app needs a connection to save.
- Live camera QR scanning. It reads a QR from a photo for now.
- Client logins, audit trail, Hindi reports.
- Photos and floor plans are stored inside database rows, which is fine for a pilot. Move them to Supabase Storage before heavy use.
- Two people editing the same record at once: the last save wins.
- Compliance intervals are configurable defaults. Check them against the IS 2190 edition and state rules that apply to each client.

## Files

- `index.html` the whole app
- `config.js` your Supabase URL and anon key
- `supabase/schema.sql` tables, roles and access rules
- `vercel.json` headers for Vercel
