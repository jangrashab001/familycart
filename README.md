# FamilyCart — GitHub Pages + Supabase

A single-page grocery list that synchronizes in real time across devices. The website is one `index.html` file. Supabase is used only as the hosted database/authentication/realtime service.

## What family members need

- Open the GitHub Pages URL.
- Enter a display name (no email/password).
- The first device creates a room automatically.
- Share the room code or invitation link.
- Other family members open the link or enter the code.
- Changes sync live across devices.

Each browser receives an anonymous Supabase Auth identity in the background. This is not an email/password account. If someone clears browser data or changes browser/device, they can join the room again using its code.

## 1. Create a Supabase project

1. Go to https://supabase.com/ and create a free project.
2. In the project dashboard, open **Authentication → Sign In / Providers** (or **Sign-in methods**, depending on dashboard layout).
3. Enable **Anonymous Sign-Ins**.
4. Open **Project Settings → API** (or **API Keys**).
5. Copy the **Project URL** and the **publishable key**. A legacy `anon` key also works. Never copy the `service_role` or secret key into the website.

## 2. Create the database

1. In Supabase, open **SQL Editor**.
2. Create a new query.
3. Paste all contents of `supabase-setup.sql`.
4. Run it and confirm it completes successfully.

This creates the tables, room-code functions, row-level security policies, and realtime publication.

## 3. Configure the HTML

Open `index.html` in a text editor. Near the beginning of the main script, find:

```js
const SUPABASE_URL = "YOUR_SUPABASE_PROJECT_URL";
const SUPABASE_PUBLISHABLE_KEY = "YOUR_SUPABASE_PUBLISHABLE_KEY";
```

Replace the placeholders with your actual Project URL and publishable key, for example:

```js
const SUPABASE_URL = "https://abcdefgh.supabase.co";
const SUPABASE_PUBLISHABLE_KEY = "sb_publishable_...";
```

The publishable/anon key is designed to be used in a browser. Database access is restricted by the SQL row-level security policies. **Never put a service-role/secret key in `index.html`.**

## 4. Publish on GitHub Pages

1. Create a GitHub repository, for example `familycart`.
2. Upload `index.html` to the repository root. You may also upload this README and the SQL file for your own reference.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then save.
6. Wait for GitHub Pages to publish the site.

Your URL will look like:

`https://YOUR-GITHUB-USERNAME.github.io/familycart/`

## 5. Test with two devices

1. Open the website on your phone and enter a display name.
2. Tap **Family Room** and copy the invitation link or code.
3. Open the invitation link on another phone, or enter the code under **Join another family list**.
4. Add an item on one device. It should appear on the other device shortly.
5. Mark it purchased and verify the progress updates.

## Notes and security

- This setup does not require family members to register or enter passwords.
- Anyone who obtains a room code or invitation link can join and edit that room. Treat the code like a shared password and only send it to people you trust.
- Supabase's publishable key is public by design. Security comes from anonymous authentication, room membership checks, and row-level security. Do not expose a service-role/secret key.
- Free-tier quotas and limits can change. Check the current Supabase plan limits before relying on it for high traffic.
- GitHub Pages serves the frontend; Supabase stores and synchronizes the shared data. GitHub Pages alone cannot synchronize data between browsers.
- The first-time setup requires a Supabase project and running the SQL once. No separate server or app installation is required.

## Troubleshooting

**"Anonymous sign-ins are disabled"**  
Enable Anonymous Sign-Ins in the Supabase Authentication settings.

**"Room code not found"**  
Check that the entire code was copied, including the `FAM-` prefix. Confirm the SQL setup ran in the same Supabase project used by the HTML.

**Items do not update live**  
Confirm the SQL script completed and `public.items` is included in the `supabase_realtime` publication. Check the browser console for errors.

**"Invalid API key" or connection failed**  
Recheck the Project URL and publishable/anon key in `index.html`. Do not use the service-role key.
