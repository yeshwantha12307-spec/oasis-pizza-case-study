\# Build \& Refinement Prompts



Below are the structured prompts used to design, build, and refine each layer of \*\*Oasis Pizza\*\*, followed by the key iteration prompts that resolved layout, motion, and mobile UX edge cases.



\---



\## 0. Architectural Brief

Build a full-stack luxury pizzeria platform for \*\*Oasis Pizza\*\* (Flagship Kitchen: `92/206, VOC Nagar, Attur, Salem - 636102`). Combine an editorial, motion-rich React + TypeScript storefront with a Node.js, Express, and MongoDB backend supporting custom pizza building, server-verified Razorpay checkout, Google OAuth, and an Admin/Staff kitchen operations console. Use an obsidian (`#0B0A0C`), royal burgundy (`#6B1226`), crimson (`#C81D3B`), soft pearl (`#F7F3EE`), and champagne gold (`#D8B26E`) palette.



\## 1. Hero: Rotating Wood-Fired Table

Create the opening hero section featuring a top-down round stone table holding 8 signature wood-fired pizzas in a ring. Dragging or clicking the left/right arrows rotates the table smoothly so the active pizza faces the reader alongside bold display typography, price, and a \*\*"View the Pizza"\*\* button. Clicking \*\*"View the Pizza"\*\* zooms the plate and animates loose ingredients (basil leaves, roasted garlic, chilli flakes, cherry tomatoes) around the crust.



\## 2. Set Your Own Table

Build an interactive \*"Set Your Own Table"\* section with a large round table on the left and categorized menu tabs on the right. Tapping `+` drops the selected dish onto the next open table spot with a bounce animation and `×n` quantity badge, updating a sticky \*"Your Table"\* pre-order ticket with live ₹ totals.



\## 3. Wood-Fired Kitchen \& Combos

Create a full-width looping wood-fired oven showcase with dark editorial overlay, headline typography, and a \*\*"See the Menu"\*\* CTA, followed by 4 curated combo cards displaying category tags, ratings, crossed-out original prices, and savings badges.



\## 4. Craft \& Kitchen Strips

Build a row of tall expanding visual strips highlighting Oasis Pizza's craft (48-hour sourdough fermentation, San Marzano crush, 878°F deck bake, fresh burrata, truffle oil). Hovering expands a strip on desktop; on mobile, stack cleanly and let user taps take priority over scroll-triggered expansion.



\## 5. Pinned Pairings Reel \& Wavy Ribbon

Create a scroll-pinned horizontal pairings showcase where vertical scroll drives horizontal card movement with subtle velocity tilt and a live `01 / 08` progress bar, paired with a wavy SVG ribbon carrying scrolling pairing highlights.



\## 6. Curated Offers Carousel

Build a rounded editorial promo slider showcasing weekend wood-fired feasts and happy-hour specials with arrow controls, pagination dots, and high-contrast photography.



\## 7. 3D Menu Book

Build \*"The Menu — Open the Book"\*: a leather-bound menu cover that opens as you scroll and turns pages one by one with subtle paper bend and spine shadow. Pair full-bleed chapter photography on the left page with dish listings, veg/non-veg indicators, and dotted price leaders on the right, plus quick-jump chapter chips below.

\* \*\*Refinement Prompt:\*\* Ensure resting pages flatten to zero 3D depth so menu typography stays razor-sharp, and collapse excess vertical space beneath the book on mobile viewports.



\## 8. Fire \& Steam Split Wipe

Create a dual-station interactive frame comparing \*\*01 Fire (878°F Brick Deck)\*\* and \*\*02 Steam (48h Proofing \& Melt)\*\* with a draggable circular divider handle, large outlined background marquee text, and direct action triggers.



\## 9. Every Night Has a Mood

Build a burgundy-framed endless auto-scrolling strip of weekly dining mood cards (Wood-Fired Fridays, Burrata \& Jazz, Family Table Sundays, Midnight Hearth). Hovering or tapping lifts the card, pauses the strip, and reveals an expandable details panel underneath.



\## 10. 4-Step Custom Pizza Studio (`878°F`)

Build an interactive 4-step custom pizza builder (`Step 1: Base`, `Step 2: Sauce`, `Step 3: Cheese`, `Step 4: Veggies`) with an overhead wood-peel visualizer that renders selected layers in real time and syncs live pricing with the cart and checkout.

\* \*\*Mobile Refinement Prompt:\*\* Pin the `PizzaVisualizer` in a compact sticky header zone on mobile (`< lg`) so users see every topping land on their pizza immediately while scrolling through Step 1–4 cards.



\## 11. Full-Stack Backend, Google OAuth \& Operations Console

Wire up Express + MongoDB APIs with server-side price verification, Razorpay Test Mode checkout, automated inventory deduction with audit logs, `node-cron` low-stock email alerts, and a 3-tier Google OAuth login system routing \*\*Admin\*\*, \*\*Staff\*\*, and \*\*Customer\*\* roles to their respective portals.

