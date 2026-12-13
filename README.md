# ExpiryEaze

ExpiryEaze is a MERN marketplace for near-expiry groceries and medicines. Vendors list products that are still usable but close to their expiry date. Customers browse those listings, add them to a cart, and place an order. Medicine vendors must submit a verification form before selling medicines, and products marked as prescription-only are held until a prescription is uploaded for review.

The repository is three applications that share one API and one MongoDB database:

| App | Folder | Role |
| --- | --- | --- |
| Customer and vendor site | `expiryeaze-react` | Browse, buy, sell, cart, checkout, reviews, recipes |
| Admin site | `admin-dashboard` | Stats, pharmacy verification, prescriptions, order status |
| API | `server` | Express routes, Mongoose models, email, payments |

## Live demo

- Customer and vendor app: https://expiryeazefrontend.onrender.com/
- Admin app: https://expiryeaze-admin.onrender.com/

The deployed customer app calls `https://expiryeaze-backend.onrender.com/api/v1` unless `REACT_APP_API_URL` is set. The first request to a Render service can take a minute while the service wakes up.

## Features

### Customers

- Sign up and log in as a user. Passwords must be at least 8 characters and include uppercase, lowercase, a number, and a special character (`@$!%*?&`). Names must be a first and last name.
- Browse grocery and medicine products returned by `GET /api/v1/products`.
- Add products to a cart stored in MongoDB for the logged-in user.
- Check out with address, city, Indian state, and a 6-digit postal code. Checkout validates those fields in the browser before placing the order.
- Pay with Razorpay (test mode). The server can create a Razorpay order and verify a payment signature.
- Upload a prescription for an order that contains a prescription-only product. Those orders are saved with status `Pending Prescription`.
- Read order history, vendor reviews, and in-app notifications.
- Reset a password with an email OTP.
- Open **My Items** and ask for a short recipe from the ingredients of purchased products. The API uses Google Gemini and attaches a YouTube search result.

### Vendors

- Sign up with the vendor role and choose groceries or medicines.
- Medicine vendors submit a pharmacy verification form (`POST /api/v1/vendors/verify`). The medicines dashboard stays closed until `isMedicineVerified` is true. An admin approves or rejects the application. The product API itself does not check that flag.
- Create, edit, and delete their own products. Creating a product requires a login, rejects an expiry date in the past, and stores the product under the logged-in vendor.
- A product stores name, ingredients, net weight, price, optional discounted price, category, stock, expiry date, images, an expiry photo, and a prescription flag.
- Product and expiry photos are read in the browser and saved as data URLs on the product document.
- The add-product page includes a barcode scanner (`html5-qrcode`). See limitations: that lookup route is not mounted.
- See in-app and email alerts when one of their products expires within 30 days.

### Admin

- Log in with a user whose role is `admin`. Other roles are rejected by the admin app.
- View counts for users, vendors, products, orders, revenue, pending verifications, orders by status, and products by category.
- Approve or reject medicine-vendor applications.
- Review pending prescriptions.
- Update order status (`Pending`, `Pending Prescription`, `In Progress`, `Shipped`, `Delivered`, `Cancelled`).

Create the first admin locally with `server/scripts/seedAdmin.js` after `ADMIN_EMAIL` and `ADMIN_PASSWORD` are set.

### Background job

On startup, and again every 12 hours, `server/utils/expiryChecker.js` loads products whose expiry date is between now and 30 days ahead. For each one it creates an in-app notification and sends email to the vendor and to customers who previously ordered that product. Email uses Nodemailer (`EMAIL_USER`, `EMAIL_PASS`). There is no SMS sender.

## Technologies

- **MongoDB** and **Mongoose** for users, products, carts, orders, reviews, prescriptions, notifications, waitlist entries, and medicine verifications
- **Express.js** and **Node.js** for the HTTP API
- **React.js** for both frontends (Create React App for the customer app, Vite for the admin app)
- **React Router** for pages
- **Bootstrap** for layout
- **JWT** (`jsonwebtoken`) and **bcryptjs** for login
- **Razorpay** for payments
- **Multer** for prescription file uploads, served from `server/uploads`
- **Nodemailer** for order, OTP, and expiry email
- **Google Gemini** (`@google/genai`) and **yt-search** for the recipe helper
- **Chart.js** on the admin dashboard

The project is JavaScript. It does not use TypeScript.

## Architecture

```text
expiryeaze-react  ──┐
                    ├── HTTP ──►  server (Express, port 5001)  ──►  MongoDB
admin-dashboard  ───┘                      │
                                           ├── JWT auth middleware
                                           ├── controllers and Mongoose models
                                           ├── Razorpay
                                           ├── Nodemailer
                                           └── expiry check every 12 hours
```

Customer API calls go to `/api/v1/...`. Razorpay calls go to `/api/payment/order` and `/api/payment/verify`, which are mounted outside `/api/v1`.

```mermaid
sequenceDiagram
    participant Vendor
    participant Customer
    participant Admin
    participant API as Express API
    participant DB as MongoDB

    Vendor->>API: Register, then POST /api/v1/products
    API->>DB: Save product with expiry date and vendor id

    Customer->>API: GET /api/v1/products
    Customer->>API: POST /api/v1/cart
    Customer->>API: POST /api/payment/order
    Customer->>API: POST /api/v1/orders
    API->>DB: Save order (Pending, or Pending Prescription)

    opt Prescription required
        Customer->>API: POST /api/v1/prescriptions
        Admin->>API: PUT /api/v1/prescriptions/:id/status
    end

    Admin->>API: PUT /api/v1/admin/orders/:id/status

    loop Every 12 hours
        API->>DB: Products expiring within 30 days
        API->>Vendor: Email and in-app notification
        API->>Customer: Email and in-app notification if they ordered that product
    end
```

### API routes

| Prefix | What it covers |
| --- | --- |
| `POST /api/v1/auth/register`, `POST /api/v1/auth/login`, `GET /api/v1/auth/me` | Register, login, current user |
| `POST /api/v1/auth/forgotpassword`, `POST /api/v1/auth/resetpassword` | Email OTP reset |
| `POST /api/v1/auth/waitlist`, `GET /api/v1/auth/waitlist/check` | Waitlist |
| `GET/POST /api/v1/products`, `GET/PUT/DELETE /api/v1/products/:id`, `GET /api/v1/products/vendor` | Product catalog and vendor inventory |
| `GET/POST/PUT/DELETE /api/v1/cart` | Logged-in user's cart |
| `POST /api/v1/orders`, `GET /api/v1/orders` | Place an order, list orders for a `userId` query |
| `GET/PUT /api/v1/vendors/profile`, `GET /api/v1/vendors/all-with-products`, `POST /api/v1/vendors/verify` | Vendor profile and medicine verification |
| `POST /api/v1/reviews`, `GET /api/v1/reviews/vendor/:vendorId` | Vendor reviews |
| `POST /api/v1/prescriptions`, `GET /api/v1/prescriptions/my-prescriptions`, `PUT /api/v1/prescriptions/:id/status` | Prescription upload and review |
| `GET /api/v1/notifications`, `PUT /api/v1/notifications/:id/read` | In-app notifications |
| `POST /api/v1/recipes/generate`, `POST /api/v1/recipes/chat` | Gemini recipe and chef chat |
| `GET /api/v1/admin/stats`, medicine-verification approve/reject, `GET/PUT /api/v1/admin/orders` | Admin only |
| `POST /api/payment/order`, `POST /api/payment/verify` | Razorpay |

Admin routes use `authMiddleware` and `adminRoleMiddleware`. Cart, product create/update/delete, notifications, and prescription upload require a `Bearer` token. `GET /api` returns a plain text health check.

### Data stored in MongoDB

`User`, `Product`, `Cart`, `Order`, `Review`, `Prescription`, `Notification`, `Waitlist`, `MedicineVerification`.

### Customer routes

`/`, `/signup`, `/login`, `/forgot-password`, `/user-dashboard`, `/vendor-dashboard`, `/add-product`, `/my-items`, `/cart`, `/checkout`, `/checkout-success`, `/order-history`, `/medicine-vendor-verification`, `/medicines`, plus terms and privacy pages.

### Admin routes

`/login`, `/` (dashboard), `/orders`.

## Setup

### Prerequisites

- Node.js 18 or newer
- npm
- A MongoDB database (Atlas connection string or a local MongoDB URI)

### Install

From the repository root, install each app. There is no root `package.json`.

```bash
cd server
npm install

cd ../expiryeaze-react
npm install

cd ../admin-dashboard
npm install
```

### Environment variables

Create `server/.env`:

```env
MONGO_URI=
JWT_SECRET=
PORT=5001
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
EMAIL_USER=
EMAIL_PASS=
GEMINI_API_KEY=
ADMIN_EMAIL=
ADMIN_PASSWORD=
```

`EMAIL_USER` and `EMAIL_PASS` are the Nodemailer account (Gmail app passwords are the usual choice). The seed script hashes `ADMIN_PASSWORD` and inserts a user with role `admin`. Login checks that hash with bcrypt. The password pattern (uppercase, lowercase, number, special character) is enforced only in `register`, not in `login` or the seed script.

Create `expiryeaze-react/.env` when you want the customer app to use your local API. If this file is missing, the app calls the deployed API.

```env
REACT_APP_API_URL=http://localhost:5001/api/v1
```

Create `admin-dashboard/.env`:

```env
VITE_API_URL=http://localhost:5001/api/v1
```

If `VITE_API_URL` is missing, the admin app defaults to `http://localhost:5001/api/v1`.

Do not commit `.env` files. They are listed in `.gitignore`.

### Seed an admin user

From the `server` folder, after `MONGO_URI`, `ADMIN_EMAIL`, and `ADMIN_PASSWORD` are set:

```bash
node scripts/seedAdmin.js
```

The script exits if that email already exists.

## Run the application

Use three terminals.

**API** (http://localhost:5001):

```bash
cd server
npm run dev
```

`npm start` runs `node server.js` without auto-reload. `npm run dev` uses nodemon.

**Customer and vendor app** (http://localhost:3001):

```bash
cd expiryeaze-react
npm start
```

The start script sets port 3001. Create React App's default port 3000 is not what this app uses.

**Admin app** (http://localhost:5173):

```bash
cd admin-dashboard
npm run dev
```

Then open the customer app, sign up as a user or vendor, and open the admin app with the seeded admin account.

## Screenshots and demonstration

Live apps:

- https://expiryeazefrontend.onrender.com/
- https://expiryeaze-admin.onrender.com/

Add screenshots or a short video here before submission. Suggested shots: home, vendor add-product, cart and checkout, customer order history, admin dashboard.

<!--
![Home](docs/screenshots/home.png)
![Add product](docs/screenshots/add-product.png)
![Checkout](docs/screenshots/checkout.png)
![Admin](docs/screenshots/admin.png)
-->

## Testing

The only automated test file is `expiryeaze-react/src/App.test.jsx`. It is the Create React App starter: it renders `App` and looks for the text "learn react". This project does not render that text, and the test does not cover signup, products, cart, checkout, or the API.

These are the manual checks for the main workflows, against a running API and database.

| Workflow | What to confirm |
| --- | --- |
| Register | `POST /api/v1/auth/register` returns 201 for a valid user or vendor, and 400 for a weak password, a one-word name, or a duplicate email |
| Login | `POST /api/v1/auth/login` returns a JWT. Wrong password returns 400. Admin app rejects a non-admin token |
| Vendor product | Logged-in vendor can create a product. A past expiry date returns 400. A missing token returns 401 |
| Cart | Add, update quantity, and remove items. Cart requests without `Authorization: Bearer` return 401 |
| Checkout | Empty address, a non-letter city, or a postal code that is not 6 digits stays on the form. A valid form creates an order |
| Prescription item | An order containing `requiresPrescription: true` is stored as `Pending Prescription` |
| Admin | Stats load, a pending medicine verification can be approved or rejected, and an order status can be changed |
| Expiry job | With a product expiring within 30 days, the server log shows the scan on startup. Email only sends when `EMAIL_USER` and `EMAIL_PASS` are valid |
| Recipe | `POST /api/v1/recipes/generate` with an `ingredients` array returns a recipe only when `GEMINI_API_KEY` is valid |

API errors from controllers are JSON `{ success: false, error: "..." }` with 400, 401, 403, or 500. Mongoose validation failures on register return the first schema message.

## Known limitations

- The customer checkout component creates a Razorpay order, then treats the Razorpay success callback as paid without calling `POST /api/payment/verify`. The verify route exists in `server/controllers/paymentController.js` and checks the signature when it is called.
- Placing an order (`POST /api/v1/orders`) does not require a JWT. The handler reads `userId` from the body. Listing orders uses a `userId` query string the same way.
- Stock is stored on the product and checked only as a field the vendor sets. Placing an order does not subtract stock.
- Checkout totals use `product.price`. `discountedPrice` is stored on the product and shown in the medicines dashboard, and it is not the amount sent to Razorpay or saved on the order.
- `exports.getProductByBarcode` exists in `server/controllers/productController.js`, and the add-product page calls `GET /api/v1/products/barcode/:barcode`, but `server/routes/productRoutes.js` does not register that route. The `Product` schema also has no `barcode` field, so a barcode sent on create is not stored.
- `expiryeaze-react/src/utils/receiptParser.js` can parse expiry text from a string. No page imports it. Expiry photos are saved as images only. The vendor types the expiry date.
- The expiry job inserts a new notification and sends email on every run. It does not remember that it already warned someone about that product, so the same product can be emailed again 12 hours later.
- Recipe generation falls back to a placeholder Gemini key when `GEMINI_API_KEY` is unset, and the request then fails at Google. YouTube lookup depends on `yt-search`.
- Product images are base64 data URLs inside the MongoDB document, not files in object storage.
- `cors()` is open to every origin.
- There is no shared Express error-handling middleware. Each controller has its own `try/catch`.
- `server/delOrders.js` and `server/delOrders2.js` are one-off scripts. They are not part of the running app. Do not run them against a database you need to keep.
- The customer config object lists `/auth/signup`, `/auth/logout`, and `/auth/verify`. The running auth client calls `/auth/register` and `/auth/login`. Logout is handled in the browser by clearing the token.

## Security Notes

These gaps were found by reading the routes and controllers. No application code was changed.

- `POST /api/v1/orders` and `GET /api/v1/orders` do not use `authMiddleware`. `placeOrder` reads `userId` from the body. `getOrders` reads `userId` from the query string. A caller can name any user id.
- `POST /api/payment/order` does not use `authMiddleware`. `createOrder` in `server/controllers/paymentController.js` only checks that `amount` is greater than 0.
- `RazorpayPayment.jsx` does not call `POST /api/payment/verify`. The handler marks the Razorpay popup result as successful. `verifyPayment` on the server does check the HMAC signature when that route is called.
- `PUT /api/v1/prescriptions/:id/status` requires a Bearer token, then updates the status with no admin check. `authMiddleware` sets `req.user` to `{ id }` only, so `req.user.role` is never set from the token.
- `server/controllers/orderController.js` still applies its own checks after the body is accepted: maximum quantity 50 per product, daily order total of ₹5000, and a vendor cannot buy their own product. Address checks (required address, letters-only city, 6-digit postal code) run in `Checkout.jsx` before the request is sent.

Suggested fix, not implemented: put `authMiddleware` on the order routes and on payment order creation, take the user id from the token, and send Razorpay's `razorpay_order_id`, `razorpay_payment_id`, and `razorpay_signature` to `POST /api/payment/verify` before saving the order. Restrict prescription status updates to `role === "admin"`.

## AI development experience (CodeZero)

CodeZero is the Code0 VS Code extension from Frigga Labs: https://marketplace.visualstudio.com/items?itemName=frigga.code0

It was used to trace this repository, review auth and payments, and draft notes. Each finding below was checked in the files named. No application code was changed from those sessions.

### Activity 1: Understanding order flow

- **Task:** Trace an order from the React checkout page to the Express API and MongoDB.
- **How it helped:** It pointed to `expiryeaze-react/src/pages/Checkout.jsx`, `server/routes/orderRoutes.js`, `server/controllers/orderController.js`, and `server/models/Order.js`.
- **What I verified:** The checkout function, the order route, the controller, and the Mongoose schema.
- **Outcome:** `Checkout.jsx` validates the address, then opens Razorpay. Only after that handler returns success does it call `POST /api/v1/orders`. `orderController.js` enforces a maximum quantity of 50 per product, a daily total of ₹5000, and blocks a vendor from buying their own product. `orderRoutes.js` does not use `authMiddleware`.

### Activity 2: Backend architecture analysis

- **Task:** Review the backend routes, database models, and expiry-checking process.
- **How it helped:** It identified the route groups mounted in `server/server.js`, the model relationships, and the files that send expiry notifications and email.
- **What I verified:** `server/server.js`, `server/utils/expiryChecker.js`, and `server/utils/sendEmail.js`.
- **Outcome:** The API is mounted under `/api/v1` (payments under `/api/payment`). Products, orders, notifications, and users are separate Mongoose models. On startup and every 12 hours, `checkExpiries` loads products expiring within 30 days, writes `Notification` documents, and sends email through Nodemailer.

### Activity 3: Security review

- **Task:** Review authentication, payment handling, and order-related APIs.
- **How it helped:** It highlighted missing authentication on order creation and on Razorpay order creation.
- **What I verified:** `server/middleware/authMiddleware.js`, `server/controllers/paymentController.js`, `expiryeaze-react/src/components/RazorpayPayment.jsx`, `server/routes/orderRoutes.js`, and `server/controllers/orderController.js`.
- **Outcome:** Order routes do not require a JWT, and `POST /api/payment/order` does not either. The React payment handler does not call the verify route. Those gaps are written in Security Notes. No application code was changed.

### Activity 4: README improvement

- **Task:** Add a Security Notes section to this README from the review.
- **How it helped:** It turned the review into short documentation: what is missing, which file, and what a fix would be.
- **What I verified:** The diff only touched `README.md`. The notes match the routes and the payment component.
- **Outcome:** Security Notes now records the missing JWT checks, the skipped payment verify call, and the suggested fix. Application behaviour is unchanged.

### Activity 5: Manual testing checklist

- **Task:** Prepare manual test cases for the main features.
- **How it helped:** It listed steps and expected results for authentication, products, cart, checkout, vendor operations, and input validation.
- **What I verified:** The frontend pages and backend routes named in those cases, plus `expiryeaze-react/src/App.test.jsx`.
- **Outcome:** The Testing section is the manual checklist. `App.test.jsx` is the Create React App starter looking for "learn react". It does not cover signup, cart, checkout, or the API.

## Project layout

```text
expiryeaze-react/
  src/pages/          screens (home, auth, dashboards, cart, checkout, add product)
  src/components/     header, cart payment, reviews, prescription upload, image upload
  src/contexts/       auth, cart, products, orders
  src/lib/config.js   API base URL
server/
  server.js           Express app and route mounting
  config/db.js        MongoDB connection
  routes/             auth, products, cart, orders, vendors, reviews, prescriptions, payments, recipes, admin, notifications
  controllers/
  models/
  middleware/authMiddleware.js
  utils/expiryChecker.js
  utils/sendEmail.js
  scripts/seedAdmin.js
admin-dashboard/
  src/pages/          login, stats dashboard, orders
  src/lib/config.js   VITE_API_URL
```
