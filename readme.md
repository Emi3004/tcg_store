# ⚡ PokéStore TCG — Catalog, Inventory & Sales Management

**PokéStore TCG** is a full-stack web application designed for managing a Pokémon Trading Card Game (TCG) store. It allows customers to browse and filter products in real time while providing administrators with role-protected tools to manage inventory, track stock levels, and record sales transactions.

---

## 🚀 Key Features

* **Interactive Product Catalog:** Browse single cards, booster packs, boxes, and accessories with dynamic filtering by name, category, rarity, and maximum price.
* **Role-Based Authentication & Security:**
  * User registration with email verification via Nodemailer (Gmail SMTP) and anti-scanner confirmation flow.
  * Password recovery via time-limited reset tokens.
  * Cryptographically signed `HttpOnly` session cookies (`HMAC-SHA256`) and `scrypt` password hashing.
  * Strict role separation (`cliente` vs. `admin`) protecting inventory and sales endpoints.
* **Inventory Management (Admin):** Full CRUD operations (create, read, update, and delete products) with stock monitoring.
* **Sales & Point-of-Sale System (Admin):** Multi-item cart checkout that validates available stock, automatically deducts inventory quantities, and logs detailed sales history.

---

## 🛠️ Tech Stack

* **Backend:** Node.js, Express 5
* **Database:** MongoDB with Mongoose ODM
* **Frontend:** Vanilla HTML5, CSS3, and JavaScript (ES6+)
* **Authentication & Email:** Node `crypto` module, `HttpOnly` cookies, Nodemailer

---

## 📁 Project Structure

```text
tcg_store/
├── Config/
│   └── db.js                 # MongoDB connection setup
├── Controllers/
│   ├── productoController.js # Product filtering and CRUD logic
│   └── ventaController.js    # Sales processing and stock deduction
├── middleware/
│   └── auth.js               # Session signing, verification, and admin guard
├── models/
│   ├── Producto.js           # Product schema (name, category, rarity, price, stock, image)
│   ├── Usuario.js            # User schema (credentials, roles, verification/reset tokens)
│   └── Venta.js              # Sale schema (line items, subtotals, total, date)
├── public/
│   ├── img/                  # Static product images
│   ├── js/app.js             # Frontend SPA tabs, API calls, and cart logic
│   ├── index.html            # Main UI layout
│   └── styles.css            # Application styling
├── routes/
│   ├── authRoutes.js         # Registration, login, email verification & password reset
│   ├── productoRoutes.js     # Public catalog & admin product endpoints
│   └── ventaRoutes.js        # Sales history & checkout endpoints
├── utils/
│   └── mailer.js             # Email templates and Nodemailer transporter
├── .gitignore
├── package.json
└── server.js                 # Express server entry point