# 🦙 Llama Premium Subscription — Stripe Checkout Demo

A minimal end-to-end implementation of a **monthly subscription flow** using **Stripe Checkout**, built for Llama Inc.’s travel-planning assistant.

This project demonstrates how a small team can quickly launch a **$10/month premium plan** with minimal engineering overhead using hosted payments.

---

## 🚀 Overview

Llama Inc. offers an AI-powered travel planning assistant. This project enables:

* Users to **upgrade to premium**
* Secure payments via **Stripe Checkout**
* Subscription lifecycle handling via **webhooks**

👉 Built as a **minimal viable monetization system** for early-stage startups.

---

## 🧩 Architecture

```
User (Browser)
   ↓
Frontend (index.html)
   ↓
Backend (Node.js / Express)
   ↓
Stripe Checkout Session
   ↓
Stripe Hosted Payment Page
   ↓
Webhook → Backend
   ↓
Update User Access (Premium)
```

---

## ⚙️ Tech Stack

* **Frontend:** HTML + JavaScript
* **Backend:** Node.js + Express
* **Payments:** Stripe Checkout
* **Environment:** dotenv
* **Local Testing:** Stripe CLI

---

## 📦 Features

* ✅ Hosted checkout (no custom payment UI)
* ✅ Monthly subscription billing
* ✅ Secure backend session creation
* ✅ Webhook handling for:

  * `checkout.session.completed`
  * `customer.subscription.deleted`
* ✅ Local end-to-end testing

---

## 🛠️ Setup Instructions

### 1. Clone Repository

```bash
git clone https://github.com/your-username/llama-stripe-demo.git
cd llama-stripe-demo
```

---

### 2. Install Dependencies

```bash
npm install
```

---

### 3. Configure Environment Variables

Create `.env` file:

```env
STRIPE_SECRET_KEY=sk_test_XXXX
STRIPE_PRICE_ID=price_XXXX
STRIPE_WEBHOOK_SECRET=whsec_XXXX
```

👉 Use **test mode keys** from Stripe Dashboard

---

### 4. Run Backend Server

```bash
node server.js
```

Expected:

```
Server running on port 4242
```

---

### 5. Run Frontend

```bash
npx http-server -p 8080
```

Open:

```
http://localhost:8080
```

---

### 6. Start Webhook Listener

```bash
stripe listen --forward-to localhost:4242/webhook
```

---

## 💳 Test the Flow

1. Open frontend
2. Click **Upgrade**
3. Complete payment using test card:

```
4242 4242 4242 4242
```

4. Observe:

* Redirect to Stripe Checkout
* Successful payment
* Webhook event triggered

---

## 🔄 Key Backend Endpoint

### Create Checkout Session

```js
POST /create-checkout-session
```

Creates a Stripe session with:

```js
mode: 'subscription'
line_items: [{ price: STRIPE_PRICE_ID, quantity: 1 }]
```

---

## 📡 Webhook Events

Handled in `/webhook`:

* `checkout.session.completed` → Grant premium access
* `customer.subscription.deleted` → Revoke access

---

## ⚠️ Common Issues & Learnings

### 1. Wrong Price ID

Using incorrect or placeholder price IDs causes runtime failures:

```
No such price: 'REPLACE_WITH_PRICE_ID'
```

👉 Always verify test vs live mode consistency

---

### 2. Frontend Redirect Errors

Malformed backend response may redirect user to:

```
/undefined
```

👉 Ensure session URL is returned correctly

---

### 3. CORS Issues

Frontend ↔ backend mismatch leads to:

```
Failed to fetch
```

👉 Enable CORS in backend

---

### 4. Multi-Service Dependency

System requires:

* Backend running (port 4242)
* Frontend running (port 8080)
* Stripe CLI (webhooks)

👉 If one fails → flow breaks silently

---

## 🔍 Key Product Insights

* Stripe enables **fast monetization with minimal UI work**
* Biggest friction:

  * Product vs Price confusion
  * Runtime-only errors
  * Multi-tool debugging
* Webhooks are **critical but non-obvious initially**

---

## 📈 Future Improvements

* Add Stripe Customer Portal for subscription management
* Implement analytics (conversion tracking)
* Improve error handling UX
* Move from hosted checkout → Stripe Elements (if needed)

---

## 🧪 Validation Approach

* Tested full flow in Stripe Sandbox
* Simulated:

  * Successful payments
  * Failed payments
* Verified webhook delivery and subscription lifecycle

---

## 🤖 Tools Used

* Stripe Docs & Dashboard
* Node.js / Express
* Stripe CLI
* ChatGPT (used for debugging + structuring; validated against Stripe docs)

---

## 📌 Why This Project

This project demonstrates:

* Real-world payment integration
* End-to-end system thinking
* Ability to debug and ship quickly
* Product + engineering alignment

---

# ⭐ Final Note

This is a **minimal but production-relevant implementation** designed to reflect how a small startup like Llama Inc. would ship subscriptions quickly and iterate.
