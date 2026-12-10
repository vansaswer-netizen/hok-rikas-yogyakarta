# HOK RIKAS YOGYAKARTA Tournament Website

React + Vite + Supabase starter for the HOK RIKAS Yogyakarta Double Round Robin tournament.

## Features
- Public overview, standings, schedule, and completed results.
- Five teams and twenty seeded BO1 fixtures read from Supabase.
- Standings calculated from results: Win 3, Draw 2, Lose 1; tie-breakers total kills, then shortest accumulated match duration.
- Admin sign-in through Supabase Auth; admin role is checked against `public.admin_users`.
- Admin can rename teams and update match result, kills, and duration.
- No demo credentials or service-role key in the client.

## Configure
1. Copy `.env.example` to `.env`.
2. Set `VITE_SUPABASE_URL` to the Project URL.
3. Set `VITE_SUPABASE_PUBLISHABLE_KEY` to the Supabase Publishable key (`sb_publishable_...`).
4. Install and run: `npm install`, then `npm run dev`.

For Vercel, add the same two variables under Project Settings → Environment Variables, then redeploy.

## Security notes
- The browser publishable key is designed to be public. Keep Row Level Security enabled and retain the database policies.
- Never put a Supabase Secret key or service_role key in this project or any `VITE_` variable.
- Admin privileges are enforced by Supabase RLS policies and the `admin_users` mapping, not by hiding UI controls alone.

## Database assumptions
Uses the existing schema: `teams(id,name)`, `matches(id,matchday,team_a,team_b,result,kills_a,kills_b,duration_seconds)`, and `admin_users(user_id)`. Match `result` values are `A`, `B`, or `D`.
