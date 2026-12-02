# Local Card Images Implementation Plan

> **Status: Planned — not started (2026-12-02).** Agreed in chat on 2026-12-02; no separate
> spec. When shipped: update `docs/reference/frontend/browser-load.md` and
> `docs/notes/security-watchlist.md` (Task 5 does this), then delete this file and its line
> in `docs/README.md`.

**Goal:** The 78 full-size card images are served from the app itself, so no card ever waits
on `steve-p.org`, in dev or on the Pi.

**Architecture:** The originals (WebP, about 55 KB each, about 4 MB in all) are committed to
`frontend/public/cards/` under their current basenames. Each `imageUrl` in
`frontend/src/lib/cards.ts` becomes `/cards/<basename>`. `frontend/Dockerfile` already copies
`public/` into the image, so the Pi gets the files with every deploy and needs no second
copy. `next/image` stays on for `TarotCard`; `remotePatterns` and the `steve-p.org` entry in
the image CSP go away.

**Tech stack:** Next.js 16 (`next/image`, Turbopack dev), sharp, vitest, curl.

## Design

**Why.** Measured on 2026-12-01 against the local dev server: a card image the optimizer had
not served before took 0.2–5.9 s, a cached one about 1 ms. Direct requests to `steve-p.org`
took 2.1 s and 6.4 s, with up to 3.3 s spent opening the connection, and one request through
the optimizer returned 504 after 7 s. The slow part is the remote host.

**How cards load today.**

| Where | Element | Request |
|---|---|---|
| `TarotCard` (spreads, saved readings, dialogs, profile day card) | `next/image` | `/_next/image?url=https://steve-p.org/…&w=…`; on a miss the server downloads, resizes, encodes AVIF, caches under `.next/cache/images` |
| `ShuffledDeck` front face and its pointer preload | raw `<img>` | browser fetches `https://steve-p.org/…` directly |
| `FaceUpDeck` (manual picker) | raw `<img>` | local `/cards/thumbs/<basename>` (already local) |

**On the Pi.** `frontend/docker-compose.yml` mounts no volume, so the optimizer cache is
inside the container and is emptied whenever a deploy recreates it. Today that means a
remote download per card and width after every deploy. After this plan it means one local
resize and encode per card and width after every deploy, with no network involved.

**Decisions.**

- **One copy, in the repo.** No files are placed on the Pi by hand; the image carries them.
- **Same basenames** (`sm_RWSa-T-00.webp`). `cardThumbUrl()` derives the thumbnail from the
  basename, so it keeps working untouched.
- **The optimizer stays on** for `TarotCard`. Local paths without a query string need no
  `images.localPatterns` (checked in `node_modules/next/dist/docs/01-app/02-guides/upgrading/version-16.md`).
- **No new download script.** The originals are fetched once (Task 1). After that the
  thumbnail script reads the local files and needs no network.

**Out of scope, with the trigger to revisit.**

- *Serving cards with `unoptimized`.* Revisit if the first view of a card after a deploy is
  noticeably slow on the Pi. The originals are already display-sized (the large card is
  160 px wide, 320 px at 2x).
- *A volume for `.next/cache/images` on the Pi.* Same trigger; it would keep the cache
  across deploys.

**Constraints to know.**

- In production every `.webp` under `public/` is served `immutable` for a year
  (`next.config.ts` `headers()`). Never replace a card image under the same filename; give
  a changed image a new name.
- **Open check before committing the files (blocks Task 1's commit, not the download).**
  Read on 2026-12-02 at `https://steve-p.org/cards/RWSa.html`: the images are a third-party
  scan of an original 1909 "Pam-A" Rider-Waite-Smith deck, cleaned up by the site owner,
  and the page says "can-I-use requests, please e-mail". No licence text was found on the
  pages read. The 1909 artwork itself is out of copyright; the restoration is the owner's
  work. So: e-mail the owner for permission to host the 78 images, and add a credit line
  (Pamela Colman Smith, A. E. Waite, scans restored by steve-p.org) to the About page. If
  permission is refused or unanswered, use another public-domain scan set under the same
  filenames instead. The committed thumbnails are already derived from these images, so
  the question exists today.

## File map

| File | Change |
|---|---|
| `frontend/public/cards/*.webp` | **new**, 78 files |
| `frontend/src/lib/cards.ts` | 78 `imageUrl` values, one comment |
| `frontend/src/lib/__tests__/card-thumbs.test.ts` | rewritten: local path and on-disk checks |
| `frontend/scripts/card-thumbs.mjs` | reads `public/cards/` instead of downloading |
| `frontend/next.config.ts` | drop `remotePatterns`, drop `https://steve-p.org` from `img-src` |
| `docs/reference/frontend/browser-load.md` | card image bullet |
| `docs/notes/security-watchlist.md` | F6 |
| `docs/notes/issues.md`, `docs/README.md` | work log line, plan line removed |

No backend change: saved readings store card names, and the page resolves the image from
`TAROT_DECK` (`findCardByNameSafe`).

## Task 1: Download the originals

The host is slow and sometimes times out, so the download retries. Run before `cards.ts` is
edited: the URL list comes from it.

- [ ] **Step 1: Download**

```bash
cd frontend
grep -o 'https://steve-p.org/cards/small/[^"]*' src/lib/cards.ts | sort -u \
  | xargs -n 1 -P 4 curl --fail --silent --show-error \
      --retry 5 --retry-all-errors --retry-delay 2 --max-time 60 \
      --remote-name --output-dir public/cards
```

Expected: no output, exit 0. If any URL fails after its retries, rerun the same command; it
overwrites what is there.

- [ ] **Step 2: Verify count and format**

```bash
ls public/cards/*.webp | wc -l                         # 78
file public/cards/*.webp | grep -vc 'Web/P image'      # 0
du -sh public/cards                                    # about 5 MB (4 MB new + 1 MB thumbs)
```

- [ ] **Step 3: Verify dimensions**

`browser-load.md` records the originals as 320x533. This prints any file that differs; a
different size is something to report, not a failure.

```bash
node -e '
const sharp = require("sharp"); const fs = require("fs");
(async () => {
  for (const f of fs.readdirSync("public/cards").filter((f) => f.endsWith(".webp"))) {
    const m = await sharp("public/cards/" + f).metadata();
    if (m.width !== 320 || m.height !== 533) console.log(f, m.width, m.height);
  }
})();'
```

Expected: no output.

## Task 2: Point the deck at the local files

- [ ] **Step 1: Write the failing tests**

Replace `frontend/src/lib/__tests__/card-thumbs.test.ts` with:

```ts
import { existsSync } from "node:fs";
import { resolve } from "node:path";
import { describe, it, expect } from "vitest";
import { TAROT_DECK, cardThumbUrl, CARD_THUMB_DIR } from "@/lib/cards";

const onDisk = (url: string) => existsSync(resolve(__dirname, "../../../public", url.slice(1)));

describe("card images", () => {
  it("serves every card's full image from public/cards, never a remote host", () => {
    const notLocal = TAROT_DECK.filter((c) => !/^\/cards\/[^/]+\.webp$/.test(c.imageUrl)).map((c) => c.name);

    expect(notLocal).toEqual([]);
  });

  it("has a distinct full image on disk for every card in the deck", () => {
    expect(TAROT_DECK.filter((c) => !onDisk(c.imageUrl)).map((c) => c.name)).toEqual([]);
    expect(new Set(TAROT_DECK.map((c) => c.imageUrl)).size).toBe(TAROT_DECK.length);
  });
});

describe("cardThumbUrl", () => {
  it("maps the full image to the thumb with the same basename", () => {
    expect(cardThumbUrl({ imageUrl: "/cards/sm_RWSa-T-00.webp" })).toBe("/cards/thumbs/sm_RWSa-T-00.webp");
  });

  it("has a generated thumbnail on disk for every card in the deck", () => {
    expect(TAROT_DECK.map(cardThumbUrl).filter((url) => !onDisk(url))).toEqual([]);
    expect(new Set(TAROT_DECK.map(cardThumbUrl)).size).toBe(TAROT_DECK.length);
    expect(CARD_THUMB_DIR).toBe("/cards/thumbs");
  });
});
```

- [ ] **Step 2: Watch them fail**

```bash
npx vitest run src/lib/__tests__/card-thumbs.test.ts
```

Expected: the two `card images` tests fail, each listing all 78 card names; the two
`cardThumbUrl` tests pass.

- [ ] **Step 3: Switch the deck**

```bash
sed -i '' 's#https://steve-p.org/cards/small/#/cards/#g' src/lib/cards.ts
grep -c 'imageUrl: "/cards/sm_RWSa-' src/lib/cards.ts   # 78
grep -c 'steve-p.org' src/lib/cards.ts                   # 0
```

In the same file, reword the `cardThumbUrl` doc comment's last sentence to: "Everywhere a
card is shown at reading size keeps `imageUrl`, the full image under `public/cards/`."

- [ ] **Step 4: Watch them pass**

```bash
npx vitest run src/lib/__tests__/card-thumbs.test.ts
```

Expected: 4 passed.

## Task 3: Thumbnail script reads the local files

With a relative `imageUrl`, the script's `new URL(card.imageUrl)` throws and `fetch` has
nothing to fetch.

- [ ] **Step 1: Edit `frontend/scripts/card-thumbs.mjs`**

Header comment, replace the "Downloads each card's full…" sentence with: "Reads each card's
full image from `public/cards/` and writes a 144x240 WebP to
`public/cards/thumbs/<same basename>`."

Add beside `OUT_DIR`:

```js
const PUBLIC_DIR = path.resolve("public");
```

Replace the loop body's source handling:

```js
for (const card of deck) {
  const input = path.join(PUBLIC_DIR, card.imageUrl);
  const output = path.join(OUT_DIR, path.basename(card.imageUrl));
  try {
    const info = await sharp(input)
      .resize({ width: WIDTH, height: HEIGHT, fit: "cover" })
      .webp({ quality: QUALITY })
      .toFile(output);
    total += info.size;
    console.log(`${path.relative(".", output)}  ${(info.size / 1024).toFixed(1)} KB`);
  } catch (error) {
    console.error(`fail ${card.name}: ${error.message}`);
    process.exitCode = 1;
  }
}
```

`loadDeckByRegex()` is unchanged: it captures whatever string `imageUrl` holds.

- [ ] **Step 2: Run it**

```bash
npm run cards:thumbs | tail -1     # "78 cards, … KB total", exit 0
git status --short public/cards/thumbs
```

If the thumbnails changed only by re-encoding, discard that: `git checkout -- public/cards/thumbs`.
The run is there to prove the script works offline, not to regenerate.

## Task 4: Remove the remote host from the config

- [ ] **Step 1: Edit `frontend/next.config.ts`**

Delete the `remotePatterns` array from `images`, and change the CSP line to:

```ts
      "img-src 'self' data: blob:",
```

- [ ] **Step 2: Confirm nothing references the host**

```bash
grep -rn "steve-p.org" src scripts next.config.ts    # no output
```

## Task 5: Docs

- [ ] `docs/reference/frontend/browser-load.md`: rewrite the "Small images where cards are
  drawn small" bullet so it says both sets are local: full images in `public/cards/`
  (served through `next/image` in `TarotCard`, as a plain `<img>` in `ShuffledDeck`),
  thumbnails in `public/cards/thumbs/`, generated from the full images by
  `npm --prefix frontend run cards:thumbs` with no network. Add the `immutable` filename
  rule from "Constraints to know".
- [ ] `docs/notes/security-watchlist.md` F6: `remotePatterns` is gone; the optimizer only
  serves local files. Keep the `dangerouslyAllowSVG` advice and the grep recipe.
- [ ] `docs/notes/issues.md`: dated line (what, status).
- [ ] Delete this plan and its line in `docs/README.md`.

## Task 6: Verify

- [ ] **Step 1: Checks**

```bash
npm --prefix frontend test                 # all green except the known TallyCard test
(cd frontend && npx tsc --noEmit)
npm --prefix frontend run lint             # 0 errors
npm --prefix frontend run build
make docs-check
```

- [ ] **Step 2: Local optimizer, dev stack up (`make dev`)**

Nothing here calls OpenAI or Resend.

```bash
t() { curl -s -o /dev/null -H 'Accept: image/avif,image/webp,*/*' \
  -w '%{http_code} %{time_total}s %header{x-nextjs-cache} %{content_type}\n' "$1"; }
t 'http://localhost:3000/_next/image?url=%2Fcards%2Fsm_RWSa-T-00.webp&w=256&q=75'   # 200 … MISS image/avif
t 'http://localhost:3000/_next/image?url=%2Fcards%2Fsm_RWSa-T-00.webp&w=256&q=75'   # 200 … HIT  image/avif
t 'http://localhost:3000/_next/image?url=https%3A%2F%2Fsteve-p.org%2Fcards%2Fsmall%2Fsm_RWSa-T-00.webp&w=256&q=75'   # 400
t 'http://localhost:3000/cards/sm_RWSa-T-00.webp'                                   # 200 image/webp
```

Record the MISS time: it is the new worst case for a first view.

- [ ] **Step 3: Browser**

Restart the dev server first. Open a saved reading, step through several with the
Previous/Next links, and draw a reading on `/reading` (shuffled and manual). In the network
panel: no request to `steve-p.org`, no CSP error in the console, cards appear without the
multi-second gaps. Check Safari and Chrome.

- [ ] **Step 4: After the next deploy, on the Pi**

```bash
docker exec tarot-next-app sh -c 'ls public/cards/*.webp | wc -l'    # 78
```

Then open a saved reading on the live site and note whether the first view of a card is
noticeably slow. If it is, that is the trigger for the two out-of-scope items above.
