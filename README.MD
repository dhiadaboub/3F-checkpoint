# Silver Accessories E-Commerce Platform

## Project Overview
A modern and professional full-stack e-commerce web application for selling silver accessories online.

The platform provides:
- Secure authentication
- Product management
- Shopping cart
- Online orders
- Admin dashboard
- Responsive modern UI

---

# Tech Stack

## Frontend
- Next.js
- React
- TypeScript
- Tailwind CSS
- Framer Motion

## Backend
- Next.js API Routes
- MongoDB
- Mongoose

## Authentication
- NextAuth.js / JWT

## Deployment
- Vercel
- MongoDB Atlas
- Cloudinary

---

# Features

## User Features
- Register & Login
- Browse products
- Product details page
- Categories & filters
- Shopping cart
- Wishlist
- Checkout system
- Order history
- Responsive design
- Dark mode

---

## Admin Features
- Dashboard
- Manage products
- Manage orders
- Upload images
- Statistics
- Manage users

---

# Project Structure

```bash
src/
│
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   └── register/
│   │
│   ├── admin/
│   │   ├── dashboard/
│   │   ├── products/
│   │   └── orders/
│   │
│   ├── products/
│   │   ├── page.tsx
│   │   └── [id]/
│   │       └── page.tsx
│   │
│   ├── cart/
│   ├── checkout/
│   ├── profile/
│   ├── api/
│   ├── layout.tsx
│   └── page.tsx
│
├── components/
│   ├── ui/
│   ├── navbar/
│   ├── footer/
│   ├── product/
│   ├── cart/
│   └── dashboard/
│
├── lib/
│   ├── mongodb.ts
│   ├── auth.ts
│   └── utils.ts
│
├── models/
│   ├── User.ts
│   ├── Product.ts
│   └── Order.ts
│
├── actions/
│   ├── product.actions.ts
│   ├── order.actions.ts
│   └── user.actions.ts
│
├── services/
│   ├── cloudinary.ts
│   └── payment.ts
│
├── hooks/
│
├── store/
│
├── types/
│
└── middleware.ts
```

---

# Database Models

## User Model

```js
{
  name,
  email,
  password,
  role
}
```

## Product Model

```js
{
  title,
  description,
  price,
  images,
  category,
  stock,
  featured,
  reviews
}
```

## Order Model

```js
{
  userId,
  products,
  total,
  status,
  address
}
```

---

# Installation

```bash
git clone <repository-url>

cd project-name

npm install
```

---

# Environment Variables

Create a `.env.local` file:

```env
MONGODB_URI=

NEXTAUTH_SECRET=

CLOUDINARY_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

STRIPE_SECRET_KEY=
```

---

# Run Development Server

```bash
npm run dev
```

---

# Future Improvements
- AI product recommendations
- Multi-language support
- Real-time notifications
- Product reviews and ratings
- Advanced analytics
- Mobile application

---

# Deployment

## Frontend
Vercel

## Database
MongoDB Atlas

## Media Storage
Cloudinary

---

# Author

Developed by Dhia Eddine Daaboub

Full Stack JavaScript Developer Student