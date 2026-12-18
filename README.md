# Pixel Patch: public site

The static pages for **Pixel Patch** (Android, `com.pixelpatch.puzzles`), served by GitHub Pages.

| Page | URL |
|---|---|
| Free browser demo | https://omarmohamedawad2320-alt.github.io/pixel-patch-site/play/ |
| Privacy policy | https://omarmohamedawad2320-alt.github.io/pixel-patch-site/privacy-policy.html |

The game's source is in a separate private repository. These files are built there and copied here.

**Where the demo's button goes:** one line in `play/index.html`, `var CTA_TARGET="testing";`.
- `"testing"`: the closed-test opt-in link (current).
- `"store"`: the public Play page, after launch.

Or per link, with no edit: `play/?cta=store`, `play/?cta=testing`, or `play/?cta=<https link on play.google.com or groups.google.com>`.
