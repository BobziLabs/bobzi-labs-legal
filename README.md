# Bobzi Labs legacy legal redirects

This repository is retained **exclusively for backward compatibility** with older
RicoBlast (formerly Pocket Ricochet) versions and existing public links.
The current legal pages are maintained on the official [Bobzi Labs website](https://bobzilabs.com/).
Do not add new policies or games here.

GitHub Pages remains enabled, publishing the repository root from `main`.
**Do not delete this repository, disable Pages, or remove the existing public paths.**

| Preserved GitHub Pages path | Official destination |
| --- | --- |
| [`ricoblast/privacy/`](https://bobzilabs.github.io/bobzi-labs-legal/ricoblast/privacy/) | [Privacy Policy](https://bobzilabs.com/privacy/ricoblast/) |
| [`pocket-ricochet/privacy/`](https://bobzilabs.github.io/bobzi-labs-legal/pocket-ricochet/privacy/) | [Privacy Policy](https://bobzilabs.com/privacy/ricoblast/) |
| [`ricoblast/account-deletion/`](https://bobzilabs.github.io/bobzi-labs-legal/ricoblast/account-deletion/) | [Account Deletion](https://bobzilabs.com/delete-account/ricoblast/) |
| [`pocket-ricochet/account-deletion/`](https://bobzilabs.github.io/bobzi-labs-legal/pocket-ricochet/account-deletion/) | [Account Deletion](https://bobzilabs.com/delete-account/ricoblast/) |

Each path retains its `index.html`, so explicit `/index.html` links also continue
working. Redirects use an immediate HTML refresh (works without JavaScript),
JavaScript `location.replace`, a canonical URL, and a visible clickable fallback.
GitHub Pages serves these as static HTML redirects, not HTTP 301/308 responses.
The [repository homepage](https://bobzilabs.github.io/bobzi-labs-legal/) remains a
compatibility index linking to both official pages. Existing styles and assets
are retained at their original paths. Historical fragment identifiers are not
remapped to the new site's section headings; redirects open the official page.

## Maintaining redirects

Update the fixed destinations in `tools/sync_ricoblast_legacy.py`, then run:

```sh
python tools/sync_ricoblast_legacy.py
python tools/sync_ricoblast_legacy.py --check
```

Before committing, validate every preserved path, its automatic redirect and
clickable fallback, and confirm both official destinations return successfully.
After pushing, verify the deployed GitHub Pages paths as well.

This repository contains public static compatibility pages only. Never add game
source, credentials, private configuration, signing keys or player data.
