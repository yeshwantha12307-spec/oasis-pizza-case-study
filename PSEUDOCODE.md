\# Pseudocode — Core Interactive \& Full-Stack Logic



Plain-language pseudocode illustrating how the interactive storefront engines, custom pizza builder, and full-stack operations pipeline work.



\---



\## 1. Hero: Rotating Signature Table

```text

pizzas = DATA.signaturePizzas                // 8 signature pizzas

place each pizza on a circle at angle (i \* 360 / 8)

current = 0



function goTo(index):

&#x20;   current = wrap(index, 0..7)

&#x20;   table.rotation = -current \* 45deg        // bring active pizza to front

&#x20;   for each pizza in table:

&#x20;       pizza.rotation = +table.rotation     // counter-rotate to stay upright

&#x20;   update active title, price, tags, and description



arrows / keyboard -> goTo(current ± 1)

pointer drag      -> rotate continuously; on release snap to nearest 45deg slot

"View the Pizza"  -> zoom active plate, animate ingredient sprites outward

2\. Set Your Own Table (Interactive Pre-Order)

Plaintext

tableOrder = {}                              // itemId -> quantity



on "+" click for item d:

&#x20;   tableOrder\[d] += 1

&#x20;   if plate for d not on table:

&#x20;       place plate at next open coordinate with drop + bounce animation

&#x20;   else:

&#x20;       update "×n" quantity badge on existing plate

&#x20;   recalculate ticket lines and live total = Σ (item.price \* qty)



on "Add Table to Cart":

&#x20;   push all selected items into global CartContext

&#x20;   open slide-over Cart drawer

3\. 3D Menu Book (Scroll-Driven Page Turns)

Plaintext

leaves = menuChapters                        // front + back face per sheet

sectionHeight = viewportHeight \* (1 + leaves.length \* 0.8)



on animation frame (when section is near viewport):

&#x20;   targetProgress = map((scrollY - sectionTop) / (sectionHeight - viewportHeight), 0..leaves.length)

&#x20;   p = p + (targetProgress - p) \* 0.09      // damped follow



&#x20;   for each leaf i:

&#x20;       t = easeInOut(clamp((p - i - 0.1) / 0.8, 0, 1))

&#x20;       if t == 0 or t == 1:

&#x20;           flatten leaf with 0px 3D depth     // keeps text pixel-sharp

&#x20;           render only if top leaf of left or right stack

&#x20;       else:

&#x20;           lift = sin(π \* t)

&#x20;           apply rotateY(-180deg \* t), elevation lift, and spine shadow



chapterChip click -> smooth-scroll window to target spread offset

4\. 4-Step Custom Pizza Studio \& Sticky Mobile Preview

Plaintext

selection = { base: defaultBase, sauce: defaultSauce, cheese: defaultCheese, veggies: \[] }



on ingredient toggle(step, item):

&#x20;   if step in \[base, sauce, cheese]:

&#x20;       selection\[step] = item

&#x20;   else:

&#x20;       toggle item in selection.veggies (up to maxToppings)



&#x20;   re-render PizzaVisualizer SVG/layered peel:

&#x20;       draw crust rim -> spread sauce layer -> melt cheese layer -> scatter veggie toppings

&#x20;   compute displayPrice = base.price + sauce.price + cheese.price + Σ veggie.price



on mobile (< 1024px):

&#x20;   keep PizzaVisualizer pinned at sticky top-\[64px] while user scrolls Step 1..4 cards

5\. Mobile Hamburger Drawer (Single-Viewport 100dvh Lock)

Plaintext

on drawerOpen():

&#x20;   Lenis.stop()

&#x20;   document.documentElement.style.overflow = "hidden"

&#x20;   document.body.style.overflow = "hidden"

&#x20;   render fixed inset-0 h-\[100dvh] flex-col justify-between panel

&#x20;   fit Header + 6 Page Shortcuts + Bottom Actions inside 100dvh with zero scroll



on drawerClose():

&#x20;   restore documentElement \& body overflow

&#x20;   Lenis.start()

6\. Server-Verified Checkout \& Inventory Deduction

Plaintext

POST /api/orders/create:

&#x20;   authenticate user via JWT

&#x20;   fetch authoritative item \& ingredient prices from MongoDB

&#x20;   verify all required ingredients have stock >= ordered quantity

&#x20;   calculate serverTotal = subtotal + tax + deliveryFee

&#x20;   create Order (status: "PENDING\_PAYMENT") and Razorpay Order

&#x20;   return razorpayOrderId + serverTotal to client



POST /api/payments/verify:

&#x20;   verify HMAC-SHA256 signature (razorpay\_order\_id + "|" + razorpay\_payment\_id)

&#x20;   mark Payment as "CAPTURED" and Order as "PLACED"

&#x20;   for each ingredient used in Order:

&#x20;       decrement Inventory.stock by required units

&#x20;       insert immutable entry into InventoryLogs

&#x20;       if Inventory.stock <= Inventory.lowStockThreshold:

&#x20;           create LowStockAlert and notify ADMIN\_ALERT\_EMAIL

7\. Unified 3-Tier Google OAuth Role Resolution

Plaintext

POST /api/auth/google (idToken):

&#x20;   verify Google idToken via OAuth2Client

&#x20;   email = payload.email.toLowerCase()



&#x20;   if email == env.ADMIN\_ALERT\_EMAIL:

&#x20;       assignedRole = "admin"

&#x20;   else if email == env.STAFF\_EMAIL:

&#x20;       assignedRole = "staff"

&#x20;   else:

&#x20;       assignedRole = "customer"



&#x20;   upsert User in MongoDB with role = assignedRole

&#x20;   sign JWT token and return { user, token }



\---



\### Quick Tip Before Pushing to GitHub

1\. Create a folder named `oasis-pizza-case-study` and save these 4 files inside it (`README.md`, `HOW-WE-MADE.md`, `PROMPTS.md`, `PSEUDOCODE.md`).

2\. Create a `screenshots/` subfolder inside `oasis-pizza-case-study` and drop in your storefront + Admin/Staff screenshots matching the filenames listed in `README.md`.

3\. Push `oasis-pizza-case-study` as a \*\*Public\*\* GitHub repository while keeping your full-stack-website

