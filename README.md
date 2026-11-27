# Food Hub

A Thai food ordering web application built with **Node.js**, **Express**, **EJS**, and **SQLite**.

## Features

- **Menu Catalog**: Browse Thai dishes stored in SQLite (`products`), filter by category, search by keyword, and view nutrition details.
- **Authentication & Persistent Sessions**: Register and log in with `bcrypt`-hashed passwords and SQLite-backed sessions (`express-session` + custom `SQLiteSessionStore`).
- **Shopping Cart & Checkout**: Authenticated users can add/remove items in their session cart and place orders persisted to `orders` and `order_items`.
- **Unique Daily Visitor Counter**: Tracks unique Home page (`GET /`) visitors by IP address per calendar day in the `Asia/Bangkok` (`+07:00`) timezone using a composite primary key `(ip_address, visit_date)` in `home_visitors`, recording both `first_visited_at` and `last_visited_at`.

## Tech Stack

- **Runtime**: Node.js
- **Framework**: Express 5
- **Templating**: EJS + Bootstrap
- **Database**: SQLite (`sqlite3`)
- **Auth & Sessions**: `bcrypt`, `express-session`

## Project Structure

```text
.
├── server.js                  # Express app setup and server entrypoint
├── render.yaml                # Render deployment configuration
├── src/
│   ├── db.js                  # SQLite connection, schema initialization, and product seeding
│   ├── sessionStore.js        # SQLite-backed express-session store
│   ├── visitorCounter.js      # Asia/Bangkok unique daily visitor tracking logic
│   ├── middleware/
│   │   └── auth.js            # Session locals and auth middleware
│   └── routes/
│       ├── auth.js            # /api/auth/* routes
│       ├── cart.js            # /api/cart/* routes
│       ├── pages.js           # /, /login, and /api/visitors routes
│       └── products.js        # /api/products route
├── views/                     # EJS templates and partials
├── public/                    # Static assets (CSS, JS, images, Bootstrap)
└── tests/                     # Node.js built-in test runner suites
```

## Getting Started

### Prerequisites

- Node.js (with built-in `node --test` support)
- npm

### Installation

```bash
npm install
```

### Run the Server

```bash
npm start
```

By default, the server runs at `http://localhost:3000` and initializes the SQLite database at `data/foodhub.db`.

### Run Tests

```bash
npm test
```

## Environment Variables

| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `3000` | Port the HTTP server listens on |
| `DB_PATH` | `data/foodhub.db` | Path to the SQLite database file |
| `SESSION_SECRET` | `foodhub-dev-session-secret` | Secret used to sign session cookies |
| `NODE_ENV` | — | Set to `production` to enable `secure` session cookies |

## API & Routes

### Pages & Health

- `GET /` — Home page (records unique daily visitor by IP and renders menu + visitor stats)
- `GET /login` — Login / registration page
- `GET /health` — Health check (`{ "status": "ok" }`)
- `GET /api/visitors` — Returns `{ visitDate, todayCount, totalCount }`

### Authentication (`/api/auth`)

- `GET /api/auth/me` — Current authenticated user info
- `POST /api/auth/register` — Register a new user
- `POST /api/auth/login` — Log in
- `POST /api/auth/logout` — Log out

### Products & Cart

- `GET /api/products` — List available products (supports `category` and `q` query params)
- `GET /api/cart` — Get current session cart
- `POST /api/cart/add` — Add product to cart (requires authentication)
- `DELETE /api/cart/:productId` — Remove product from cart (requires authentication)
- `POST /api/cart/checkout` — Create an order in SQLite and clear the cart (requires authentication)

## Deployment

A `render.yaml` configuration is included for deploying to Render (`npm ci` / `npm start`, health check at `/health`). If deploying with SQLite on Render, configure a Persistent Disk and set `DB_PATH` accordingly.
