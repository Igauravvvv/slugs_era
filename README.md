# SlugsEra | Clothing storefront and checkout

[Visit the store](https://slugsera.com) · [Pricing logic](api/_lib/checkout.ts) · [Payment handlers](api/payment) · [Tests](tests)

I built the storefront and checkout for SlugsEra, a clothing brand I co-founded. The store has served 100+ registered users and fulfilled 200+ orders. Customers can pay online through Razorpay or choose cash on delivery.

![SlugsEra winter collection storefront](https://raw.githubusercontent.com/Igauravvvv/Igauravvvv/main/slugsera.png)

## How checkout works

The browser displays a cart, but the server determines the payable amount. A customer may leave a tab open while an item sells out or an offer changes. Repricing at checkout keeps the order tied to the current catalogue.

~~~mermaid
flowchart LR
  A[React cart] --> B[Server pricing and inventory checks]
  B --> C[Razorpay order]
  C --> D[Verify payment signature]
  B --> E[Cash on delivery]
  D --> F[Order confirmation]
  E --> F
~~~

| Decision | Implementation |
| --- | --- |
| Calculate prices and apply eligible promotions | [Shared checkout logic](api/_lib/checkout.ts) |
| Create an online order and handle retries | [Order creation](api/payment/create-order.ts) |
| Validate the payment response on the server | [Verification](api/payment/verify.ts) |
| Handle orders that do not require an online payment | [Cash on delivery](api/payment/cod.ts) |
| Separate customer communication from payment handling | [Order emails](api/_lib/order-email.ts) and [retry logic](api/_lib/retry-order-emails.ts) |

## Code and data

- [src](src) contains the React and TypeScript storefront, built with Vite.
- [api](api) contains the serverless handlers. [server](server) contains the separate Node.js and Express service. Starting Express alone does not emulate Vercel's file-based routes.
- [schema.sql](schema.sql) and [migrations](migrations) document the PostgreSQL data model and its evolution. Use a separate Supabase development project.

## Local development

Install dependencies for both packages from the repository root.

~~~sh
npm ci
npm --prefix server ci
~~~

Use [.env.example](.env.example) to configure local development. Use test-mode payment credentials and keep server secrets out of the browser bundle. Check the environment loading in [server/index.ts](server/index.ts) when running the Express service separately.

~~~sh
npm run dev:all
~~~

For the storefront alone, run `npm run dev`. For the Express service alone, run `npm run dev:backend`. Use a Vercel-compatible environment for the serverless payment routes.

## Verification

~~~sh
node --test tests/*.test.mjs
npm run lint
npm run build
~~~

The [cash-on-delivery tests](tests/cod.test.mjs) exercise that path separately. For an end-to-end payment check, use Razorpay test mode and a disposable database. Confirm that a retry does not create a second order, a stale cart is repriced, and a failed payment never appears as paid.
