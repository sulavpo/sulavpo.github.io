# Sulav Poudel | Mobile App Developer

Sulav Poudel’s portfolio showcases Flutter, Android, iOS, and connected-device projects. Visitors can explore project case studies and app screenshots, try simulated device pairing and appointment booking, and browse work experience and skills.

[Live portfolio](https://sulavpo.github.io/) · [Projects](https://sulavpo.github.io/projects/) · [About](https://sulavpo.github.io/about/) · [Contact](https://sulavpo.github.io/contact/)

## Preview locally

Use Node.js 20.9 or later.

```bash
npm ci
npm run dev -- --webpack --hostname 127.0.0.1
```

Open [localhost:3000](http://127.0.0.1:3000/) after the development server starts.

## Publish an update

Build the static site with its public URL so the generated sitemap points to GitHub Pages. The build downloads Google Fonts and writes the site to `out/`.

```bash
SITE_URL=https://sulavpo.github.io npm run build
npm run typecheck
```

1. Open a separate checkout of the [public Pages repository](https://github.com/sulavpo/sulavpo.github.io) on `main` and pull the latest changes.
2. Copy the contents of `out/` into the root of that checkout. Remove stale generated files and keep `.nojekyll` at the root so GitHub Pages serves the `_next/` assets.
3. Review, commit, and push the generated files to `main`. GitHub Pages publishes from the root of that branch. Check the deployment in the repository’s [Actions tab](https://github.com/sulavpo/sulavpo.github.io/actions) and open the live site when it completes.

## Edit the portfolio

- `data/profile.ts` contains contact links, skills, education, and experience.
- `data/projects.ts` contains project categories, contributions, and store links.
- `components/PortfolioHome.tsx` defines the landing page, including the interactive prototypes and career timeline.
- `components/ProjectGallery.tsx` renders the project archive. Direct links use the project ID, for example `/projects/#hypnotik-fx`.
- `components/PocketPortfolio.tsx` contains the phone launcher and its case-study sheets. Open them directly with links such as `/#work/hypnotik-fx`.
- `components/DeviceDemo.tsx` and `components/ClinicDemo.tsx` contain the connected-device and appointment-booking simulations.
- `public/` contains project screenshots, portraits, logos, and scene artwork.
- The contact section opens the visitor’s email client. Copying the address requires a browser with clipboard support.

## Artwork

The interactive phone stage uses `public/scenes/metal-study.webp`, generated with the built-in ImageGen tool and encoded as 1120 × 1400 WebP.

> Use case: product-mockup. Asset type: background photograph for a premium mobile engineer portfolio, live HTML phone will be layered on its center. Render a vertical 4:5 photographic macro study of understated industrial design, like precision-machined graphite aluminum and dark glass cut by one understated narrow warm copper edge reflection. Matte charcoal planes and softly lit textured ribs sweep diagonally from the lower left to the right edge. Fine honest grain like etched metal, authentic studio strip-light, deep shadow, minimal restraint, fine editorial product photography. Keep the vertical central third quiet and dark for the foreground object. No phone silhouette, no distinct object, no screen, no typography, no symbols, no buttons, no watermark. Gray on gray with a trace of warm bronze, never orange neon.

The previous visual explorations are saved in `public/scenes/`. They were generated with the built-in ImageGen tool and encoded as 1600 × 900 WebP assets.

Each prompt used this shared brief.

> Use case: photorealistic-natural. Asset type: wide 16:9 full-bleed decorative background for a premium mobile software engineer portfolio. Photoreal cinematic analog photography, physically plausible details, Japanese industrial product editorial composition, black graphite workspace, natural textured matte materials, strong selective light, gentle film grain, rich shadow detail, no cyberpunk excess. Composition is critical: left one third falls away into near-black, unbusy negative space for accessible web type. Main subject is on the center-right, about 58 to 82 percent across, occupying the middle two-thirds of image height; do not crop the primary subject. No typography, no readable text, no logos, no watermark. These are generic fictional tools, not identifiable products.

- `editor.webp` Subject: a pitch-dark coding desk, an upright modern titanium smartphone angled three-quarters on the right with an illuminated warm amber abstract code-like pattern of short bars on the screen, larger softly defocused monitor with abstract tiny code-like lines behind it, warm low-key tungsten reflections, charcoal and restrained burnt orange. Low eye-level close-up in a real night-time developer studio. A faint violet accent deep in the background; orange is dominant. The smartphone is luminous enough to read clearly in a dim web hero.
- `apps.webp` Subject: two premium unbranded mobile test phones lying at two complementary angles on a graphite antistatic mat, their screens displaying original abstract mobile interface geometry, one glowing violet around a light controller dial and the second emitting a muted mint-blue from cards; no readable labels on either. View from a shallow overhead angle, dark violet and charcoal lighting, tactile brushed edges. The phones, placed center-right, are the clearly visible main subjects.
- `hardware.webp` Subject: a small real electronics development board and a compact matte-black wireless sensor on a graphite ESD bench, visible silver test pads, short neatly routed wires, ceramic antenna and copper traces, restrained soft cyan light and tiny amber status LED. Macro candid editorial hardware photograph, analog connection engineering bench. Main board and sensor sit center-right, photographed from a low 35-degree angle.
- `release.webp` Subject: close view of split mechanical keyboard, aluminum laptop edge with cool green blurred terminal-like command lines on the screen, and a small USB-C test cable beside the laptop on the center-right. Graphite workspace, restrained jade green monitor glow, soft amber edge light. A tangible evening release engineering workspace, no person, no hands.
