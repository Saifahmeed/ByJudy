BY JUDY — Website Package
=========================

FILES
  index.html      Homepage (hero, philosophy, lookbook, collections, spotlight, instagram, newsletter)
  product.html    Product page — The Aura Velvet Robe
  product-2.html  Product page — The Wild Instinct Abaya

HOW TO USE
  These are complete, self-contained HTML files — all photography is embedded
  directly in each file (as base64), so there are no separate image files to
  keep track of and nothing will break if you move them. Double-click any file
  to open it in a browser, or upload all three together to any web host
  (Netlify, Vercel, GitHub Pages, cPanel, etc.) exactly as they are.

  Fonts (Cinzel, Cormorant Garamond, Jost) load from Google Fonts at runtime,
  so an internet connection is needed to see the intended typefaces — offline,
  the pages still work but fall back to your system font.

WHAT'S REAL VS. PLACEHOLDER
  Real photography used: the 5 shoot photos you provided are embedded across
  the hero, lookbook, collections grid, both product pages, and the Instagram
  strip.

  Placeholder / not wired up:
   - Bags & Accessories collection cards are icon-based — no real product
     photos exist for those yet. Shop Now on those currently goes nowhere (#).
   - Add to Bag, the WhatsApp enquiry link, and the newsletter signup are
     front-end only — no backend, cart, or email service connected.
   - A few Instagram tiles are icon placeholders, since Instagram blocks
     automated tools from pulling your real feed.

STRUCTURE NOTES FOR WHOEVER EDITS THIS NEXT
   - Both product pages share the same layout/CSS — duplicate product.html
     and edit the content block if you shoot a third item.
   - Size & Fit info lives inside each product page's accordion, not on the
     homepage, by design.
   - The gold "claw-mark" in the bottom-right corner is a scroll-progress
     indicator styled as the brand's motif — it draws in as you scroll down
     and retracts as you scroll up, on every page.
