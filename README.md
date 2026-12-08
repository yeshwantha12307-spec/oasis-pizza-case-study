\# Oasis Pizza — Wood-Fired Dining \& Kitchen Operations Platform (Making Of)



A full-stack luxury dining and pizzeria operations platform built from the ground up — combining an editorial, motion-driven customer storefront with a live kitchen command center, custom pizza studio, Razorpay checkout, and role-based Google OAuth.



\*\*Live Application:\*\* https://oibsip-wheat-eta.vercel.app



This repository documents \*\*how Oasis Pizza was designed and engineered\*\*: architecture decisions, section-by-section build prompts, plain-language pseudocode for the interactive engines, and UI screenshots across the storefront and kitchen consoles. The production source code is kept in a private repository.



| Layer | Stack \& Details |

| :--- | :--- |

| \*\*Frontend \& Motion\*\* | React 18, TypeScript, Vite, Tailwind CSS, Framer Motion, Lenis (weighted smooth scroll), GSAP (`ScrollTrigger`) |

| \*\*Backend \& Database\*\* | Node.js, Express, TypeScript, MongoDB + Mongoose, `node-cron` scheduled stock audits |

| \*\*Auth \& Payments\*\* | Unified Google OAuth (`Admin`, `Staff`, `Customer` roles), JWT sessions, Razorpay Checkout \& signature verification, Nodemailer alerts |

| \*\*Deployment\*\* | Full-stack serverless monorepo deployment on Vercel (`https://oibsip-wheat-eta.vercel.app`) |



\*\*Explore the Case Study:\*\*

\* \[HOW-WE-MADE.md](HOW-WE-MADE.md) — Architecture, design system, mobile UX engineering, and performance work

\* \[PROMPTS.md](PROMPTS.md) — The section-by-section build \& refinement prompts used during development

\* \[PSEUDOCODE.md](PSEUDOCODE.md) — Plain-language logic behind the interactive UI, custom pizza builder, and operations backend



\---



\## Screenshots \& Walkthrough



\### Customer Storefront

1\. \*\*Hero: Rotating Signature Table (`screenshots/01-hero-table.png`)\*\* — Top-down wood-fired stone table with 8 signature pizzas in orbit, drag/arrow rotation, and an interactive \*"View the Pizza"\* zoom with flying ingredient sprites.

2\. \*\*Set Your Own Table (`screenshots/02-set-table.png`)\*\* — Tap dishes across categories to drop plates onto the table with live `×n` badges and a synchronized pre-order ticket.

3\. \*\*Wood-Fired Kitchen \& Combos (`screenshots/03-kitchen-combos.png`)\*\* — Looping hearth showcase paired with curated feast combos and savings badges.

4\. \*\*Craft \& Kitchen Strips (`screenshots/04-craft-strips.png`)\*\* — Expanding vertical showcase strips highlighting dough fermentation, San Marzano prep, and brick-oven craft.

5\. \*\*Pinned Pairings Reel \& Wavy Ribbon (`screenshots/05-pairings-reel.png`)\*\* — Scroll-pinned horizontal pairing cards with velocity tilt, progress counter, and an interactive wavy SVG ribbon.

6\. \*\*Curated Offers Carousel (`screenshots/06-offers.png`)\*\* — Rounded editorial promo slider with seasonal wood-fired specials.

7\. \*\*3D Leather-Bound Menu Book (`screenshots/07-menu-book.png`)\*\* — Scroll-driven page-turning menu book with chapter chips (`Cover`, `Artisan Classics`, `Wood-Fired Signatures`, `Gourmet Sides`, `Craft Drinks`, `Desserts`).

8\. \*\*Fire \& Steam Split Wipe (`screenshots/08-fire-steam.png`)\*\* — Dual-station draggable comparison handle wiping between the 878°F flame deck and dough-proofing steam.

9\. \*\*Every Night Has a Mood (`screenshots/09-mood-dining.png`)\*\* — Seamless auto-scrolling strip of weekly dining moods that lift and expand details on hover or tap.



\### Interactive Builder \& Kitchen Command

10\. \*\*4-Step Custom Pizza Studio (`screenshots/10-custom-builder.png`)\*\* — Real-time visual pizza assembly across 5 bases, 5 sauces, 4 cheeses, and 8 fresh toppings with sticky mobile peel preview and server-verified pricing.

11\. \*\*Admin \& Staff Kitchen Command (`screenshots/11-admin-dashboard.png`, `screenshots/12-inventory.png`, `screenshots/13-staff-console.png`)\*\* — Google-authenticated operations portals for live order ticket progression, categorized ingredient stock control, immutable audit logs, and automated low-stock alerts.



\---



\*Built and deployed end-to-end by Yeshwanth Akbar — Attur Flagship Kitchen (`92/206, VOC Nagar, Attur, Salem - 636102`).\*



