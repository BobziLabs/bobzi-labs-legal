# Bobzi Labs legal pages

These are public privacy policies and account deletion pages for games by Bobzi Labs. They are
published with GitHub Pages from the `main` branch, at the repository root.

| Page | URL |
| --- | --- |
| Home | https://bobzilabs.github.io/bobzi-labs-legal/ |
| RicoBlast privacy policy | https://bobzilabs.github.io/bobzi-labs-legal/ricoblast/privacy/ |
| RicoBlast account deletion | https://bobzilabs.github.io/bobzi-labs-legal/ricoblast/account-deletion/ |

## Structure

```text
index.html                     legal homepage (lists every game)
assets/style.css               shared styles (no external fonts, scripts or trackers)
<game-slug>/privacy/           one privacy policy per game
<game-slug>/account-deletion/  one account deletion page per game
```

**To add a game:**
1. Copy the `ricoblast/` folder to a new game slug.
2. Rewrite both pages for that game's actual data practices.
3. Add a card for it on `index.html`.

**Rules:**
- This repository holds only public static pages.
- Never add game source code, configuration, credentials, keys or player data.

Contact: bobziLabs@gmail.com

## RicoBlast legacy URLs

Edit the policy and deletion pages in `ricoblast/`. Run
`python tools/sync_ricoblast_legacy.py` from the repository root to update both
legacy pages at `pocket-ricochet/`. Run it with `--check` to verify the copies
before committing. The legacy pages serve the same content without scripts or
redirects and use the canonical RicoBlast styles and assets.
