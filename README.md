# Quick Choice Home Loans — Landing + Survey

Static HTML site with multi-step home loan qualification survey and Telnyx SMS phone verification.

## Files

```
/
├── index.html              # Landing page
├── quiz.html               # 13-step survey with SMS verification
├── hero1.jpg               # Family hero image
├── *.png                   # 12 lender logos
├── vercel.json             # Vercel config
├── .env.example            # Env var template
└── api/
    ├── verify-send.js      # POST /api/verify-send — sends SMS code via Telnyx
    └── verify-check.js     # POST /api/verify-check — verifies submitted code
```

## Quick deploy

### 1. Set up Telnyx (5 minutes)

1. Sign up at https://portal.telnyx.com
2. **API Keys** → Create Key → copy the value (starts with `KEY_`)
3. **Verify** → Verify Profiles → New Profile:
   - Name: `Quick Choice`
   - Enable SMS channel
   - Message template (default is fine): `Your Quick Choice code is {{code}}`
   - Set code length: 6 digits
   - Set timeout: 10 minutes
4. Copy the **Profile ID** (UUID)
5. Buy/port at least one Australian phone number for sending. Telnyx Verify uses messaging pools so this is usually handled per profile.

### 2. Deploy to Vercel

```bash
# Push repo to GitHub, then:
# Import on vercel.com → Add these env vars in Settings → Environment Variables:
TELNYX_API_KEY=KEY_xxxxxxxxxxxxxxxxxxxxxxxx
TELNYX_VERIFY_PROFILE_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

That's it. Vercel auto-detects the `/api` folder as serverless functions.

### 3. Test it

1. Go to your deployed URL
2. Use the slider → click "See My Rate"
3. Complete the survey
4. On the contact step, enter your real Australian mobile (04xx xxx xxx)
5. Click "Send code" → SMS should arrive in ~5 seconds
6. Enter the 6-digit code → "Phone verified ✓"
7. Tick consent → submit

## Quiz flow

1. Location (state pills + suburb)
2. Buyer type (first home / upgrader / investor)
3. Employment (employed / self-employed / business owner / unemployed)
   - *Unemployed branch:* property → deposit → soft DQ if deposit < $80k
4. Has partner? → if yes, partner employment
5. Income — slider $30k–$300k+
6. Owns property? → if yes, property value slider $200k–$5M+
7. Deposit — slider $0–$1M+
8. Timeline
9. Credit self-rating
10. First name
11. Loading screen (~4s)
12. Contact + phone verification + email + consent
13. Submitted confirmation

## SMS verification flow

- User enters AU mobile → frontend validates format (04xx pattern)
- Clicks "Send code" → backend normalizes to E.164 (+614...) → Telnyx sends SMS
- User receives 6-digit code, enters into 6 separate input boxes (auto-advance, paste support)
- On 6th digit, frontend auto-checks → backend verifies with Telnyx
- Success → submit button enables
- Failure → inputs shake, status shows error, try again
- Resend button with 30s cooldown
- Changing the phone number resets verification

**Important:** Verification state is NOT persisted in localStorage — users must re-verify in a new session for security.

## Pre-launch checklist

- [ ] Wire submission in `quiz.html` (~line 1170) — currently logs to console, needs to POST to Formspree/GHL
- [ ] Replace Privacy Policy / Terms `#` links with real URLs
- [ ] Verify Meta Pixel `1977675273118337` is the right one
- [ ] Get compliance review on disclaimers + the "$8,496/yr saved" claim
- [ ] Update copyright year if launching past 2026

## Cost estimate

- Telnyx Verify: ~$0.06 USD per AU verification (varies). 1,000 submissions = ~$60.
- Vercel: free tier supports up to 100GB bandwidth + 100GB-hours of function execution. This site will fit comfortably.

## Local development

```bash
npm i -g vercel
vercel dev
# → opens at http://localhost:3000 with API routes working
```

You'll need a `.env.local` file (copy `.env.example`) with real Telnyx credentials for the SMS endpoints to work locally.
