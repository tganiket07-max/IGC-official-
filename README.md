# IGC Social — MVP

Repository: https://github.com/tganiket07-max/IGC-official-

## Current files
- `index.html` — social frontend with Supabase email/password sign-up/sign-in, cloud posts with captions and optional image uploads, and cloud likes.
- `admin.html` — separate admin-control page. The database checks admin status before showing controls.

## Supabase project
Project ref: `urlecracwuuwwlupsssa` (ap-south-1).

The frontend uses the Supabase **publishable** key. This key is intended for client use; access is controlled by Row Level Security (RLS). Never put a Supabase service-role/secret key or an AI provider secret in browser code.

## First admin setup
1. Create your own account from the IGC Social page and finish email verification if enabled.
2. Open Supabase Dashboard → SQL Editor for this project.
3. Replace `YOUR_ACCOUNT_EMAIL` with the email used for your own account, then run:

```sql
insert into public.admins (user_id)
select id from auth.users
where lower(email) = lower('YOUR_ACCOUNT_EMAIL')
on conflict (user_id) do nothing;
```

4. Open `admin.html` and sign in with that account. The app checks `public.is_admin()` in the database. Do not make the admins table publicly writable.

## Backend tables
Profiles, posts, likes, friendships, follows, comments, social groups, group members, messages and admins are in the Supabase database with RLS enabled. A database trigger creates a profile on signup. The public `post-images` Storage bucket serves post images (JPG, PNG, WEBP, GIF; max 5 MB); authenticated users can upload only into their own user-ID folder.

## Honest MVP status
- Implemented in code: account signup/sign-in UI, cloud post creation/feed with optional image upload and preview, cloud like/unlike, separate admin UI for verification and post removal.
- Database foundation: follows, comments, groups/members and direct/group messages with RLS policies.
- Not yet implemented in the frontend: live chat UI, group chat UI, follow/comment UI, full private-account workflow, user blocking/suspension, reporting/appeals, notifications, and Zenvix AI server integration.
- The current app is a web frontend. It is **not yet deployed** and is not an Android APK.
- Signup may require email verification depending on the Supabase Auth settings.
- Admin dashboard and account flows must be tested with real test accounts before inviting users.

## Deploy later
This repository can be deployed as a static site with GitHub Pages or Netlify. Configure the deployment and Supabase Auth redirect URLs before treating it as live. `admin.html` should be treated as an admin tool, but its security relies on database authorization, not a hidden URL.
