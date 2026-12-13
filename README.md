# Mathmitra setup
1. Supabase: new project → SQL editor → run `supabase/schema.sql`. Auth → Providers → Email → turn OFF "Confirm email" (so signup goes straight to payment).
2. Copy `.env.example` to `.env.local`, fill in Supabase + Razorpay keys (use test keys first). Set PRICE_INR.
3. `npm install && npm run dev`
4. Sign up, then in SQL editor: `update profiles set is_admin=true where email='you@example.com';` → visit /admin.
5. Add levels by inserting rows into `levels` (see seed format; `a` = index of correct option).
Deploy: push to Vercel and add the same env vars.
