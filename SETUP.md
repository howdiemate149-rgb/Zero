# Zero App Setup Guide

Your Clerk + Supabase integration is complete! Follow these steps to finish configuration:

## Step 1: Configure Clerk

1. Go to [Clerk Dashboard](https://dashboard.clerk.com)
2. Navigate to **API Keys** page
3. Copy your **Publishable Key** and **Secret Key**
4. Add them to your `.env` file:
   ```bash
   NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_...
   CLERK_SECRET_KEY=sk_test_...
   ```

## Step 2: Create Clerk JWT Template for Supabase

This is **CRITICAL** for RLS to work properly.

1. In your Clerk Dashboard, go to **JWT Templates**
2. Click **New Template** → Choose **Supabase**
3. Name it: `supabase` (must be exactly this name)
4. The template should include these claims:
   - `sub` - User ID (should be included by default)
   - `iss` - Issuer (should be included by default)
   - `role` - Set to `authenticated`
5. Save the template

**Why this matters:** Your Supabase RLS policies use `auth.uid()` which comes from the JWT token. Without this template, authentication will fail.

## Step 3: Configure Groq API

1. Go to [Groq Console](https://console.groq.com/keys)
2. Create a new API key
3. Add it to your `.env` file:
   ```bash
   GROQ_API_KEY=gsk_...
   ```

**What Groq does:** Powers the AI-driven "Mike" character (the warden) and the business idea judge.

## Step 4: Verify Supabase Connection

Your Supabase is already configured with:
- Users table with proper schema
- Row Level Security (RLS) enabled
- Policies for SELECT, INSERT, UPDATE based on Clerk user ID

No additional Supabase setup needed!

## Step 5: Test the Integration

1. Start the development server (if not already running)
2. Sign up with a new account
3. Complete the onboarding questionnaire
4. Your profile should be saved to Supabase automatically
5. Try the "Talk to Warden" feature to test Groq integration

## Architecture Overview

```
┌─────────────┐
│   Frontend  │
│  (Next.js)  │
└──────┬──────┘
       │
       ├─────────► Clerk (Authentication)
       │           └─ Issues JWT with user ID
       │
       └─────────► Supabase (Database)
                   └─ Verifies JWT and applies RLS

```

## Current File Structure

- `src/middleware.ts` - Clerk middleware for authentication
- `src/app/layout.tsx` - ClerkProvider wrapper
- `src/lib/supabaseClient.ts` - Supabase client with JWT auth
- `src/lib/store.ts` - Custom hook that syncs state with Supabase
- `supabase/migrations/` - Database schema migrations

## Environment Variables Checklist

- [x] `NEXT_PUBLIC_SUPABASE_URL` - Already configured
- [x] `NEXT_PUBLIC_SUPABASE_ANON_KEY` - Already configured
- [ ] `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` - You need to add this
- [ ] `CLERK_SECRET_KEY` - You need to add this
- [ ] `GROQ_API_KEY` - You need to add this

## Troubleshooting

### "User not found" or authentication errors
- Make sure you created the Clerk JWT template named `supabase`
- Verify the template includes the `sub` claim
- Check that your Clerk keys are correct in `.env`

### Database errors
- Check that the Supabase migrations ran successfully
- Verify RLS is enabled on the `users` table
- Ensure the JWT template is configured correctly

### Groq/AI errors
- Verify your GROQ_API_KEY is valid
- Check the Groq console for API usage limits
- The app will still work without Groq (it just won't have AI responses)

## Next Steps

Once everything is configured:
1. Test user registration and onboarding
2. Verify data is saved to Supabase
3. Test the "Talk to Warden" feature
4. Monitor the console for any errors

That's it! Your integration is complete.
