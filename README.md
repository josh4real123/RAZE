# RAZE — website version

This folder is the whole game as a normal website. It doesn't need Claude, so anyone with the link can play.
Online 1v1, Duo Climb, the leaderboards and your owner knife vault all run through `server.js`.
It is a small Node program with no packages to install.

```
server.js        the game server (web page + online rooms + leaderboards)
index.html       the game
package.json     tells hosts how to start it
render.yaml      one-click setup for Render (free hosting)
```

---

## Put it online for free (about 15 minutes)

You need three free accounts: **GitHub** (stores the files), **Upstash** (keeps the leaderboards safe) and **Render** (runs the server).

### 1. Put the files on GitHub
1. Sign up at github.com, then click **+ → New repository**. Name it `raze`, and choose Public or Private. Then click **Create repository**.
2. On the new repo page click **uploading an existing file**.
3. Drag in everything from this folder: `index.html`, `server.js`, `package.json`, `render.yaml` and `README.md`.
4. Click **Commit changes**.

### 2. Make a free leaderboard database (Upstash)
Render's free servers lose their files whenever they go to sleep. So the leaderboards are kept in a free Upstash database instead.
1. Sign up at upstash.com and open the console. Create a **Redis** database on the free plan, choosing a region in Europe.
2. Open the database. In its details, find the **REST** section and copy the two values:
   `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN`.

### 3. Start the server (Render)
1. Sign up at render.com with your GitHub account.
2. Click **New → Blueprint**, then pick your `raze` repo. Render reads `render.yaml` and asks for three values:
   - `OWNER_KEY` — make up a long password, like `raze-owner-7f3k2p9q`. **Anyone who has this gets owner powers, so keep it secret.**
   - `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` — paste the two values from Upstash.
3. Click **Apply**. After a minute or two you get a link like `https://raze-xxxx.onrender.com`. That's your game.

### 4. Unlock your owner vault
Open your site once with your key on the end:

```
https://raze-xxxx.onrender.com/?owner=YOUR_OWNER_KEY
```

The key is saved in that browser and removed from the address bar. After that:
- the Locker shows the **Owner vault**, with every knife in any finish
- you get a **×** next to other players' leaderboard times, so you can remove them

Do this on each browser or device you use. To log out of owner on a browser, open `/?owner=` with nothing after it.

---

## Good to know

- **The free plan sleeps.** If nobody has the game open for 15 minutes, Render pauses the server.
  The next visitor waits up to about a minute while it wakes, and after that it's fast again.
  Render's Starter plan (about $7/month) removes the sleeping.
- **Updating the game:** replace `index.html` in your GitHub repo, using **Add file → Upload files**. Render redeploys by itself.
- **Playing a friend:** pick 1v1 Arena or Duo Climb and press Host. Send your friend the 4-letter code, and they join from their own browser.
- **Player identity:** each browser gets its own player ID, signed by the server so nobody can post times as someone else.
  If a player clears their browser data, they start fresh.
- **Cheating:** times are sent by the player's browser, so a determined cheater could fake one.
  The server rejects impossible ones, under 15 seconds or over 10 hours. Anything else odd you can remove with the owner ×.
- **Ghosts:** every leaderboard time also saves a replay of the run, so players can race the record holder's ghost.
  Each one is a few kilobytes and lives in Upstash next to the times; when you remove a time with the owner ×, its ghost goes too.
- **Without Upstash:** the server saves leaderboards to a `data` folder instead. That's fine on your own computer or a host with a permanent disk.
  On Render's free plan, those times get wiped every time it sleeps.

## Run it on your own computer
Install Node.js (version 18 or newer) from nodejs.org. Then, in this folder:

```
OWNER_KEY=pick-a-password node server.js
```

Open http://localhost:8080 to play, or http://localhost:8080/?owner=pick-a-password to unlock owner mode.
On Windows PowerShell, use: `$env:OWNER_KEY="pick-a-password"; node server.js`

## Settings
| Setting | What it does |
|---|---|
| `OWNER_KEY` | Your owner password. If you leave it out, nobody is owner. |
| `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN` | Keep leaderboards in Upstash. |
| `DATA_DIR` | Folder for leaderboards when not using Upstash. Defaults to `./data`. |
| `PORT` | Port to listen on. Hosts set this for you. |
| `MAX_CONNS_PER_IP` | Most connections from one internet address. Defaults to 40. |
