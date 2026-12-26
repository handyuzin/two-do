# Two do

Two do is a shared calendar and post-it memo app. The page is static; Supabase provides authentication and storage.

## Connect a new Supabase project

1. Create a Supabase project.
2. In **Project Settings → API**, copy the **Project URL** and **publishable key** into `config.js`.
3. In the Supabase SQL Editor, run `supabase/schema.sql` once, then run `supabase/migrations/20261226_add_notes.sql` to add the post-it memo table. If the initial schema is already installed, run only the migration.
4. Open `index.html` from an HTTPS host (or a local HTTP server). The browser's `file://` URL can prevent module and API requests from working.
5. Choose **새 계정 만들기** and create one shared ID and password. Use the same pair on both devices. In Supabase **Authentication → Sign In / Providers → Email**, turn off **Confirm email** so this ID based account can sign in without an email inbox.

The shared ID is converted in the browser to an internal Supabase email identifier; no email address is needed from the users. The home screen shows the day count from 2017-06-02, the monthly calendar, and shared memos. The font selector is available in the app header. Row level security restricts each table to the authenticated account. Never place a Supabase `service_role` or secret key in `config.js`.
