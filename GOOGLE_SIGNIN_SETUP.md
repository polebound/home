# Google sign-in for Grid Gacha

Grid Gacha uses Supabase Auth for Google OAuth. The website code contains a **Continue with Google** button, but Google sign-in will not work until the owner configures a Supabase project and enables the Google provider.

## 1. Configure the Supabase database

1. Open your Supabase project.
2. Go to **SQL Editor**.
3. Run the SQL in `supabase-setup.sql` to create the private per-player cloud-save table.

## 2. Create Google OAuth credentials

A parent or guardian should help with account setup and any age or platform requirements.

1. In Google Cloud Console, create or select a project.
2. Configure the OAuth consent screen with the app name **Grid Gacha**.
3. Create an OAuth Client ID with application type **Web application**.
4. Add this as an **Authorized redirect URI** (replace the project reference):
   `https://YOUR_SUPABASE_PROJECT_REF.supabase.co/auth/v1/callback`
5. Copy the Google Client ID and Client Secret.

## 3. Enable Google in Supabase

1. In Supabase, open **Authentication → Providers → Google**.
2. Enable Google.
3. Paste the Google Client ID and Client Secret into the provider settings and save.

Keep the Google Client Secret inside Supabase only. Never add it to GitHub, website JavaScript, or a chat.

## 4. Set the website redirect URLs

In Supabase, open **Authentication → URL Configuration**.

- Set **Site URL** to: `https://gridgacha.github.io/grid-gacha/`
- Add this exact URL to **Redirect URLs**: `https://gridgacha.github.io/grid-gacha/`

If you use a different GitHub Pages address, use that address instead. The OAuth callback URL and the website redirect URL are different: the callback goes to Supabase; the final redirect goes back to GitHub Pages.

## 5. Connect the website to Supabase

Edit `supabase-config.js` in this repository:

- `url`: your Supabase **Project URL**
- `anonKey`: your Supabase **publishable key** (or legacy anon key)

These two values are intended for browser use. Never put a Supabase service-role key, secret key, database password, or Google Client Secret in this file.

Commit the change and wait for GitHub Pages to redeploy. Then open the site and choose **Continue with Google**.

## What is already in the code

- Google OAuth sign-in button using Supabase Auth.
- Session detection after the Google redirect.
- Per-player cloud save loading and syncing.
- Row-level security in `supabase-setup.sql`, so a player can access only their own save.

## Current limitations

This is a prototype cloud-save implementation. It does not yet include account deletion, password recovery, moderation, or server-authoritative protection against edited local game data. Google sign-in is not active until the configuration steps above are completed.
