# Desk Journal (no database version)

One file: `index.html`. No Supabase, no accounts, no server.

## Deploy
1. Go to vercel.com/drop and sign in.
2. Drop `index.html`, pick a project name, click Deploy.
3. Open the live URL. That's it.

## How your data is stored
- Everything (trades, notes, screenshots, capital, rules) is saved inside the browser you use, on that device only.
- Each visitor gets their own private journal in their own browser. You never see or store anyone's data.
- Clearing browser data, using private/incognito mode, or switching browsers or devices means the journal won't be there.
- Use **Export backup** on the home screen regularly. **Import backup** restores it, including on a new device.

## Updating the site
Drop the new `index.html` on Vercel again. Saved journals are tied to the site address, so keep the same URL.
