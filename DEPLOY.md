# DEPLOY GUIDE — Read This First

You have 2 minutes of work to do AFTER pushing to Vercel.

## Step 1 — Push the repo to GitHub

Standard `git init && git push`. Or drag-and-drop on github.com → "Upload files".

## Step 2 — Connect to Vercel

1. Go to https://vercel.com → Add New → Project
2. Import the repo you just pushed
3. Click Deploy (it'll work, but the SMS won't function yet — that's the next step)

## Step 3 — Add your Telnyx env vars

This is the critical step. Without it, the "Send code" button will return errors.

1. In Vercel, open your project
2. Click **Settings** tab → **Environment Variables** (left sidebar)
3. Add the first variable:
   - **Key:** `TELNYX_API_KEY`
   - **Value:** Paste your Telnyx API key (starts with `KEY...`). Get it from https://portal.telnyx.com → API Keys.
   - **Environments:** tick all three (Production, Preview, Development)
   - Click Save
4. Add the second:
   - **Key:** `TELNYX_VERIFY_PROFILE_ID`
   - **Value:** Paste your Verify Profile ID (a UUID). Get it from https://portal.telnyx.com → Verify → Verify Profiles.
   - **Environments:** tick all three
   - Click Save

> Never put these values in any file you commit to git. Vercel env vars are the secure place — they only exist on the server, never in the repo, never in the browser. GitHub's push protection will block commits that contain a Telnyx API key.

## Step 4 — Redeploy

Env vars only apply to NEW builds, so you need to redeploy:

1. In Vercel → **Deployments** tab
2. Find the latest deployment, click the three-dot menu on the right
3. Click **Redeploy** → Redeploy (don't change anything)
4. Wait ~30 seconds for the build to finish

## Step 5 — Test

1. Open the deployed URL
2. Use the slider, click "See My Rate"
3. Run through the survey to the contact step
4. Enter YOUR REAL Australian mobile (04xx xxx xxx)
5. Click "Send code"
6. SMS should arrive in ~5 seconds with a 6-digit code
7. Type the code → "Phone verified"

## Security: rotate that key

You shared your Telnyx API key in chat earlier. Treat it as exposed and rotate it:

1. Go to https://portal.telnyx.com → API Keys
2. Revoke the old key
3. Create a new one
4. Update `TELNYX_API_KEY` in Vercel with the new value
5. Redeploy

5 minutes of work, prevents 5 figures of SMS fraud if the key was ever scraped.
