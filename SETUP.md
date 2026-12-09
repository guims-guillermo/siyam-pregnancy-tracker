# Siyam setup

## 1. Publish (GitHub Pages)
Settings > General > Change visibility > Public. Then Settings > Pages > Deploy from a branch > main / (root) > Save.
App URL: https://guims-guillermo.github.io/siyam-pregnancy-tracker/

## 2. Login (Supabase, free)
1. supabase.com > New project.
2. SQL Editor > paste `supabase.sql` > Run.
3. Authentication > URL Configuration: Site URL and Redirect URL = https://guims-guillermo.github.io/siyam-pregnancy-tracker/
4. Email login works right away (magic link).
5. Google login: Authentication > Sign In / Providers > Google > Enable, paste a Google OAuth Client ID and Secret
   (console.cloud.google.com > APIs & Services > Credentials > Create OAuth client ID > Web application,
   Authorized redirect URI = https://YOUR-PROJECT.supabase.co/auth/v1/callback).
6. Put the Project URL and anon key in `config.js`.

## Security
- Data is stored per user in `profiles` with Row Level Security: each user can only read and write their own row.
- The anon key is public by design; never put the service_role key in this app.
- Content-Security-Policy limits scripts to this site and the pinned Supabase library.
