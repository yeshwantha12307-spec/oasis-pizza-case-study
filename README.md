<!-- Top Animated Wave Hero Banner -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0B0A0C,45:6B1226,100:C81D3B&height=230§ion=header&text=OASIS%20PIZZA&fontSize=58&fontColor=F7F3EE&fontAlignY=36&animation=fadeIn&desc=Wood-Fired%20Artisan%20Dining%20%26%20Kitchen%20Command%20Platform&descSize=18&descColor=D8B26E&descAlignY=58" width="100%" alt="Oasis Pizza Banner" />

  <!-- Animated Typing Tagline -->
  <a href="https://oibsip-wheat-eta.vercel.app">
    <img src="https://readme-typing-svg.demolab.com?font=Playfair+Display&weight=700&size=21&duration=2600&pause=850&color=C81D3B¢er=true&vCenter=true&multiline=false&width=820&height=44&lines=878%C2%B0F+Editorial+Storefront+Synced+with+Live+Kitchen+Operations;4-Step+Custom+Pizza+Studio+with+Real-Time+Peel+Visualizer;Scroll-Driven+3D+Menu+Book+%26+Rotating+Wood-Fired+Table;Unified+Google+OAuth+(Admin+%C2%B7+Staff+%C2%B7+Customer)+%26+Razorpay" alt="Oasis Pizza Features" />
  </a>

  <br />

  <!-- Primary Action & Tech Stack Badges -->
  <a href="https://oibsip-wheat-eta.vercel.app">
    <img src="https://img.shields.io/badge/LAUNCH_LIVE_APP-oibsip--wheat--eta.vercel.app-C81D3B?style=for-the-badge&logo=vercel&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/React_18-TypeScript-0B0A0C?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 18" />
  <img src="https://img.shields.io/badge/GSAP_%2B_Lenis-Motion_Engine-6B1226?style=for-the-badge&logo=greensock&logoColor=88CE02" alt="GSAP & Lenis" />
  <img src="https://img.shields.io/badge/Node_%2B_Express-MongoDB_Atlas-0B0A0C?style=for-the-badge&logo=mongodb&logoColor=47A248" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Razorpay-HMAC_Verified-161318?style=for-the-badge&logo=razorpay&logoColor=3395FF" alt="Razorpay" />

  <br /><br />

  <!-- Quick Navigation -->
  <p>
    <a href="#-live-walkthrough"><b>Live Walkthrough</b></a> •
    <a href="#-system-architecture"><b>System Architecture</b></a> •
    <a href="#-editorial-storefront"><b>Storefront Experience</b></a> •
    <a href="#-kitchen--admin-command"><b>Kitchen & Admin Console</b></a> •
    <a href="#-making-of-blueprint"><b>Making-Of Blueprint</b></a>
  </p>
</div>

<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" width="100%" alt="Divider" />

## 🎯 Project Vision

Most restaurant websites stop at a static PDF menu and a phone number. **Oasis Pizza** was engineered from scratch as an **end-to-end dining & kitchen operations platform** — pairing a luxury, motion-choreographed customer storefront with a server-authoritative order engine, real-time custom pizza studio, and role-based kitchen command center.

> *Note: This public repository showcases the complete system architecture, build prompts, plain-language pseudocode, and visual walkthroughs. Production source code resides in a private repository.*

---

## 🎬 Live Walkthrough

<div align="center">
  <a href="https://oibsip-wheat-eta.vercel.app">
    <img src="./assets/oasis-demo.gif" width="90%" alt="Oasis Pizza Interactive Walkthrough" />
  </a>
  <p><sub><b>Full-Stack Walkthrough:</b> Rotating Stone Table → Set Your Own Table → 3D Menu Book → 878°F Custom Pizza Studio → Kitchen Command</sub></p>
</div>

---

## ⚡ System Architecture

Every order flows through a **zero-trust server pipeline** — client totals are never trusted, payment signatures are cryptographically verified, and inventory stock is deducted atomically with an immutable audit trail.

<div align="center">
  <img src="./assets/architecture.svg" width="92%" alt="Oasis Pizza Animated Architecture Flow" />
</div>

<br />

<details>
<summary><b>🔍 Click to Expand: Core Engineering Pillars & Role Matrix</b></summary>
<br />

| Pillar | Architectural Implementation |
| :--- | :--- |
| **Authoritative Pricing** | Express recalculates all signature pizzas, custom bases, sauces, cheeses, and vegetable toppings directly from MongoDB before generating a Razorpay order. |
| **Atomic Stock Ledger** | Ingredient stock is decremented and logged in `InventoryLogs` **only** after Razorpay HMAC-SHA256 signature verification succeeds. |
| **3-Tier Google OAuth** | Single Google Sign-In endpoint automatically resolves **Admin** (`ADMIN_ALERT_EMAIL`), **Kitchen Staff** (`STAFF_EMAIL`), and **Customer** roles. |
| **Mobile-First UX (`375×812`)** | Single-viewport `100dvh` navigation drawer with `Lenis` scroll lock, sticky live peel preview on the custom builder, and compact 2-column footer. |
| **Serverless Monorepo** | Unified Vercel deployment serving the Vite React SPA alongside Express `/api/*` serverless functions with cached MongoDB connection reuse. |

</details>

---

## 🍕 Editorial Storefront Experience

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/01-hero-table.png" alt="Hero Rotating Table" /><br/>
      <b>01 · Rotating Signature Table</b><br/>
      <sub>8 wood-fired pizzas in orbit with drag rotation & flying ingredient zoom</sub>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/02-set-table.png" alt="Set Your Own Table" /><br/>
      <b>02 · Set Your Own Table</b><br/>
      <sub>Tap-to-drop plate physics with live <code>×n</code> badges & synced pre-order ticket</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/07-menu-book.png" alt="3D Menu Book" /><br/>
      <b>03 · 3D Leather-Bound Menu Book</b><br/>
      <sub>Scroll-driven page flips with spine shadows & zero-depth crisp typography</sub>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/10-custom-builder.png" alt="Custom Pizza Studio" /><br/>
      <b>04 · 4-Step Custom Pizza Studio (878°F)</b><br/>
      <sub>Live peel visualizer across 5 crusts, 5 sauces, 4 cheeses & 8 toppings</sub>
    </td>
  </tr>
</table>

---

## 🎛️ Kitchen & Admin Command Console

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./screenshots/11-admin-dashboard.png" alt="Admin Dashboard" /><br/>
      <b>05 · Admin Kitchen Command</b><br/>
      <sub>Verified Razorpay revenue, live ticket progression & low-stock watch</sub>
    </td>
    <td align="center" width="50%">
      <img src="./screenshots/12-inventory.png" alt="Inventory Control" /><br/>
      <b>06 · Categorized Ingredient Stock</b><br/>
      <sub>Threshold monitoring, manual calibration & immutable audit ledger</sub>
    </td>
  </tr>
</table>

---

## 📂 Making-Of Blueprint

Dive into the complete engineering documentation behind Oasis Pizza:

| File | Description |
| :--- | :--- |
| **[HOW-WE-MADE.md](HOW-WE-MADE.md)** | Design palette tokens, motion choreography without heavy 3D engines, mobile UX refinements & Vercel serverless setup |
| **[PROMPTS.md](PROMPTS.md)** | The exact section-by-section build and iteration prompts used to craft each storefront and backend module |
| **[PSEUDOCODE.md](PSEUDOCODE.md)** | Plain-language logic for the rotating pizza wheel, 3D menu book, custom builder pricing & checkout verification |

---

<div align="center">
  <p><b>Crafted & Deployed End-to-End by Yeshwanth Akbar</b> • Attur Flagship Kitchen (Salem, TN)</p>
  <a href="https://oibsip-wheat-eta.vercel.app">
    <img src="https://img.shields.io/badge/VISIT_OASIS_PIZZA-https%3A%2F%2Foibsip--wheat--eta.vercel.app-6B1226?style=for-the-badge" alt="Visit Live Site" />
  </a>
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:C81D3B,55:6B1226,100:0B0A0C&height=120§ion=footer" width="100%" alt="Footer Wave" />
</div>
