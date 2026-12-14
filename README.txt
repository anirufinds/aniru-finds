ANIRU FINDS — Admin-enabled website

FILES
- index.html: public storefront, loads products from Supabase
- admin.html: private admin sign-in and product manager
- supabase-setup.sql: database, access policies, and image bucket setup

IMPORTANT: This package is not connected until the SQL is run and the updated files are published to the existing GitHub Pages repository.

SETUP
1. In Supabase, open SQL Editor > New query. Open supabase-setup.sql, copy all its contents, paste into the query, and click Run.
2. In Supabase, open Authentication > URL Configuration. Set Site URL to https://anirufinds.github.io and add https://anirufinds.github.io/aniru-finds/admin.html to Redirect URLs.
3. In Authentication > Sign In / Providers, make sure Email is enabled. Leave email confirmation enabled.
4. In your GitHub repository anirufinds/aniru-finds, replace index.html with this package's index.html and upload admin.html. You may also upload this README and SQL for your records. Keep the repository root structure. Commit changes.
5. Visit https://anirufinds.github.io/aniru-finds/admin.html, send a sign-in link to aniru.closet@gmail.com, and open the email link.

SECURITY
- The publishable key is intended for browser use. Row Level Security policies restrict product changes and image uploads to the exact authorised email above.
- Never put a Supabase secret/service_role key or database password in website files or share them.
- Do not make this repository private if using GitHub Pages on a plan that requires a public repository.
