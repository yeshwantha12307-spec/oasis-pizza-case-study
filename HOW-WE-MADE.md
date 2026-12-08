\# How We Made Oasis Pizza



\## 1. Visual Direction \& Palette System

Rather than building a generic food-delivery template, Oasis Pizza was designed around an \*\*ultra-luxury editorial dining\*\* direction — pairing warm parchment surfaces with deep obsidian contrast and smoked glassmorphism:

\* \*\*Surface Tokens:\*\* Obsidian Black (`#0B0A0C`), Velvet Charcoal (`#161318`), Soft Pearl (`#F7F3EE`), and Alabaster (`#EDE6DD`)

\* \*\*Accent Tokens:\*\* Royal Burgundy (`#6B1226`), Rich Crimson (`#C81D3B`), Champagne Gold (`#D8B26E`), and Herb Basil (`#2E7D46`)

\* \*\*Glass Utilities:\*\* Custom `.glass-obsidian` and `.glass-burgundy` backdrop-blur surfaces for navigation bars, modals, and live order tickets.



\## 2. Single Source of Truth Architecture

All signature pizzas, custom builder ingredients (bases, sauces, cheeses, vegetables), combo offers, and weekly dining moods are structured cleanly so the storefront UI and backend validation stay aligned:

\* \*\*Server-Authoritative Pricing:\*\* Cart totals and custom pizza configurations are recalculated on the Express server before creating any payment order, preventing client-side price tampering.

\* \*\*Payment-Gated Stock Deduction:\*\* Ingredient quantities in MongoDB are deducted and recorded in an immutable `InventoryLogs` ledger only after Razorpay payment signature verification succeeds.



\## 3. Layered Motion Without Heavy 3D Overhead

Smooth, weighted motion is achieved by combining \*\*Lenis\*\* smooth scrolling, \*\*GSAP `ScrollTrigger`\*\*, and \*\*Framer Motion\*\* with hardware-accelerated CSS transforms:

\* \*\*Hero Table Orbit:\*\* A rotating circular table container paired with counter-rotating dish plates so every pizza stays upright while orbiting.

\* \*\*3D Menu Book:\*\* Paper leaf elements driven by normalized scroll progress (`rotateY` flips with sine-wave lift and dynamic spine shadow), snapping flat pages to zero 3D depth so typography remains pixel-sharp.

\* \*\*Pinned Pairings Reel:\*\* Maps vertical scroll distance into horizontal card translation with velocity-based tilt wobble and a wavy SVG text ribbon.



\## 4. Unified 3-Tier Google OAuth \& Operations Console

Authentication uses Google OAuth (`POST /api/auth/google`) with automatic role resolution:

\* \*\*Admin (`role: 'admin'`):\*\* Full access to Kitchen Command metrics, order status progression, ingredient restocking, audit trail ledger, and threshold alert triggers.

\* \*\*Staff (`role: 'staff'`):\*\* Operational access to live kitchen order queues, status updates (`Placed → Preparing → Baking → Out for Delivery → Delivered`), and inventory stock visibility.

\* \*\*Customer (`role: 'customer'`):\*\* Storefront ordering, saved custom builds, Razorpay checkout, and live delivery/takeaway tracking.



\## 5. Dedicated Mobile UX Engineering (`375×812`)

Mobile viewports were engineered specifically rather than simply scaled down:

\* \*\*Single-Viewport (`100dvh`) Hamburger Drawer:\*\* Locks both `Lenis` and `document.body` scroll while fitting all navigation shortcuts and cart actions inside a single screen height without vertical drawer scrolling.

\* \*\*Sticky Custom Builder Preview:\*\* Pins the interactive `PizzaVisualizer` wood peel at the top of the mobile viewport while scrolling through Step 1–4 base, sauce, cheese, and veggie cards so every tap updates the pizza in real time.

\* \*\*Streamlined Mobile Footer \& Spacing:\*\* Condenses stacked links into a compact 2-column grid alongside a collapsible flagship kitchen address card.



\## 6. Performance \& Full-Stack Serverless Deployment

\* \*\*Off-Screen Video \& Asset Discipline:\*\* A custom `LazyVideo` IntersectionObserver loads sources only when approaching the viewport and pauses playback off-screen.

\* \*\*Monorepo Serverless Deployment:\*\* Configured a unified Vercel deployment serving the Vite React bundle alongside the Express API (`/api/\*`) with cached MongoDB connection reuse for zero-friction cold starts.

