# AgentHUD Community Skins Registry

This repo is the source of truth for skins listed in **AgentHUD's** community
browser. Every entry in [`registry.json`](./registry.json) shows up inside
the app under `≡` → `Skins` → `🌐 Browse community skins…` and installs in one click.

> **Want your skin here?** Read [PUBLISHING.md](https://github.com/IAMMARBIT/AgentHUD/blob/main/docs/PUBLISHING.md) and open a PR.

## How it works

1. AgentHUD fetches `https://raw.githubusercontent.com/IAMMARBIT/agenthud-skins/main/registry.json` (15-minute client cache).
2. The user clicks **Install** on any entry; the app downloads the entry's `download` URL (a zip), unpacks it into `~/.agenthud/skins/<skin-name>/`, and the skin appears immediately in the Theme menu.
3. For paid skins, the user clicks **Buy** which opens the creator's own checkout URL (Stripe Payment Link / Gumroad / Ko-fi). The download URL is delivered by the creator's success page. **AgentHUD takes 0% in this version.**

## Submitting a skin (free)

1. Build your skin — see [SKINS.md](https://github.com/IAMMARBIT/AgentHUD/blob/main/docs/SKINS.md) and [PLUGINS.md](https://github.com/IAMMARBIT/AgentHUD/blob/main/docs/PLUGINS.md).
2. Zip your skin folder and host it on GitHub Releases (free, stable).
3. Generate a 1200×750 preview image (PNG/JPG, ≤ 500 KB).
4. Open a PR to this repo adding your entry to `registry.json`:

```json
{
  "name":        "neon-dragon",
  "author":      "kira_designs",
  "version":     "1.0.0",
  "description": "Crimson kanji + parallax dragon overlay.",
  "preview":     "https://.../neon-dragon/preview.png",
  "download":    "https://.../releases/download/v1.0.0/neon-dragon.zip",
  "tip_url":     "https://ko-fi.com/kira",
  "buy_url":     null,
  "price_usd":   null,
  "tags":        ["sci-fi", "anime"],
  "size_kb":     245,
  "downloads":   0
}
```

## Submitting a skin (paid)

Same as above, but set `buy_url` to your Stripe Payment Link / Gumroad / Ko-fi shop and `price_usd` to your price:

```json
{
  ...
  "buy_url":   "https://buy.stripe.com/3csXXX...",
  "price_usd": 5.00,
  ...
}
```

Your checkout's success page should reveal the download URL (or email a license-keyed link to the buyer).

## Quality bar

Maintainers review every PR for:

- **Manifest validates** — loads without errors in AgentHUD.
- **Preview image included** — represents the actual look of the skin.
- **License declared** — usually MIT for the manifest; your call on the art.
- **Plugin safety** — if you ship Python plugin widgets, they must not access the filesystem outside the skin folder, make network calls, or `eval()` user input. Plugins run inside AgentHUD with full Python access — bad actors get yanked.
- **No trademark / IP violations** — don't ship Marvel / Disney / Nintendo IP unless you have a license.

PRs that don't meet the bar get specific feedback; iterate and re-submit.

## Removal policy

Skins can be removed for: malicious code, broken downloads >30 days, copyright complaint, or creator request.

## Earnings

**v1 (now):** Free skins use `tip_url`. Paid skins use `buy_url` with the creator's own checkout. AgentHUD takes 0%. You keep 100% of revenue.

**v2 (planned):** A hosted AgentHUD marketplace will issue Stripe Connect Checkout sessions splitting 70% to creators / 30% to the platform. Existing entries keep working; you'll opt in to the platform flow if you want it (better discoverability, bundled promotions, gift cards).

## Repo structure

```
agenthud-skins/
├── README.md
├── registry.json          ← the authoritative index
└── <skin-name>/           ← optional in-repo source for skins you host here
    ├── manifest.json
    ├── preview.png
    └── ...
```

Skins can either live in this repo (handy for examples + first-time contributors) or anywhere else on the internet — the `download` URL in `registry.json` is what matters.
