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

