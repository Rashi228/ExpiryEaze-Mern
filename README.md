# ExpiryEaze

ExpiryEaze is a MERN marketplace for food and medicine that is close to its expiry date. Vendors list discounted stock before it is wasted. Shoppers find those products, and medicine orders can require a prescription. An admin reviews pharmacy verification and orders.

## Features

**Shoppers**

- Register, log in, and reset a password
- Browse grocery and medicine products
- Add items to a cart and place an order
- Pay with Razorpay when keys are configured
- Upload a prescription when a medicine requires one
- See in-app alerts when a purchased product is nearing expiry

**Vendors**

- Register as a vendor and complete a profile
- Add, edit, and delete products with price, stock, category, and expiry date
- Upload a product image and an expiry-label photo
- Scan a barcode while adding a product
- Submit pharmacy details for medicine selling
- Receive an email and an in-app alert when a product expires within 30 days (email needs SMTP settings)

**Admin**

- Separate admin app for stats, medicine-verification review, and order status updates
- Create the first admin with `server/scripts/seedAdmin.js`

## Technologies

- **MongoDB** and **Mongoose** for data
- **Express.js** and **Node.js** for the API
- **React.js** for the shopper and vendor app (Create React App)
- **React.js** and **Vite** for the admin app
- **JWT** for login
- **Razorpay** for payments
- **Nodemailer** for expiry emails
- **Google Gemini** for the optional recipe helper

## Architecture

```text
expiryeaze-react/     Shopper and vendor UI     http://localhost:3001
admin-dashboard/      Admin UI                  http://localhost:5173
server/               Express API               http://localhost:5001
        |
        +-- MongoDB
```

Main API groups:

| Area | Base path |
| --- | --- |
| Auth, waitlist, password reset | `/api/v1/auth` |
| Products | `/api/v1/products` |
| Cart | `/api/v1/cart` |
| Orders | `/api/v1/orders` |
| Vendors and pharmacy verification | `/api/v1/vendors` |
| Prescriptions | `/api/v1/prescriptions` |
| Reviews | `/api/v1/reviews` |
| Notifications | `/api/v1/notifications` |
| Admin | `/api/v1/admin` |
| Payments | `/api/payment` |
| Recipes | `/api/v1/recipes` |

Roles stored on the user are `user`, `vendor`, and `admin`. Protected routes use a JWT from the `Authorization` header.

```mermaid
sequenceDiagram
    participant Vendor
    participant Shopper
    participant API as Express API
    participant DB as MongoDB

    Vendor->>API: Register and add product with expiry date
    API->>DB: Save product
    Shopper->>API: Browse, add to cart, place order
    API->>DB: Save order and update stock
    Note over API,DB: Every 12 hours
    API->>DB: Find products expiring within 30 days
    API->>Vendor: In-app alert and email
```

## Setup

You need Node.js 18 or newer, npm, and a MongoDB database (Atlas or local).

### 1. Backend

```bash
cd server
copy .env.example .env
npm install
npm run dev
```

On macOS or Linux, use `cp .env.example .env` instead of `copy`.

Edit `server/.env` and set at least `MONGO_URI` and `JWT_SECRET`. The API runs at `http://localhost:5001`.

Create an admin user after the database connects:

```bash
node scripts/seedAdmin.js
```

Run that command from the `server` folder. Set `ADMIN_EMAIL` and `ADMIN_PASSWORD` in `.env` first.

### 2. Shopper and vendor app

```bash
cd expiryeaze-react
copy .env.example .env
npm install
npm start
```

Open `http://localhost:3001`.

`REACT_APP_API_URL` must point at your API. The example file uses the local server. If this variable is missing, the app uses `http://localhost:5001/api/v1`.

### 3. Admin app

```bash
cd admin-dashboard
copy .env.example .env
npm install
npm run dev
```

Open `http://localhost:5173` and sign in with the admin account from the seed script.

## How to run a full local demo

Use three terminals:

1. `server` → `npm run dev`
2. `expiryeaze-react` → `npm start`
3. `admin-dashboard` → `npm run dev`

Quick check:

1. Register a vendor and add a product with a future expiry date.
2. Register a shopper, add that product to the cart, and place an order.
3. Sign in to the admin app and open orders.

Razorpay, email, and Gemini stay optional. The core list, cart, and order flow works without those keys. Checkout payment and expiry emails fail until the matching variables in `.env` are set.

## Screenshots

Add these images before you share the repository, then they will show below.

Save files in `docs/screenshots/`:

- `home.png` — home page
- `products.png` — shopper product list
- `add-product.png` — vendor add-product form
- `cart.png` — cart or checkout
- `admin.png` — admin dashboard

![Home](docs/screenshots/home.png)
![Products](docs/screenshots/products.png)
![Add product](docs/screenshots/add-product.png)
![Cart](docs/screenshots/cart.png)
![Admin](docs/screenshots/admin.png)

Demo video link: add a short screen recording URL here.

## Testing

These flows were exercised against the API and UI:

- Register and login for shopper and vendor
- Create, update, and delete a product
- Cart add, update, and remove
- Place an order
- Admin stats and order list when an admin user exists

Validation covers required product fields, name and email format, password length, and JWT checks on cart, product writes, prescriptions, and notifications. MongoDB errors and failed email sends are logged. Missing `MONGO_URI` stops the API from starting a database connection and prints setup steps.

`npm test` in `expiryeaze-react` checks that the home page heading renders. There is no API test suite yet.

Other limits:

- Expiry emails need `EMAIL_USER` and `EMAIL_PASS`. Without them, the 12-hour job still writes in-app notifications and logs the email failure.
- Payments need Razorpay keys on the server and `REACT_APP_RAZORPAY_KEY_ID` on the client.
- The recipe helper needs `GEMINI_API_KEY`.
- CORS is open to every origin, which is fine for local development.
- `server/delOrders.js` and `server/delOrders2.js` delete every order. They exit unless `CONFIRM_DELETE_ORDERS=yes` is set. Do not run them against a database you need to keep.

## AI development experience (Code0)

This section is required by the assessment. Replace each note with what you actually did in the [Code0](https://marketplace.visualstudio.com/items?itemName=frigga.code0) extension. Keep only work you can explain line by line. Do not leave these placeholders in the GitHub submission.

For each task, write three short parts: how Code0 helped, what you checked yourself, and the result.

### 1. Project structure and API map

- **How Code0 helped:**
- **What I verified:** Routes in `server/server.js` and the pages in `expiryeaze-react/src/App.jsx`.
- **Outcome:**

### 2. Auth and validation

- **How Code0 helped:**
- **What I verified:** Register and login in `server/controllers/authController.js`, and the rules on `server/models/User.js`.
- **Outcome:**

### 3. Product, cart, and order flow

- **How Code0 helped:**
- **What I verified:** A product saved in MongoDB, then a cart item and an order through the UI.
- **Outcome:**

### 4. Environment setup and database connection

- **How Code0 helped:**
- **What I verified:** `server/.env` against `server/.env.example`, and a successful MongoDB log from `server/config/db.js`.
- **Outcome:**

### 5. Expiry alerts or a bug you fixed

- **How Code0 helped:**
- **What I verified:** `server/utils/expiryChecker.js` and the notification shown for that user.
- **Outcome:**

## Project layout

```text
server/
  server.js           App entry and route mounting
  config/db.js        MongoDB connection
  models/             User, Product, Cart, Order, and related schemas
  routes/             Express routers
  controllers/        Request handling
  middleware/         JWT auth
  utils/              Email and expiry job
  scripts/seedAdmin.js
expiryeaze-react/src/
  pages/              Screens
  contexts/           Auth, cart, products, orders
  lib/config.js       API base URL
admin-dashboard/src/  Admin screens
```
