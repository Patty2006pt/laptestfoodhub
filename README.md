<<<<<<< HEAD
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
=======
# Food Hub — Full-Stack Food Ordering Web Application

A full-stack food ordering web application built with **Node.js**, **Express**, **EJS**, and **SQLite** (with related CRUD/auth patterns explored alongside **MySQL**). It supports user authentication, session-backed shopping cart management, transactional order checkouts, and unique daily visitor tracking.

## Key Features
- **Menu & Nutrition Browsing:** Displays food items across categories with descriptions, pricing, badges, and nutritional details (calories, protein, carbs, and fat).
- **Authentication & Persistent Sessions:** User registration, login, and logout backed by `express-session`, `bcryptjs` password hashing, and an SQLite session store so active sessions and carts survive server restarts.
- **Shopping Cart & Atomic Checkout:** Add or remove items in the session cart and submit orders across `orders` and `order_items` tables using SQL transactions (`BEGIN TRANSACTION`, `COMMIT`, `ROLLBACK`) with server-side price validation.
- **Unique Visitor Counter (Home):** Tracks unique daily visitors by IP address and date in the `Asia/Bangkok` timezone using a composite primary key (`ip_address`, `visit_date`) and SQL `UPSERT` (`ON CONFLICT DO UPDATE`) to record both first-visit and last-visit timestamps.

## Tech Stack
- **Runtime & Framework:** Node.js, Express.js
- **View Engine & Frontend:** EJS, Bootstrap 5, HTML5, CSS3, JavaScript (Fetch API / Async-Await)
- **Database:** SQLite (`sqlite3`) with parameterized queries (`Prepared Statements`)
- **Session & Security:** `express-session` (SQLite Session Store), `bcryptjs`, authentication middleware

## Project Structure
```text
├── data/               # SQLite database files (e.g., foodhub.db)
├── public/             # Static assets (images under /assets, CSS, Bootstrap, client JS)
├── src/
│   ├── db.js           # SQLite connection, schema initialization, and initial product seeding
│   ├── sessionStore.js # Custom SQLite session store
│   ├── middleware/     # Auth middleware and cart summary helpers
│   └── routes/         # Route handlers (pages, auth, products, cart)
├── tests/              # Automated test suite
├── views/              # EJS templates (index.ejs, login.ejs, partials/navbar.ejs)
└── server.js           # Application entry point (or app.js depending on setup)

## Installation dependencies
npm install

## Configure environment variables (optional)
Create a .env file if your environment uses custom values:
PORT=3000
SESSION_SECRET=your_session_secret
NODE_ENV=development

## Start the server
node server.js
(Replace server.js with app.js or check package.json scripts if different in your local setup.)

>>>>>>> 9f15eb8ba95606261a0d17ee3c1ebaea2533b089
