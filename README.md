# 🌾 CropDesk

<div align="center">

### Smart Agricultural Marketplace for Farmers & Dealers

Connect • Trade • Grow 

![React](https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge\&logo=react)
![Node.js](https://img.shields.io/badge/Backend-Node.js-339933?style=for-the-badge\&logo=node.js)
![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?style=for-the-badge\&logo=mongodb)
![Socket.IO](https://img.shields.io/badge/Realtime-Socket.IO-010101?style=for-the-badge\&logo=socket.io)
![JWT](https://img.shields.io/badge/Auth-JWT-black?style=for-the-badge\&logo=jsonwebtokens)

</div>

---

## 📖 Overview

**CropDesk** is a modern full-stack agricultural marketplace platform that connects **farmers** directly with **dealers**. Farmers can list their crops with detailed information, while dealers can explore products, apply smart filters, and communicate instantly through real-time chat.

The platform also includes:

* 🔐 Secure authentication system
* 🤖 AI-powered crop description generation
* 📍 Location-based crop discovery
* 💬 Real-time messaging using Socket.IO
* 📧 Email verification & password recovery
* 🎯 Personalized product recommendations

---

# ✨ Features

## 🔐 Authentication & User Management

✔ Register as **Farmer** or **Dealer**
✔ JWT-based secure authentication
✔ Email OTP verification
✔ Forgot & reset password flow
✔ Update profile & change password
✔ Secure protected routes

---

## 🌱 Crop Marketplace

### Farmers Can

* Add crop listings
* Upload crop images
* Edit & delete products
* Add:

  * Price
  * Quantity
  * Quality grade
  * Harvest date
  * Location details

### Dealers Can

* Browse crop listings
* Filter products by:

  * Category
  * Price
  * Quality
  * Search keyword
  * Location
* View crop details
* Contact farmers instantly

### Smart Features

* 📍 Radius-based nearby crop discovery
* 👀 Product view counter
* 🎯 Similar crop recommendations
* 🌐 Location-aware searching

---

## 🤖 AI Crop Description Generator

CropDesk uses **OpenRouter AI** to generate smart crop descriptions automatically.

### AI Flow

1. Farmer enters crop information
2. Frontend sends details to backend
3. Backend creates AI prompt
4. OpenRouter generates a description
5. Fallback description is generated if AI fails
6. Description is inserted automatically

### AI Inputs

* Crop title
* Category
* Quality
* Harvest date

---

## 💬 Real-Time Chat System

Built using **Socket.IO** for seamless buyer-seller communication.

### Features

✔ Real-time messaging
✔ Product-specific conversations
✔ Typing indicators
✔ Sent / Delivered / Seen status
✔ Edit messages
✔ Delete for self or everyone
✔ Favourite messages
✔ Hide chats per user

---

## 📧 Email System

The platform supports automated emails for:

* OTP verification
* Welcome emails
* Password reset
* Contact form messages

---

# 🛠 Tech Stack

## 🎨 Frontend

| Technology       | Purpose                 |
| ---------------- | ----------------------- |
| React            | UI Development          |
| Vite             | Fast Build Tool         |
| React Router     | Routing                 |
| Socket.IO Client | Real-time Communication |
| CSS              | Styling                 |

---

## ⚙ Backend

| Technology        | Purpose                   |
| ----------------- | ------------------------- |
| Node.js           | Runtime Environment       |
| Express.js        | Backend Framework         |
| MongoDB           | Database                  |
| Mongoose          | MongoDB ODM               |
| JWT               | Authentication            |
| bcryptjs          | Password Hashing          |
| Nodemailer        | Email Service             |
| Socket.IO         | Real-time Messaging       |
| OpenRouter AI API | AI Description Generation |

---

# 📂 Project Structure

```txt
cropdesk-main/
│
├── backend/
│   ├── config/
│   │   ├── db.js
│   │   └── mailer.js
│   │
│   ├── middleware/
│   │   └── auth.js
│   │
│   ├── models/
│   │   ├── User.js
│   │   ├── Product.js
│   │   └── Chat.js
│   │
│   ├── routes/
│   │   ├── aiRoutes.js
│   │   ├── authRoutes.js
│   │   ├── chatRoutes.js
│   │   ├── contactRoutes.js
│   │   └── productRoutes.js
│   │
│   ├── package.json
│   └── server.js
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── styles/
│   │   ├── App.jsx
│   │   ├── config.js
│   │   └── main.jsx
│   │
│   ├── package.json
│   └── vite.config.js
│
├── README.md
└── DEPLOYMENT.md
```

---

# 🚀 Backend Setup

## 1️⃣ Navigate to Backend

```bash
cd backend
```

## 2️⃣ Install Dependencies

```bash
npm install
```

## 3️⃣ Create `.env` File

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_gmail_app_password

FRONTEND_URL=http://localhost:5173
CORS_ORIGINS=http://localhost:5173

OPENROUTER_KEY=your_openrouter_api_key
OPENROUTER_MODEL=openrouter/auto
```

## 4️⃣ Start Backend Server

```bash
npm start
```

### Backend Runs At

```txt
http://localhost:5000
```

### Health Check Endpoint

```http
GET /api/health
```

---

# 💻 Frontend Setup

## 1️⃣ Navigate to Frontend

```bash
cd frontend
```

## 2️⃣ Install Dependencies

```bash
npm install
```

## 3️⃣ Create `.env` File

```env
VITE_API_URL=http://localhost:5000
```

## 4️⃣ Start Frontend

```bash
npm run dev
```

### Frontend Runs At

```txt
http://localhost:5173
```

---

# 🔑 Important Environment Variables

## Backend Variables

| Variable         | Description                      |
| ---------------- | -------------------------------- |
| PORT             | Backend server port              |
| MONGO_URI        | MongoDB connection string        |
| JWT_SECRET       | JWT signing secret               |
| EMAIL_USER       | Email address for sending emails |
| EMAIL_PASS       | Gmail app password               |
| FRONTEND_URL     | Frontend URL                     |
| CORS_ORIGINS     | Allowed frontend origins         |
| OPENROUTER_KEY   | OpenRouter API key               |
| OPENROUTER_MODEL | Preferred AI model               |

---

## Frontend Variables

| Variable     | Description          |
| ------------ | -------------------- |
| VITE_API_URL | Backend API base URL |

---

# 🔌 API Overview

## 🔐 Auth Routes

### Base Path

```txt
/api/auth
```

### Endpoints

```http
POST /register
POST /verify-otp
POST /resend-otp
POST /login
POST /forgot-password
POST /reset-password/:token
GET  /reset-password/:token/validate
GET  /me
PUT  /profile
PUT  /change-password
```

---

## 🌾 Product Routes

### Base Path

```txt
/api/products
```

### Endpoints

```http
GET    /
GET    /:id
GET    /:id/recommendations
POST   /
PUT    /:id
DELETE /:id
GET    /user/my-products
```

---

## 💬 Chat Routes

### Base Path

```txt
/api/chats
```

### Endpoints

```http
GET    /
POST   /
GET    /:chatId/messages
POST   /:chatId/messages
PATCH  /messages/:msgId
DELETE /messages/:msgId
DELETE /messages
PATCH  /messages/:msgId/favourite
DELETE /:chatId
```

---

## 🤖 AI Routes

### Base Path

```txt
/api/ai
```

### Endpoint

```http
POST /generate-description
```

This endpoint generates crop descriptions using **OpenRouter AI**.

If AI services fail or are unavailable, a fallback description is generated automatically.

---

## 📧 Contact Routes

### Base Path

```txt
/api/contact
```

### Endpoint

```http
POST /
```

Used for sending contact form emails to the configured admin email.

---

# 🧠 Database Models

## 👤 User Model

Stores:

* Role
* Name
* Email
* Password
* Profile Image
* Address
* Verification Status
* OTP Data
* Password Reset Token

---

## 🌱 Product Model

Stores:

* Title
* Description
* Category
* Price
* Quantity
* Unit
* Quality Grade
* Harvest Date
* Location
* Images
* Seller Information
* Product Status
* View Count

---

## 💬 Chat & Message Model

Stores:

* Participants
* Related Product
* Last Message
* Sender & Receiver
* Message Status
* Edited / Deleted / Favourite State

---

# 🌍 Deployment

## Recommended Hosting

| Service                   | Purpose          |
| ------------------------- | ---------------- |
| Render / Railway / Fly.io | Backend Hosting  |
| Vercel / Netlify          | Frontend Hosting |
| MongoDB Atlas             | Database         |

---

## Frontend Deployment Variable

```env
VITE_API_URL=https://your-backend-url.com
```

---

## Backend Deployment Variables

```env
FRONTEND_URL=https://your-frontend-url.com
CORS_ORIGINS=https://your-frontend-url.com
```

---

# ⚠ Important Notes

* Never commit real `.env` files to GitHub
* Use Gmail App Passwords instead of your real Gmail password
* Use Cloudinary or AWS S3 for production image storage
* Base64 image storage is suitable only for testing
* Keep `JWT_SECRET` strong and private
* Configure proper CORS origins before deployment

---

# 📌 Future Improvements

* 🌤 Weather integration for farmers
* 📊 Analytics dashboard
* 🛒 Order & payment system
* 📱 Mobile app version
* 🌍 Multi-language support
* ☁ Cloud image storage

---

# 🤝 Contributing

Contributions are welcome!

If you'd like to improve CropDesk:

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Push the branch
5. Open a Pull R
