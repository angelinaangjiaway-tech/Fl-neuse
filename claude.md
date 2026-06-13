Build a fashion e-commerce website for a Singapore-based womenswear label called Flâneuse.

BRAND POSITIONING
Flâneuse makes elevated basics with one interesting twist — easy throw-on pieces with a distinct silhouette. The name is the French word for a woman who strolls the city unhurried, observing, with no agenda, and that's the whole muse: the girl walking down New York City, cool, clean, sophisticated, effortless, never trying too hard, with a 90s sensibility (midi skirts, slip dresses, perfect tanks, a scarf knotted at the waist). The customer ranges from fashion obsessives to people who just want to look good without effort. The vibe is "clean girl, but quirky." Tagline lane to play with: "in no rush" / "no rush, all ease."

ART DIRECTION
- Mood: clean and minimal as the base, with quirky, playful moments layered on top. Restrained 95% of the time, with one expressive flourish per section.
- Color palette (use these, muted and soft throughout):
  - Background / canvas: warm cream off-white (#F8F3EE)
  - Primary accent: deep maroon / dark red (#6E2A33)
  - Soft blush pink (#F0D6D2) and dusty rose (#D8A7A3) as secondary accents
  - Text: warm near-black (#241E1C)
  - Use maroon sparingly for emphasis (buttons, hover states, the logo); let cream + blush dominate.
- Typography: pair a clean grotesque sans-serif for body/UI with ONE expressive high-contrast editorial serif for the logo and headlines. The serif is where the "quirky" personality lives. Generous whitespace, generous line-height.
- Micro-interactions: subtle, soft, slightly bouncy. Gentle fades and a little playfulness on hover. Nothing flashy. Everything should feel unhurried — slow, smooth transitions, never snappy or aggressive.

PAGE 1 — HOMEPAGE (the signature feature)
The hero is an interactive dress-up styling game, framed as "styling your look for a stroll through the city" — a digital paper-doll. This is the centerpiece and brand differentiator.
- Center stage: a simple illustrated/silhouette "model" figure standing against a subtle, soft NYC-street backdrop.
- Side rails (left and right, or a bottom drawer on mobile): draggable garment thumbnails grouped by category — dresses, tops/tanks, skirts, scarves, accessories.
- Mechanic: the user drags a garment onto the model and it layers onto the body (correct z-index so a scarf sits over a dress, etc.). They mix and match to build a full look.
- Each garment on the model is a real product. A live "Shop the Look" panel updates as they dress the model, showing the worn items as small product cards with name + price, and a running total.
- Clicking any worn item (or its card) routes to that item's product page.
- Include playful controls: a "shuffle / randomize a look" button and a "reset" button.
- Mobile fallback: tap-to-dress instead of drag-and-drop.
- Use placeholder transparent-background PNGs or simple SVG garment shapes for now, layered by z-index, so the layering works out of the box.
Below the game: a short brand statement about the Flâneuse ethos — unhurried, effortless, observant — a "Shop New In" strip, and a soft editorial banner.

PAGE 2 — SHOP / COLLECTIONS
Replicate the clean editorial product-grid layout of modemischiefstudios.com/collections/all:
- Minimal product grid, 3 columns on desktop, 2 on tablet, 1–2 on mobile.
- Large editorial product photography, lots of whitespace, generous gutters.
- Each card shows ONLY: product image, product name, price. No clutter.
- On hover: swap to a second product image (e.g. a styled/on-body shot).
- Top nav dropdowns: SHOP BY (All, New Arrivals, Bestsellers), CLOTHING (Tops, Tees & Tanks, Dresses, Skirts, Pants, Sets), with a clean sticky header.
- Optional left-side filter (category, size, color) that stays understated.

PAGE 3 — PRODUCT DETAIL PAGE
- Large image gallery on the left (thumbnails to switch), product info on the right.
- Product name, price, short description, size selector, "Add to Cart" button in maroon.
- A small "style it" callout linking back to the dress-up game with this piece pre-loaded onto the model.

GLOBAL
- Sticky minimal header with the Flâneuse logo centered, nav, search, cart.
- Footer: customer care links, social links, newsletter signup with a soft blush background.
- Fully responsive, mobile-first.
- Use placeholder product images and ~8–12 sample products across dresses, skirts, tanks, and scarves so every page feels populated.

Make it feel like a real, shippable fashion site — editorial, calm, and confident, with the dress-up game as the memorable, quirky hook.
