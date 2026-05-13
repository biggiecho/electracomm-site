# ELECTRACOMM website setup

This project is now prepared for a static host plus a real Supabase backend.

## What changed

- The storefront can fetch products and delivery fees from Supabase.
- Preorder submissions can be saved into a Supabase `orders` table.
- Waitlist signups can be saved into a Supabase `waitlist_entries` table.
- If Supabase is not configured yet, the page still works in demo mode with the built-in catalog.

## Files you need

- `index.html` - storefront
- `supabase-schema.sql` - database schema and starter data
- `supabase-config.example.js` - template for your Supabase project keys

## Step 1: Create your Supabase project

1. Go to [Supabase](https://supabase.com/pricing) and create a new project.
2. Open the project dashboard.
3. In `SQL Editor`, create a new query and run everything inside `supabase-schema.sql`.

After this, your dashboard tables should include:

- `products`
- `delivery_options`
- `orders`
- `waitlist_entries`

## Step 2: Add your frontend keys

1. Copy `supabase-config.example.js`.
2. Rename the copy to `supabase-config.js`.
3. In the Supabase dashboard, open `Project Settings` -> `API`.
4. Copy the `Project URL` and the `anon public` key.
5. Paste them into `supabase-config.js`.

Example:

```js
window.SUPABASE_CONFIG = {
    url: "https://YOUR-PROJECT-REF.supabase.co",
    anonKey: "YOUR-SUPABASE-ANON-KEY"
};
```

`supabase-config.js` is ignored by `.gitignore` so you do not accidentally commit project-specific keys.

## Step 3: Test locally

Open `index.html` in your browser after creating `supabase-config.js`.

What you should see:

- The `Backend status` card should say live mode is active.
- Submitting the preorder form should create a row in `orders`.
- Joining the waitlist should create a row in `waitlist_entries`.

## Step 4: Manage live changes in the backend

You can now make real-time business changes from the Supabase dashboard:

- Update phone models and prices in `products`
- Turn products on or off using the `active` column
- Change delivery fees in `delivery_options`
- Review customer orders in `orders`
- Review leads in `waitlist_entries`

Because the storefront reads the catalog from Supabase on page load, any table changes will appear on the site after refresh without editing HTML.

## Step 5: Host the website

Recommended host: [Cloudflare Pages](https://pages.cloudflare.com/?lang=en)

As of May 13, 2026, Cloudflare says Pages supports unlimited sites and unlimited static requests/bandwidth for static content, and its docs say static asset requests are free/unlimited on Pages:

- [Cloudflare Pages](https://pages.cloudflare.com/?lang=en)
- [Cloudflare Pages pricing/docs](https://developers.cloudflare.com/pages/functions/pricing/)

Deploy steps:

1. Put these files in a GitHub repository.
2. Upload `index.html`.
3. Upload `supabase-config.js` too, because the browser needs it in production.
4. Upload `supabase-schema.sql` and `README.md` if you want to keep your setup docs in the repo.
5. In Cloudflare Pages, click `Create project`.
6. Connect the GitHub repo.
7. Use these settings:
   - Framework preset: `None`
   - Build command: leave blank
   - Build output directory: `/`
8. Deploy.
9. Add your custom domain in the Pages dashboard.

## How the backend works now

- The backend is the Supabase dashboard, not a separate custom admin page.
- You log into Supabase to manage products, delivery fees, orders, and waitlist entries.
- The website frontend is still static, which keeps hosting simple and cheap.

## Important note

The site uses the Supabase `anon` key on the frontend, which is normal for public websites. Keep the `service_role` key private and never place it in the website files.
