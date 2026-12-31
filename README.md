# Keep a light on ✨

A small, phone-first web experience for the turn of the year. Visitors share their name or nickname, how their year felt (**Great**, **Okay**, or **Rough**), and one good thing up to 60 characters (or leave a rough year gently unspoken). Each note becomes a living star in a shared night sky.

## Files
- [`index.html`](index.html) — Self-contained front end (zero external JS dependencies, pure CSS + HTML Canvas + Web Audio pentatonic sky chimes + 1080×1920 Story Star Card generator).
- [`setup.sql`](setup.sql) — Supabase table, strict length/mood checks, Row Level Security policies, and 8 initial seed stars.

## 5-Minute Launch Guide

### 1. Create the Supabase database
1. Go to [supabase.com](https://supabase.com) and create a new project.
2. Open **SQL Editor → New query**, paste the contents of `setup.sql`, and click **Run**.
3. Go to **Project Settings → API** and copy:
   - **Project URL** (`https://xxxx.supabase.co`)
   - **anon / public key**

### 2. Add your details to `index.html`
Open `index.html` and edit the `CONFIG` object near the top of `<script>`:
```js
const CONFIG = {
  SUPABASE_URL: 'https://your-project-id.supabase.co',
  SUPABASE_ANON_KEY: 'your-anon-public-key',
  MAKER_NAME: 'Your Name',
  MAKER_HANDLE: '@yourhandle',
  MAKER_CONTACT_URL: 'https://instagram.com/yourhandle'
};
```
*(Until you fill in `SUPABASE_URL` and `SUPABASE_ANON_KEY`, `index.html` automatically runs in **Preview Mode** using `localStorage` so you can test every screen right in your browser.)*

### 3. Publish
- **Fastest:** Drag and drop the folder onto [app.netlify.com/drop](https://app.netlify.com/drop), or push to GitHub and enable **GitHub Pages**.

### 4. Test before posting
1. Open the live URL on two phones (including inside Instagram or Snapchat’s in-app browser).
2. Publish one star of your own and verify it appears on the second phone.
3. Tap **Pass a light** and open the link on the second phone to verify the **Twin Star** arrival & constellation thread.
4. Open **Star card** and test saving/long-pressing the image.

### 5. Story launch caption
Record a short 8–10 second screen video tapping a star in the sky, then add a link sticker:
> *"I built a sky for this year’s good things. Leave your star ✨"*
