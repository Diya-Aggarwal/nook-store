# Nook – Design for modern living

React storefront (Vite) + Node/Express API backed by **MongoDB** (products, orders, newsletter).

## MongoDB setup
1. Install MongoDB locally (or create a free MongoDB Atlas cluster).
2. `cp .env.example .env` and set `MONGODB_URI` (default: `mongodb://127.0.0.1:27017/nook`).
3. Start the app. On first run the `products` collection is seeded automatically from `server/catalog.js` + `server/descriptions.js`.
   Re-seed anytime with `npm run seed -- --force` (wipes products).

## Run (development)
```bash
npm install
npm run dev        # API on :3001 + Vite on http://localhost:5173 (proxies /api)
```

## Run (production, single server)
```bash
npm install
npm start          # builds the frontend, then serves site + API on http://localhost:3001
```
Requires Node 20.6+. Env vars: `MONGODB_URI`, `PORT`, optional `ADMIN_KEY`.

## API
| Method | Route | Purpose |
|---|---|---|
| GET | /api/catalog | products, hero slides, testimonials, rooms |
| GET | /api/products?cat=&q=&sort=lo\|hi | list / filter products |
| GET | /api/products/:id | one product (with `desc` and `specs`) |
| POST | /api/products | create product |
| PUT / PATCH | /api/products/:id | update product (send only changed fields) |
| DELETE | /api/products/:id | delete product |
| POST | /api/quote | server-side price calc `{items,ship,promo}` |
| POST | /api/orders | validate + place order (prices recomputed on server) |
| GET | /api/orders | this browser's orders (`X-Client-Id` header) |
| GET | /api/orders/:id | one order |
| POST | /api/orders/:id/cancel | cancel (only before shipping) |
| POST | /api/orders/:id/advance | demo: advance tracking |
| POST | /api/newsletter | subscribe |

Product writes (POST/PUT/PATCH/DELETE) are open unless you set `ADMIN_KEY`; then send header `X-Admin-Key: <key>`.

Example:
```bash
curl -X POST localhost:3001/api/products -H "Content-Type: application/json" \
  -d '{"n":"Test Chair","b":"Nook Studio","p":199,"cat":"Chairs","desc":"A test chair.","specs":{"Material":"Oak"},"k":["#222"]}'
```
Clicking a product image in the store opens a popup with its description, specs, colours and an *Add to cart* button.

## Structure
```
server/index.js     Express app (routes, validation, pricing)
server/catalog.js   products, slides, testimonials
server/db.js        MongoDB connection (Mongoose)
server/models.js    Product, Order, Subscriber schemas
server/razorpay.js  Razorpay API client, signature verification, refunds
server/seed.js      first-run product seeding
server/descriptions.js  product descriptions + specs
src/api.js          fetch client
src/components/     React UI (data now comes from the API)
```
## Razorpay payments
1. Create a Razorpay account and copy your **Key Id / Key Secret** (Dashboard -> Account & Settings -> API Keys; use *Test Mode* keys first).
2. Put them in `.env` (`RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`) and restart. The server log should say `Razorpay enabled`.
3. (Recommended) Add a webhook in Dashboard -> Webhooks: URL `https://YOUR-DOMAIN/api/payments/razorpay/webhook`, events `payment.captured` and `order.paid`, and set the same secret as `RAZORPAY_WEBHOOK_SECRET`. For local testing expose :3001 with a tunnel such as ngrok.
4. Test card: `4111 1111 1111 1111`, any future expiry, any CVC, OTP `1234`/success. Test UPI: `success@razorpay`.

Flow: checkout -> `POST /api/payments/razorpay/order` (server recomputes the amount, creates a Razorpay order and a *pending* Nook order) -> Razorpay popup -> `POST /api/payments/razorpay/verify` (HMAC signature check, order becomes *paid*). The webhook marks the order paid even if the customer closes the tab early. Cancelling a paid order issues a Razorpay refund automatically. Cash on delivery still uses `POST /api/orders`. When Razorpay keys are not set, the old offline demo payment flow is used.

Currency: Razorpay charges in `RAZORPAY_CURRENCY` (default INR). The storefront shows "$" prices, so either set `RAZORPAY_FX_RATE` or change the prices to rupees.

| Method | Route | Purpose |
|---|---|---|
| GET | /api/payments/config | is Razorpay on + public key id |
| POST | /api/payments/razorpay/order | create Razorpay order + pending Nook order |
| POST | /api/payments/razorpay/verify | verify signature, confirm order |
| POST | /api/payments/razorpay/fail | mark abandoned/failed attempt |
| POST | /api/payments/razorpay/webhook | Razorpay server-to-server events |

