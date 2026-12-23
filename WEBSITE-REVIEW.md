# Unikle website review

Date: 23 December 2026

Goal: improve the site while keeping the Unikle style (dark navy, crimson, cream, Space Grotesk and Inter).

Mockups (desktop and mobile): https://claude.ai/artifact/9QfnuMaJrGNbevb8D1CwEJ

## Recommendations, in order

| # | Problem today | Change |
|---|---|---|
| 1 | The hero shows the bike in a box, partly covered by labels | Show the bike on its own, large, on cream, with no labels |
| 2 | Pro and Family content is hidden behind tabs | Three photo cards: work, family, rental |
| 3 | Specs such as 200 kg repeat in several places | Group them in one block |
| 4 | I found no prices | Add starting prices and lead time |
| 5 | The contact form only opens the visitor's email app, so leads can be lost | Connect a real form service and keep the form short |
| 6 | On mobile there is no menu, press logos stack into a tall column and the page is very long | Add a menu and a sticky "Call / Quote" bar, and condense the page |
| 7 | The logo is tiny and press logos are faint | Enlarge the logo (ideally a horizontal version) and write press names as text |

## Media

**Video.** Include it at the top of the workshop section, with a play button rather than autoplay. It shows Adrien bending a tube and has no sound.

- `public/media/cintrage-atelier.mp4` is 55 MB (1080p, 1 min 25).
- A 720p version is about 9 MB:

```sh
ffmpeg -i public/media/cintrage-atelier.mp4 -an -vf scale=1280:-2 -c:v libx264 -crf 27 -movflags +faststart public/media/cintrage-atelier-720.mp4
```

**Hero image.** The mockup uses `biporteur-profile.png` (no people). The folder has no good riding photo with just one person. Photo to request from Adrien: one rider on a loaded bike, on a Béarn road, wide format, with empty space on one side.

**Images.** Several are 1 to 1.8 MB. Use Astro's image component to resize and compress them.

## To check before going live

- The FAQ mentions a "bonus vélo cargo", but the national bonus has ended ([source](https://blog.cyclable.com/2026/06/12/aides-a-lachat-dun-velo-cargo-en-2026-ou-combien-pour-qui/)). The mockup rewords the answer.
- "Zéro zone ZFE" should say exactly what is meant. Low-emission zones still exist ([source](https://www.banquedesterritoires.fr/loi-de-simplification-les-zfe-remises-en-piste-apres-la-decision-du-conseil-constitutionnel)).
- Fill or remove the `[PRIX]`, `[DÉLAI]` and `[À PRÉCISER]` placeholders in the mockup.

## Limits of the mockups

- The mobile version is condensed. It leaves out the savings calculator, the FAQ and Adrien's story. Bring the story and FAQ back as short sections when building.
- The mobile menu button and the form are drawn only and do not work yet.
