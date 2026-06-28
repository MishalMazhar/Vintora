# Vintora
AI-Powered Fashion Rental &amp; Resale Platform for Pakistan

# Vintora — AI-Powered Fashion Rental & Resale Platform

> Final Year Project | Department of Software Engineering  
> International Islamic University Islamabad (IIUI) | 2026

[![MERN Stack](https://img.shields.io/badge/Stack-MERN-green?style=flat-square)](https://www.mongodb.com/)
[![AI](https://img.shields.io/badge/AI-CLIP%20%7C%20CatVTON-blue?style=flat-square)](https://arxiv.org/)
[![Status](https://img.shields.io/badge/Status-In%20Development-orange?style=flat-square)]()
[![University](https://img.shields.io/badge/University-IIUI-darkgreen?style=flat-square)]()

---

## What is Vintora?

**Vintora** is a web-based dual marketplace built specifically for the **Pakistani fashion community** that combines clothing rental, resale, and AI-powered styling — all in one platform.

Pakistan has no structured fashion rental platform. People rely on risky Facebook groups and WhatsApp threads to borrow expensive formal wear. Global platforms like HURR, Depop, and Rent the Runway don't support Pakistani culture, local logistics, or Eastern clothing categories like Lehenga, Sherwani, or lawn suits.

**Vintora fixes this.** It brings the technology of global platforms and applies it to local cultural needs — with AI features that no existing Pakistani platform has.

---

## Key Features

### AI Modules
| Feature | Technology | Description |
|---|---|---|
| **Virtual Try-On** | CatVTON (Diffusion Model) | Upload your photo and virtually wear any rental item before paying |
| **Virtual Search** | CLIP (OpenAI) + FAISS | Upload a photo of any outfit and find visually similar items in inventory |
| **AI Fashion Buddy** | LLM + Custom Styling Logic | Personal AI stylist that suggests full outfits based on occasion (Mehndi, Baraat, Eid, etc.) |
| **Smart Closet** | CLIP Embeddings | Digital wardrobe that organizes your clothes and mixes them with rental suggestions |

### Marketplace Features
- **Dual Marketplace** — Rent or buy/sell pre-loved clothing in one place
- **Booking Calendar** — Real-time availability with double-booking prevention
- **Admin Approval System** — Every listing manually reviewed before going live
- **Real-time Chat & Voice** — Secure in-app communication via Socket.io & WebRTC
- **Review & Rating System** — Verified rental reviews only
- **Role-Based Access Control** — Renter, Lender, and Admin roles with JWT security

---

## Tech Stack

### Frontend
- **React.js** — UI components and state management
- **Tailwind CSS** — Styling and responsive design
- **Socket.io Client** — Real-time messaging

### Backend
- **Node.js + Express.js** — REST API and business logic
- **MongoDB Atlas** — Database (Users, Items, Bookings, Reviews, Disputes)
- **JWT (JSON Web Tokens)** — Secure authentication and role management
- **Bcrypt** — Password hashing
- **Multer** — Image upload handling
- **Socket.io** — Real-time chat notifications
- **WebRTC** — In-app voice calls

### AI Microservices (Python)
- **Flask** — Python microservice server
- **CLIP (OpenAI)** — Visual embeddings for Virtual Search and Smart Closet
- **FAISS / Annoy** — Vector similarity search
- **CatVTON** — Generative AI for Virtual Try-On (Diffusion Model)

### Storage & Deployment
- **Cloudinary / GridFS** — Image and media storage
- **Vercel** — Frontend deployment
- **MongoDB Atlas** — Cloud database

---

## System Architecture

```
┌─────────────────────────────────────────────────────┐
│                   React Frontend                     │
│         (Renter | Lender | Admin Dashboards)        │
└──────────────────────┬──────────────────────────────┘
                       │ REST API + Socket.io
┌──────────────────────▼──────────────────────────────┐
│              Node.js + Express Backend               │
│         JWT Auth | Bookings | Reviews | Chat        │
└──────┬───────────────────────────────┬──────────────┘
       │ MongoDB Atlas                 │ Python Microservices
┌──────▼──────┐               ┌────────▼────────────────┐
│  Database   │               │   Flask AI Server       │
│  MongoDB    │               │   CLIP | CatVTON | FAISS│
└─────────────┘               └─────────────────────────┘
```

---

## 👥 User Roles

### 🧑 Renter (Buyer)
- Browse and search items by occasion, size, color, budget
- Use Virtual Search (upload image → find similar items)
- Use Virtual Try-On (see how an item looks on them)
- Book items with date conflict prevention
- Use AI Fashion Buddy for styling suggestions
- Manage Smart Closet (digital wardrobe)
- Leave verified reviews after completed rentals

### 👗 Lender (Seller)
- Upload clothing listings (rent, resale, or both)
- Manage availability calendar
- Accept or reject booking requests
- Track earnings via dashboard
- Communicate with renters via secure in-app chat

### 🛡️ Admin
- Approve or reject all item listings before they go live
- Manage and verify user accounts
- Handle disputes and resolve conflicts
- Monitor platform activity

---

## 🗄️ Database Design

Key collections in MongoDB:
- `Users` — Renters, Lenders, Admins with roles
- `Items` — Listings with status, price, category, images
- `Bookings` — Rental requests with date ranges and status
- `Orders` — Completed transactions
- `Reviews` — Linked to orderID, includes rating and comment
- `Conversations` & `Messages` — Real-time chat storage
- `SmartClosetItems` — User's personal wardrobe with CLIP embeddings
- `VirtualTryOn` — Generated try-on images
- `VisualSearch` — Search history with uploaded images
- `AiFashionSuggestion` — Outfit recommendations by event type
- `Reports` — Dispute records with evidence

---

## Testing

We used **Black Box Testing** + **Integration Testing** strategy across 15 test cases covering:

- ✅ User login and registration
- ✅ Item listing upload and admin approval
- ✅ Booking flow and double-booking prevention
- ✅ Review submission and duplicate prevention
- ✅ Role-based access control
- ✅ Chat moderation
- ✅ Invalid image format handling
- ✅ Negative price validation

---

## Why Vintora Matters

| Problem | Vintora's Solution |
|---|---|
| No structured Pakistani rental platform | Built specifically for Pakistani market |
| Western apps don't have Eastern clothing | Full support for Sherwani, Lehenga, Shalwar Kameez, Lawn suits |
| Facebook/WhatsApp rentals are risky | Verified users, admin approval, secure payments |
| "Will this fit me?" anxiety | Virtual Try-On using AI Diffusion Models |
| Can't find a specific look | Visual Search using CLIP — upload photo, find item |
| No styling help for desi occasions | AI Fashion Buddy understands Mehndi, Baraat, Eid, Walima |

---

## Alignment with UN Sustainable Development Goals

- **SDG 12** — Responsible Consumption and Production (circular fashion — rent instead of buy)
- **SDG 8** — Decent Work and Economic Growth (lenders earn income from unused clothes)

---

## Developed By

| Name | Roll No | Email |
|---|---|---|
| **Aiman Abbasi** | 4441-FOC-BSSE-F22-A | aiman.bsse4441@iiu.edu.pk |
| **Mishal Mazhar** | 4473-FOC-BSSE-F22-A | mishal.bsse4473@iiu.edu.pk |

**Supervised by:** Ms. Shaista Rasheed  
**Department:** Software Engineering, IIUI  
**Year:** 2026

---

## References & Technologies Used

- [CLIP — OpenAI](https://arxiv.org/abs/2103.00020)
- [CatVTON — Virtual Try-On with Diffusion Models](https://arxiv.org/abs/2407.15886)
- [React.js](https://react.dev/)
- [Node.js](https://nodejs.org/)
- [MongoDB Atlas](https://www.mongodb.com/atlas)
- [Socket.IO](https://socket.io/)
- [Cloudinary](https://cloudinary.com/)
- [Tailwind CSS](https://tailwindcss.com/)

---

