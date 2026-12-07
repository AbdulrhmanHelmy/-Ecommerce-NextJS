# Ecommerce Next.js Storefront

A Next.js and TypeScript storefront with product browsing, product comparisons, account registration and sign-in, carts, wishlists, and a management interface. The matching [Express and MongoDB API](https://github.com/AbdulrhmanHelmy/Ecommerce-Nodejs) handles persistence and authentication.

## Application structure

| Path | Role |
| --- | --- |
| `app/products` and `app/product/[slug]` | Browse the catalog and view a product. |
| `app/compare`, `app/cart`, and `app/wishlist` | Compare products and manage saved selections. |
| `app/login`, `app/register`, and `app/profile` | Sign in, register, and manage a profile. |
| `app/mang` | Manage products, orders, promotions, and users. |
| `components` and `Context` | Shared navigation, footer, and theme state. |

The storefront sends credentials to the API on sign-in, stores the returned token in browser storage, and sends it with authenticated requests. Storefront pages use a bearer token, and management pages commonly send an `x-auth-token` header. The management layout checks the admin role through the API. The API remains responsible for access control.

## Local development

Start the [backend](https://github.com/AbdulrhmanHelmy/Ecommerce-Nodejs) with MongoDB. In this repository, create `.env.local` with:

```dotenv
NEXT_PUBLIC_API_URL=http://localhost:5000/api
```

```sh
npm ci
npm run dev
```

Open `http://localhost:3000`. Run `npx tsc --noEmit` and `npm run build` to check the frontend. The API repository contains a product-slug test suite.
