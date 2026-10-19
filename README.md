# 🍕 Pizza Pete — Microservices Pizza Ordering Platform

Pizza Pete is a pizza ordering platform built with a **microservices architecture**:
a React front-end, an API gateway, a custom service-discovery server and seven
Node.js / Express services, each with its own MongoDB database.

> Team project.

▶️ **[Watch the demo video (1 min)](docs/demo.mp4)**: sign-up, login, catalogue search and filters,
access control, and the admin adding, editing and deleting a product.

| Product catalogue | Admin — product management |
|---|---|
| ![Catalogue](docs/screenshots/catalogue.jpg) | ![Admin products](docs/screenshots/admin-produits.jpg) |

| Login | Admin — add a product |
|---|---|
| ![Login](docs/screenshots/connexion.jpg) | ![Add product](docs/screenshots/admin-ajout.jpg) |

## Features

**Customers**
- Sign up and log in (passwords hashed with bcrypt, JWT authentication)
- Profile page
- Pizza catalogue with search by name and filter by maximum price

**Administrators**
- Add, modify and delete products
- List and delete users
- Admin-only pages and routes (role-based access control on both front-end and back-end)

**Back-end services (REST APIs)**
- Inventory tracking, orders with status updates, payments and notifications

## Architecture

```
                       ┌──────────────────────┐
  React front-end ───▶ │  API Gateway  :8080  │ ──▶ asks the Discovery Server where each service runs
  (port 3000)          └──────────┬───────────┘
                                  │  /<service-name>/<path>
        ┌────────────┬────────────┼─────────────┬──────────────┬───────────────┐
        ▼            ▼            ▼             ▼              ▼               ▼
   user :5000   product :5020  order :5003  payment :5004  notification :5005  inventory :5008
        │            │            │             │              │               │
     MongoDB      MongoDB      MongoDB       MongoDB        MongoDB         MongoDB

  Discovery Server :4000 — every service registers itself (name, address, port) at startup.
```

The gateway reads the first segment of the URL to find the target service, looks it up
in the discovery server, then forwards the request (method, headers, body).

| Service | Port | Name in the gateway | Main routes |
|---|---|---|---|
| Discovery server | 4000 | — | `POST /register`, `GET /services` |
| API gateway | 8080 | — | `/{service-name}/...` |
| User | 5000 | `user` | `POST /api/users/register`, `POST /api/users/login`, `GET /api/users/profile`, `GET /api/users` *(admin)*, `DELETE /api/users/:id` *(admin)* |
| Product | 5020 | `product-service` | `GET /api/products/getProducts`, `POST /api/products/addProduct` *(admin)*, `PUT /api/products/updateProduct/:id` *(admin)*, `DELETE /api/products/deleteProduct/:id` *(admin)* |
| Order | 5003 | `order-service` | `POST /api/orders/place`, `GET /api/orders/:userId`, `PUT /api/orders/updateStatus` |
| Payment | 5004 | `payment-service` | `POST /api/payments/process`, `GET /api/payments/:paymentId` |
| Notification | 5005 | `notification-service` | `POST /api/notifications/send`, `GET /api/notifications/:userId` |
| Inventory | 5008 | `inventory-service` | `GET /api/inventory/all`, `POST /api/inventory/update`, `GET /api/inventory/check/:productId` |
| Cart | 5002 | — | `POST /api/cart/add`, `GET /api/cart`, `DELETE /api/cart/remove` *(see known limitations)* |

Example through the gateway: `POST http://localhost:8080/user/api/users/login`

## Tech stack

- **Back-end:** Node.js, Express, MongoDB / Mongoose, JWT, bcrypt, Axios
- **Front-end:** React 18, React Router, Bootstrap 5, Axios
- **Infrastructure:** custom service discovery, API gateway, Dockerfiles / Docker Compose, GitHub Actions

## Run locally

**Prerequisites:** Node.js 18+ and MongoDB running on `localhost:27017`.

1. Install the dependencies (root, shared middleware, each service and the front-end):
   ```bash
   npm install
   for d in Auth-Middleware discovery-server api-gateway user-service product-service \
            order-service payement-service notification-service frontend; do
     (cd $d && npm install)
   done
   ```
2. Start the discovery server **on port 4000** (the port the other services use):
   ```bash
   cd discovery-server && PORT=4000 node discovery-server.js
   ```
   On Windows PowerShell: `$env:PORT=4000; node discovery-server.js`
3. In separate terminals, start each service and the gateway with `node app.js`:
   `user-service`, `product-service`, `order-service`, `payement-service`,
   `notification-service`, `inventory-service`, `api-gateway`.
4. Start the front-end:
   ```bash
   cd frontend && npm start
   ```
5. Open http://localhost:3000/register, create an account, then log in.

**Admin account:** new accounts get the `user` role. To make an account admin, set its
`role` field to `"admin"` in the `users` collection of the `petepizza-users` database.

## Known limitations

- **Cart service:** it does not start yet (missing `express` / `auth-middleware` dependencies),
  it does not register with the discovery server, and the front-end has no cart page.
- **Ordering from the UI:** orders, payments and notifications are available through the
  API only; there are no front-end pages for them yet.
- **Docker Compose:** services call each other through `localhost`, which does not work
  between containers; running locally (above) is the supported way for now.
- **Security:** the order, payment, notification and inventory routes are not protected by JWT yet,
  and the JWT secret is hard-coded.

## License

ISC
