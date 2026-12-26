# 🎅 Family Secret Santa

Live at https://family-secret-santa.hollyforbesart.workers.dev

A simple Secret Santa site for the family. No accounts and no email verification: people tap the link, say yes, and pick a 4-number PIN.

## Organizer page

**Link:** https://family-secret-santa.hollyforbesart.workers.dev/#organizer

**Forgot the password?** Look it up or change it in Cloudflare. No code or deploy is needed.
1. Sign in at https://dash.cloudflare.com.
2. Go to **Workers & Pages** and open **family-secret-santa**.
3. Open **Settings**, then **Variables and Secrets**.
4. Find **ADMIN_PASSWORD**. Cloudflare hides a secret's value, so you can't read the old one. Press **Edit**, type a new password and **Deploy**.
5. Sign in at the organizer link with the new password. Family members aren't affected.

Tip: save the password in your phone's password manager or notes, under "Secret Santa organizer".

## What it does

- **One shareable link.** Anyone can RSVP yes or no and forward the link on WhatsApp.
- **Automatic draw** on the date you set (checked every 15 minutes, Trinidad time). You can also press "Draw names now".
- **Households**: people in the same household never draw each other. Preset families live in `src/worker.js` (`DEFAULT_SETTINGS.households`) and can be edited on the organizer page.
- **Spin the wheel**: each person spins and the wheel lands on the person they were drawn. The result is decided first, so the draw can never get stuck.
- **Wish lists** in plain words (no Amazon needed), plus sizes, favourite things and a "please no…" list.
- **Anonymous messages**: ask your person a question without them knowing it's you, and answer your own Secret Santa.
- **Family Chat** wall and organizer announcements.
- **Notifications**: push notifications (Android; iPhone after "Add to Home Screen") and optional email.
- **Organizer page** at `/#organizer`: dates, budget, households, who's in, who has spun, PIN resets, removing people, late joiners. **It never shows who drew whom for the current year** (past years appear under 📜 Past draws after each reset).
- **Fix-ups without peeking**: if someone leaves or joins after the draw, the loop is patched automatically, and only the affected person is told their match changed.
- **Sealed list** (`GET /api/ops/matches` with `Authorization: Bearer <OPS_KEY>`): for a trusted helper (e.g. a Claude session) to check the draw if something goes wrong. Each look is recorded in the organizer's activity log.

## Hosting (free): Cloudflare Workers + D1

1. Create a free Cloudflare account.
2. Deploy:
   ```bash
   npm install
   npx wrangler login
   npx wrangler deploy
   ```
   The D1 database is created on first deploy. If wrangler asks for a database id, run `npx wrangler d1 create secret-santa` and add the `database_id` it prints to `wrangler.jsonc`. Tables are created automatically on first visit.
3. Set the secrets:
   ```bash
   npx wrangler secret put ADMIN_PASSWORD   # organizer password (required)
   npx wrangler secret put OPS_KEY          # helper key for the sealed list (optional)
   ```
4. Optional email alerts (free Brevo account, sender email verified in Brevo):
   ```bash
   npx wrangler secret put BREVO_API_KEY
   npx wrangler secret put EMAIL_FROM
   ```

## Local development

```bash
printf 'ADMIN_PASSWORD=test\nOPS_KEY=test\n' > .dev.vars
npm run dev      # http://localhost:8787
npm test         # draw logic tests
```

## Practice run

Do a practice round with a few people, then on the organizer page press **Start a new exchange now** (in the "Next year's exchange" card). Note: this also saves the practice pairs as "don't repeat" pairs; press **Forget past pairs** afterwards if you don't want that. (The practice pairs will also show in Past draws.)

## Running it again next year

Everything is done from the organizer page: https://family-secret-santa.hollyforbesart.workers.dev/#organizer (password: see **Organizer page** above).

**1. The reset (already scheduled for 2026).** The site starts a new exchange automatically at **Dec 31, 2026, 11:59 PM Trinidad time**. You can change or clear that date in the **🔁 Next year's exchange** card, or press **Start a new exchange now** (type `RESET`) to do it right away.

A new exchange:
- **saves this year's pairs** (who gave to whom), so nobody draws the same person next year;
- **clears out** everyone, PINs, wish lists, photos, anonymous messages, the Family Chat, the lunch list and the draw;
- **keeps** the households, budget, organizer name and other settings;
- changes the title's year (e.g. "Family Secret Santa 2026" becomes "…2027");
- clears the RSVP and draw dates and hides the lunch page, so nothing happens until you set new dates.

**2. When you're ready to start next year's exchange:**
1. Sign in at `/#organizer`.
2. Check the **Households** box (one family per line) and the budget.
3. Set **RSVP by** and **Draw names on**, then save. Sign-ups open right away.
4. Share the usual link in WhatsApp (the organizer page has ready-made WhatsApp messages).
5. Everyone signs up again with a new PIN. Names are drawn on the date you set.

**How "don't repeat" works.** Last year's pairs are matched by name (full name, or first name when only one person has it). The draw avoids them along with the household rule. If both rules together make a fair draw impossible (rare, usually only in very small groups), the draw allows last year's pairs and notes it in the Activity log. Only the most recent year is used to avoid repeats. **Forget past pairs** turns that off (the pairs stay in the history).

**History.** Every year's pairs are kept on the organizer page under **📜 Past draws** (who gave to whom, by year). They appear there once that year's exchange is reset.

**For next Christmas** (optional): to schedule the following reset, put a date in "Start a new exchange automatically on" and press **Save reset date**.

**If something goes wrong:** the sealed list can be read with the `OPS_KEY` secret: `GET /api/ops/matches` with the header `Authorization: Bearer <OPS_KEY>`. Each look is noted in the Activity log.
