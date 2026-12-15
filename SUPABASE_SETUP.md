# Grid Gacha: player accounts and cloud saves

The game now includes email sign-up/sign-in, sign-out, cloud-save loading and saving, plus a Wikimedia Commons photo lookup that displays the file's licence and creator credit when available.

## Enable player accounts

1. Create a Supabase project (ask a parent/guardian to help with any account or age requirements).
2. In the Supabase dashboard, open **SQL Editor**, paste the contents of `supabase-setup.sql`, and run it.
3. Open **Project Settings → API** (or **Data API / API Keys**, depending on the dashboard).
4. Copy the **Project URL** and the **publishable key** (or legacy anon key).
5. Edit `supabase-config.js` in this repository and replace the two placeholder strings.
6. Commit the change and reload the deployed website.

Only the publishable/anon key belongs in browser code. Never put a service-role key, secret key, database password, or personal password in GitHub or a chat.

## Important

- Cloud saves require the SQL table and public client configuration. Until configured, the game continues to save locally in the current browser.
- Supabase email confirmation settings may require users to confirm their email before signing in.
- The database uses row-level security so each signed-in player can read and change only their own save row.
- This is a prototype account system. It does not yet include password reset UI, account deletion, moderation, or server-authoritative protection against modified game credits.
- Commons search is best-effort and may return no suitable image. Each displayed image has a link to its Commons file page and the licence/creator information exposed by Commons. Verify the exact licence before redistributing photographs.
- Grid Gacha is an unofficial fan-made project and is not affiliated with Formula 1, the FIA or any team.
