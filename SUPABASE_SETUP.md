# Grid Gacha: Google sign-in and cloud saves

For Google sign-in, follow [GOOGLE_SIGNIN_SETUP.md](GOOGLE_SIGNIN_SETUP.md). The site includes a Google OAuth button, but it requires a Supabase project and Google OAuth credentials configured by the repository owner.

The database table and row-level security policy are in `supabase-setup.sql`.

Never place a Google Client Secret, Supabase service-role key, database password, or personal password in this repository or a chat. Only the Supabase Project URL and publishable/anon key belong in `supabase-config.js`.

This is a prototype account system. It does not yet include account deletion, password recovery, moderation, or server-authoritative protection against edited local game data.
