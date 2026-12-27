# Secret Santa

The draw happens on your computer. GitHub only gets the website and an encrypted file.

## Each year

1. Edit the top of `draw.mjs`: set `YEAR` to the new year and `REVEALED` to `false`, and check `PEOPLE`. Last year's pairs must already be in `HISTORY`. The budget follows the 2,500 kr + 500 kr a year rule on its own.
2. Run `node draw.mjs`. It writes `docs/santa.json` and `keys.txt` and prints one key per person. It never prints who got whom.
3. Send each friend only their own key, in a private message.
4. Commit and push `docs/`. The `.gitignore` already keeps `draw.mjs` and `keys.txt` out of the repo.
5. Keep the organiser archive key (last line of `keys.txt`) somewhere safe. `node draw.mjs --reveal <archive key>` prints the full list in the "X fékk Y" format.
6. Update the gift-swap date in `docs/index.html` (the `MEET` line and the two "Hittumst" labels).

## After the gifts are opened

1. Add the year's pairs to `HISTORY` in `draw.mjs`, and any gifts to `GIFTS`.
2. Set `REVEALED` to `true`.
3. Run `node draw.mjs --history`. This rewrites `docs/history.json` only; it makes no new draw and changes no keys.
4. Commit and push `docs/`. The site then shows the year's list in Sagan, Tölfræði and Hver og einn.

## GitHub Pages setup (once)

1. Create a new repository on github.com (it must be public for free Pages).
2. Push this folder to it.
3. Repository → Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/docs`.
4. The site appears at `https://<your-user>.github.io/<repo>/` after about a minute.

## Why the file is safe to make public

- Each recipient is encrypted with AES-256-GCM under a key derived from that person's 12-character key (PBKDF2-SHA256, 300,000 rounds).
- Keys are random, about 59 bits each. Guessing one by brute force would take thousands of years.
- `santa.json` holds no names in plain text, and the entries are shuffled, so it doesn't show who belongs to which entry.
