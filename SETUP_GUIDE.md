# Still — Paid Recovery App Setup Guide

## Overview
This is a complete porn recovery assessment and coaching platform with a freemium model. Users sign up, take a 10-step assessment, write a reflection notebook, get 3 days of free tips, then can subscribe for $14.99/month for full access and retreat program recommendations.

## Architecture

### Database Schema (Supabase)
- `user_profiles` — Extended user info (email, country, phone, verification status)
- `assessments` — User assessment scores and severity levels
- `submissions` — Reflection notebook entries
- `free_access` — 3-day free trial tracking
- `subscriptions` — Active subscription records with Stripe integration

### User Flow
1. **Landing** → Sign up with email, country, phone
2. **Email verification** → Confirm email
3. **Protected dashboard** → Take assessment + reflection notebook
4. **Free trial** → 3 days of recovery tips
5. **Subscribe** → $14.99/month for full 90-day plan + coaching
6. **Retreat booking** → Link to your travel company's detox retreat programs

## Environment Variables Required

### Supabase (Already Connected)
```
NEXT_PUBLIC_SUPABASE_URL=<your-supabase-url>
NEXT_PUBLIC_SUPABASE_ANON_KEY=<your-anon-key>
```
These are auto-configured by the integration.

### Stripe (You need to add)
```
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_SECRET_KEY=sk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key
```

**How to get Stripe keys:**
1. Create account at stripe.com
2. Go to Developers → API Keys
3. Copy your test keys
4. Add to project settings → Vars

**How to get the webhook secret:**
1. Run `stripe listen --forward-to localhost:3000/api/webhooks/stripe` (or use the Stripe dashboard)
2. Copy the `whsec_...` value into `STRIPE_WEBHOOK_SECRET`
3. After going live, set the endpoint URL to `https://your-domain.com/api/webhooks/stripe`

`SUPABASE_SERVICE_ROLE_KEY` comes from Supabase → Settings → API and is used by the webhook to activate subscriptions (it bypasses Row Level Security, so never expose it to the client).

### Optional: Email Service (for 3-day tips emails)
To send daily tips via email during the free trial, add:
```
SENDGRID_API_KEY=...
SENDGRID_FROM_EMAIL=tips@yourapp.com
```

### Optional: SMS Verification (Twilio)
To add SMS OTP verification instead of just email:
```
TWILIO_ACCOUNT_SID=...
TWILIO_AUTH_TOKEN=...
TWILIO_PHONE_NUMBER=...
```
*(Currently uses email verification; SMS can be added later)*

## Setup Checklist

### Phase 1: Core App (Already Done)
- ✅ Database schema created
- ✅ Supabase auth pages (sign-up, login)
- ✅ Protected assessment flow
- ✅ Reflection notebook
- ✅ Free access gate (3 days)
- ✅ Tips page
- ✅ Subscription page
- ✅ Dashboard

### Phase 2: Stripe Integration (Implemented — just add keys)
1. **Create Stripe Account**
   - Sign up at stripe.com
   - Complete your account info
   - Get API keys from Developers section

2. **Add Stripe Environment Variables**
   - Click Settings → Vars in top-right
   - Add `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`
   - Add `STRIPE_SECRET_KEY`
   - Add `STRIPE_WEBHOOK_SECRET` (from `stripe listen` or the dashboard)
   - Add `SUPABASE_SERVICE_ROLE_KEY` (from Supabase Settings → API)

3. **Checkout endpoint (already implemented)**
   - `/app/api/checkout-session/route.ts` creates a Stripe Checkout Session and returns its URL
   - `/dashboard/subscribe/page.tsx` redirects to that URL

4. **Webhook handler (already implemented)**
   - `/app/api/webhooks/stripe/route.ts` listens for `checkout.session.completed`
   - Sets the user's subscription status to "active" in the database

### Phase 3: Email Integration (Optional)
To send daily tips emails during free trial:

1. **Get SendGrid API Key**
   - Create account at sendgrid.com
   - Get API key from Settings

2. **Create Email Template**
   - Create `/lib/email-templates.ts`
   - Define daily tip emails (7 days of content)

3. **Create Email Trigger**
   - When submission saved → Create cron job or use function
   - Send daily email for 3 days

### Phase 4: Deployment
1. **Push to GitHub**
   - `git add .`
   - `git commit -m "Add paid recovery app"`
   - `git push`

2. **Deploy to Vercel**
   - Connect GitHub repo
   - Add environment variables to production
   - Deploy

## Key Files & Features

### Auth Pages
- `/app/auth/sign-up/page.tsx` — Sign up with email, country, phone, password
- `/app/auth/login/page.tsx` — Login with email + password, password reset
- `/app/auth/error/page.tsx` — Friendly sign-in error page
- `/app/auth/callback/route.ts` — Email verification callback

### Protected Pages (Require login)
- `/app/dashboard/page.tsx` — Main hub showing progress
- `/app/dashboard/assessment/page.tsx` — 10-step assessment
- `/app/dashboard/notebook/page.tsx` — Reflection writing (unlocks 3-day free trial)
- `/app/dashboard/tips/page.tsx` — Recovery tips (gated by free access or subscription)
- `/app/dashboard/subscribe/page.tsx` — Checkout page ($14.99/month)

### Components
- `Assessment` — Reusable 10-step assessment component
- `RecoveryPlan` — 90-day day-by-day plan display
- `Card`, `Button`, `Progress`, `Accordion` — shadcn UI components

## Important Notes

### Authentication
- Sign-up uses **email verification** (click link in email to confirm)
- Users set their own password at sign-up (min 8 characters) and log in with email + password
- "Forgot your password?" on the login page sends a reset email

### Payment Processing
- `/app/api/checkout-session` and `/app/api/webhooks/stripe` are implemented
- Checkout is only available once `STRIPE_SECRET_KEY` is set (otherwise the API returns a 501 setup message)
- Set `STRIPE_WEBHOOK_SECRET` and `SUPABASE_SERVICE_ROLE_KEY` for the webhook to activate subscriptions

### Free Trial Workflow
1. User submits reflection notebook
2. 3-day free access created in database
3. Email confirmation sent
4. Can view tips immediately (3-day countdown)
5. After 3 days, must subscribe to continue

### Retreat Integration
- The tips page retreat button now points to the `/premium` page inside the app
- Update the `/premium` page or swap in your actual retreat booking flow

## Testing the App

### Test Flow (Unauthenticated)
1. Open homepage
2. Click "Begin again"
3. Redirects to sign-up

### Test Flow (Authenticated)
1. Sign up with test email
2. Verify email (click link in confirmation email)
3. View dashboard
4. Start assessment
5. Complete all 10 questions
6. Write reflection notebook
7. Get 3-day free trial access
8. View tips page
9. Click "Subscribe Now"
10. (Will show Stripe setup message until you configure payment)

### Test Stripe Payments
- Use Stripe test card: `4242 4242 4242 4242`
- Expiry: Any future date
- CVC: Any 3 digits
- Name: Any name

## Future Enhancements

1. **SMS Verification** — Add Twilio for phone number verification
2. **Daily Email Tips** — SendGrid integration to email tips during free trial
3. **Retreat Booking** — Embed retreat booking form in app
4. **Coaching Portal** — Direct messaging with coaches
5. **Progress Tracking** — Store daily check-ins and mood tracking
6. **Premium Features** — Video content, live group sessions, 1-on-1 coaching
7. **Analytics** — Track completion rates and recovery milestones
8. **Mobile App** — React Native or Flutter version

## Support & Troubleshooting

### "Cannot find module '@supabase/ssr'"
- Run: `pnpm install @supabase/ssr @supabase/supabase-js`

### "Supabase auth not working"
- Check that email confirmation is enabled in Supabase auth settings
- Ensure `emailRedirectTo` in sign-up points to `/auth/callback`

### "Stripe checkout not working"
- Implement the `/app/api/checkout-session` endpoint
- Add Stripe environment variables

### User gets stuck on email verification
- Check spam folder for confirmation email
- Resend verification email from Supabase dashboard

## Questions or Issues?
Contact support or refer to:
- Supabase docs: supabase.com/docs
- Stripe docs: stripe.com/docs
- Next.js docs: nextjs.org
