# HoCo Sports Almanac Netlify and Stripe Setup

## 1. Push Code to GitHub

This repo is intended to deploy as a static site with Netlify Functions.

## 2. Create the Netlify Site

1. Go to Netlify.
2. Choose **Add new site**.
3. Choose **Import an existing project**.
4. Pick `achakr20550927/HC-Almanac`.
5. Build command: leave blank.
6. Publish directory: `.`.
7. Functions directory is already configured in `netlify.toml` as `netlify/functions`.

## 3. Set Netlify Environment Variables

In Netlify, go to **Site configuration -> Environment variables** and add:

```text
ADMIN_EMAILS=admin@hocosportsalmanac.com,you@example.com
STRIPE_SECRET_KEY=sk_live_or_test_key
STRIPE_MONTHLY_PRICE_ID=price_monthly_id
STRIPE_ANNUAL_PRICE_ID=price_annual_id
STRIPE_WEBHOOK_SECRET=whsec_webhook_secret
```

Use comma-separated emails for multiple admins.

## 4. Create Stripe Products

1. In Stripe Dashboard, create a product named `HoCo Sports Almanac`.
2. Add a recurring monthly price, for example `$6.99/month`.
3. Add a recurring annual price, for example `$69/year`.
4. Copy each `price_...` ID into Netlify.

## 5. Configure Stripe Webhook

1. In Stripe Dashboard, go to **Developers -> Webhooks**.
2. Add endpoint:

```text
https://YOUR-NETLIFY-SITE.netlify.app/.netlify/functions/stripe-webhook
```

3. Subscribe to these events:

```text
checkout.session.completed
customer.subscription.deleted
```

4. Copy the webhook signing secret into `STRIPE_WEBHOOK_SECRET`.

## 6. Admin Access

The frontend hides Admin unless the logged-in email is in the admin list.

For production security, every write function also needs server-side admin enforcement. The included `netlify/functions/_admin.js` reads `ADMIN_EMAILS` and rejects non-admin write requests. When you add real authentication, pass the authenticated Netlify Identity user through `context.clientContext.user`, not a client-trustable email field.

## 7. Current Storage

The included Netlify article function uses Netlify Blobs:

```text
netlify/functions/articles.js
```

The current frontend still falls back to browser `localStorage` for local editing. Replace the local publish/edit/delete calls with requests to `/.netlify/functions/articles` when you are ready to make production publishing persistent across devices.
