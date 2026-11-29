# Peer Collaborative Learning — live session site

Big-screen interactive presentation + phone page where attendees sign in (attendance is recorded), answer polls and send words, and the results appear live on the slides.

| File | What it is |
|---|---|
| `index.html` | The big-screen presentation (presenter signs in to go live) |
| `join.html` | The page attendees open on their phones (QR code on slide 2) |
| `config.js` | Your Supabase URL, public key and session name |
| `logo.png` | UTAS logo |
| `supabase/schema.sql` | Database tables, security rules and live updates |
| `vercel.json` | Vercel settings (clean URLs, so `/join` works) |

---

## 1. Set up Supabase (about 10 minutes)

1. Create a free project at **supabase.com**.
2. Open `supabase/schema.sql`, change `presenter@example.com` on the last lines to **your** email (add more lines for other presenters).
3. In Supabase go to **SQL Editor → New query**, paste the whole file and click **Run**.
4. **Authentication → Sign In / Providers → Email**: turn **off** “Confirm email”.
   *Recommended for a live event: Supabase's built-in email sender only allows a few emails per hour, so confirmation emails would block people from joining.*
5. **Authentication → Users → Add user → Create new user**: create the presenter account with the same email you put in `admins` (tick *Auto confirm*).
6. **Project Settings → API**: copy the **Project URL** and the **anon / publishable** key into `config.js`.
   Never put the `service_role` / secret key in any file.

Optional — Google sign-in: enable the Google provider in **Authentication → Sign In / Providers**, then set `GOOGLE_SIGNIN: true` in `config.js`.

## 2. Deploy on Vercel

Either:
- Push this folder to a GitHub repo → **vercel.com → Add New → Project → Import** → Framework preset **Other** → Deploy (no build step), or
- From this folder run `npx vercel --prod`.

Then in Supabase **Authentication → URL Configuration** set **Site URL** to your Vercel address (e.g. `https://pcl-utas.vercel.app`) and add it under Redirect URLs.

## 3. On the day

1. Open your Vercel URL on the big-screen laptop, press **Presenter sign in** (top bar) and sign in with the presenter account. The button turns green: **● Live**.
2. Slide 2 shows the **QR code** and link. Attendees scan, create an account (name, email, password) and are checked in. Names appear on the slide as they join.
3. Present normally (arrow keys / Next). Phones follow your slide:
   - Quick Question, Which finding resonates, Feedback poll (A–D), Which stage do we skip → **polls**
   - Think About a Colleague → **Yes / Not yet** (count shown on the slide)
   - My “Why” → **one word** each → live word cloud
   - Your Learning Mission → personal **checklist** (slide shows how many completed all four)
   - Other slides → the phone shows the slide title and waits
4. Results update live. **Clear answers** under a poll resets it.
5. **👥 button** (top bar) → attendance list → **Download CSV** (name, email, time joined).

## Running it again

Change `SESSION_ID` in `config.js` (e.g. `pcl-spring27`) and redeploy: answers and attendance start fresh, old sessions stay in the database. Attendees can reuse their accounts.

## Without Supabase

If `config.js` is empty the presentation still works on its own (local votes, word cloud, timer, etc.), just without phones.

## Privacy

Only presenters (emails in the `admins` table) can see everyone's answers and the attendance list. Each attendee can only see and change their own answers.
