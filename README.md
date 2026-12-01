# EverythingGadget API

![EverythingGadget](https://res.cloudinary.com/dhqv8cxqz/image/upload/v1663888596/q0y7ghveufs50nyhznpe.png)

**REST API for an electronics e-commerce store: product catalogue with rich querying, auth, saved products, reviews, a blog, Paystack checkout and an AdminJS back-office.**

![Node.js](https://img.shields.io/badge/Node.js-339933?logo=node.js&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?logo=express&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white) ![Paystack](https://img.shields.io/badge/Paystack-00C3F7) ![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?logo=cloudinary&logoColor=white)

📘 **[API documentation (Postman)](https://documenter.getpostman.com/view/24186009/2s93CHtuRV)** · Hosted API: currently offline (the Railway deployment was retired)

## Features

- **Product catalogue**: filtering (including `gt/gte/lt/lte` operators), search, sorting, field selection and pagination through a reusable `APIFeatures` class. Also includes featured-products and aggregated product-stats endpoints
- **Auth**: signup and login with JWT, password update, and forgot/reset-password emails (Pug templates via Nodemailer/SendGrid)
- **Users**: profile management and saved (wishlist) products
- **Reviews and blog**: product reviews, plus a blog whose write operations are admin-only
- **Orders and checkout**: payment initialisation through **Paystack**
- **Media**: image uploads to **Cloudinary** (Multer + streamifier)
- **Admin panel**: **AdminJS** dashboard for users, products and blog posts (rich-text editor)
- **Security**: Helmet, rate limiting on login, Mongo-injection sanitisation, XSS cleaning, HPP, a 20 KB body limit, compression and CORS
- **Errors**: a central error controller with an operational `Problem` error type

## API at a glance

| Resource | Base path | Highlights |
| --- | --- | --- |
| Products | `/api/v1/products` | CRUD, `/featured`, `/product-stats` |
| Users | `/api/v1/users` | `/signup`, `/login`, `/forgotPassword`, `/resetPassword/:token`, `/profile`, `/saved/products` |
| Orders | `/api/v1/orders` · `/api/v1/users/checkout` | Paystack checkout |
| Reviews | `/api/v1/reviews` | per-product reviews |
| Blogs | `/api/v1/blogs` | admin-only create, update and delete |

![API documentation](./docs/screenshots/api-docs.png)

## Running locally

```bash
git clone https://github.com/prosper20/everything-gadget.git
cd everything-gadget
npm install
npm run dev        # or: npm run prod
```

### Environment variables

| Variable | Purpose |
| --- | --- |
| `PORT`, `NODE_ENV` | server port and mode |
| `MONGO_URI`, `MONGO_USER`, `MONGO_PASS`, `MONGO_DB` | MongoDB connection |
| `JWT_SECRET`, `JWT_EXPIRES_IN`, `JWT_COOKIE_EXPIRES_IN` | auth tokens |
| `CLOUD_NAME`, `CLOUD_API_KEY`, `CLOUD_API_SEC` | Cloudinary uploads |
| `PAYSTACK_SK` | Paystack secret key |
| `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_USERNAME`, `EMAIL_PASSWORD`, `EMAIL_FROM` | dev SMTP |
| `SENDGRID_USERNAME`, `SENDGRID_PASSWORD` | production email |

## Project structure

```
app.js            # Express app, security middleware, AdminJS mount
server.js         # DB connection and bootstrap
routes/           # product, user, order, review, blog routers
contorllers/      # route handlers and a generic handlerFactory
models/           # Mongoose schemas
utils/            # APIFeatures, catchAsync, email, Problem
public/emails/    # Pug email templates
```

## Author

**Bobson Prosper Paebi** · [GitHub](https://github.com/prosper20) · [LinkedIn](https://www.linkedin.com/in/bobson-prosper-paebi)
