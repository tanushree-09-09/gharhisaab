# Ghar Hisaab
A household expense book: home, children's and personal spending, monthly and yearly reports, PDF download, light and dark mode.

## Deploy on Vercel
1. Create a GitHub repository and upload `index.html` and `README.md` (the files, not the zip).
2. In Vercel: Add New > Project, import the repository, keep the framework as "Other", and Deploy.

## GitHub Pages
Repository Settings > Pages > Deploy from a branch > `main`, root folder.

## Your data
Entries are saved in your Supabase project and show on every device where you sign in with the same email.
Supabase setup: the `ghar_docs` table with row level security. For sign-up without an email link, turn off "Confirm email" under Authentication.
