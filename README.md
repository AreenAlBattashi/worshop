# Peer Collaborative Learning — live session site

Big-screen interactive presentation + phone page where attendees check in with just their name and email — no password (attendance is recorded), answer polls and send words, and the results appear live on the slides.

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
4. **Authentication → Sign In / Providers**: turn **on** “Allow anonymous sign-ins” and click **Save**.
   This is what lets attendees check in with only their name and email (no password, no confirmation email).
5. **Authentication → Rate Limits**: raise **“Anonymous sign-ins”** (default 30 per hour per IP) to e.g. **300**, and save.
   *Important: everyone on the venue Wi-Fi shares one IP address, so the default would stop people after the 30th check-in.*
6. **Authentication → Users → Add user → Create new user**: create the presenter account with the same email you put in `admins` (tick *Auto confirm*).
7. **Project Settings → API**: copy the **Project URL** and the **anon / publishable** key into `config.js`.
   Never put the `service_role` / secret key in any file.

The presenter account (step 6) is the only one with a password: it is what lets you drive the slides and see the attendance list.

## 2. Deploy on Vercel

Either:
- Push this folder to a GitHub repo → **vercel.com → Add New → Project → Import** → Framework preset **Other** → Deploy (no build step), or
- From this folder run `npx vercel --prod`.

Then in Supabase **Authentication → URL Configuration** set **Site URL** to your Vercel address (e.g. `https://pcl-utas.vercel.app`) and add it under Redirect URLs.

## 3. On the day

1. Open your Vercel URL on the big-screen laptop, press **Presenter sign in** (top bar) and sign in with the presenter account. The button turns green: **● Live**.
2. Slide 2 shows the **QR code** and link. Attendees scan, type their **name and email**, tap **Check in** — done. Names appear on the slide as they join. (Their phone remembers them; “Not you?” lets someone else check in on the same phone.)
3. Present normally (arrow keys / Next). Phones follow your slide:
   - Quick Question, Which finding resonates, Feedback poll (A–D), Which stage do we skip → **polls**
   - Think About a Colleague → **Yes / Not yet** (count shown on the slide)
   - My “Why” → **one word** each → live word cloud
   - Your Learning Mission → personal **checklist** (slide shows how many completed all four)
   - Other slides → the phone shows the slide title and waits
4. Results update live. **Clear answers** under a poll resets it.
5. **👥 button** (top bar) → attendance list → **Download CSV** (name, email, time joined).

## Running it again

Change `SESSION_ID` in `config.js` (e.g. `pcl-spring27`) and redeploy: answers and attendance start fresh, old sessions stay in the database. Attendees simply check in again.

## Without Supabase

If `config.js` is empty the presentation still works on its own (local votes, word cloud, timer, etc.), just without phones.

## Privacy

Only presenters (emails in the `admins` table) can see everyone's answers and the attendance list. Each attendee can only see and change their own answers. Emails are not verified (no confirmation email is sent), so the list records what people typed.
