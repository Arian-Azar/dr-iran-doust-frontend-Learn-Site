 <div align="center">

<img src="assets/images/readme-banner.png" alt="Dr. Iran-Doust Online Learning Platform" width="100%">

# Dr. Iran-Doust
### Online Learning Platform

**A modern, responsive and Persian-first online learning experience.**

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white" alt="PWA">
</p>

<p>
  <img src="https://img.shields.io/badge/RTL-Supported-53658F?style=flat-square" alt="RTL">
  <img src="https://img.shields.io/badge/Responsive-Yes-22A06B?style=flat-square" alt="Responsive">
  <img src="https://img.shields.io/badge/License-Not%20Specified-lightgrey?style=flat-square" alt="License">
</p>

[Features](#-features) • [Pages](#-frontend-pages) • [Architecture](#-architecture) • [Installation](#-getting-started) • [Project Structure](#-project-structure)

</div>

---

## About The Project

**Dr. Iran-Doust Online Learning Platform** is a custom educational platform designed to provide an accessible and modern online learning experience.

The frontend is built using native web technologies, focusing on performance, accessibility, maintainability and a consistent Persian RTL user interface.

The visual identity is inspired by a soft pastel design system, combining light blue, lavender, pink and white surfaces with elegant cards and subtle shadows.

### Design Philosophy

- Minimal and elegant user interface.
- Persian-first and RTL-oriented experience.
- Responsive layouts for desktop, tablet and mobile.
- Reusable UI components.
- Lightweight implementation without frontend frameworks.
- PWA-ready architecture.

## ✨ Features

| Feature | Description |
|---|---|
| Public Website | Instructor profile, courses and informational pages |
| Authentication UI | Mobile login, registration and OTP screens |
| Student Dashboard | Learning statistics and course progress |
| Course Experience | Course details, lessons and video learning |
| Online Exams | Multiple-choice examination interface |
| Payment UI | Cart, checkout and payment result screens |
| Notifications | Student notification interface |
| Responsive Design | Desktop, tablet and mobile support |
| PWA | Installable web application foundation |
| Persian RTL | Complete right-to-left interface |

## 📄 Frontend Pages

### 1. Public Website

- Homepage
- About Instructor
- Course Catalog
- Course Categories
- Course Details
- Course Search
- FAQ
- Contact Us
- Privacy Policy

### 2. Authentication

- Mobile Login
- Registration
- OTP Verification
- Complete User Profile
- Logout Flow

### 3. Student Panel

- Student Dashboard
- Purchased Courses
- Course Details
- Video Learning Environment
- Course Curriculum and Lessons
- Educational Attachments
- Active Exams
- Multiple-choice Exam
- Exam Results
- Exam History
- Student Profile
- Edit Profile
- Purchase and Payment History
- Order Details
- Notifications

### 4. Payment

- Shopping Cart
- Order Confirmation
- Payment Gateway Redirect
- Payment Success
- Payment Failure
- Transaction Tracking

### 5. System Pages

- 404 Not Found
- 500 Internal Server Error
- 403 Access Denied
- Maintenance Page

> Administrative management interfaces are intentionally excluded from this repository. The management interface is handled separately through Django Admin.

## 🏗 Architecture

The frontend is developed independently and will integrate with the main platform backend.

```mermaid
flowchart TD
    U[Students] --> F[Frontend]
    F --> H[HTML / CSS / JavaScript]
    H --> P[HTTP Requests / Fetch API]
    P --> D[Django Backend]
    D --> DB[(PostgreSQL)]
    D --> R[(Redis)]
    D --> G[Payment Gateway]
```

### Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure |
| CSS3 | Styling and responsive layouts |
| Vanilla JavaScript | Frontend interactions |
| PWA | Installable web experience |
| Django | Main backend integration |
| PostgreSQL | Main database |
| Redis | Cache and temporary data |
| Daphne | ASGI server |

**Important:** This repository contains the frontend only. Backend services are maintained in a separate private repository.

## 🎨 Design System

The interface follows a consistent pastel visual language.

| Token | Color | Usage |
|---|---|---|
| Background | `#F1F5F2` | Main background |
| Surface | `#FFFFFF` | Cards and panels |
| Primary Blue | `#53658F` | Primary actions |
| Light Blue | `#C9DDFB` | Banners and highlights |
| Lavender | `#F3EFF7` | Secondary surfaces |
| Pink | `#E9478A` | Accent elements |
| Dark | `#252525` | Dark statistic cards |
| Text | `#292B35` | Primary typography |
| Muted | `#92939D` | Secondary typography |

**Typography:** Vazirmatn

**Layout:** RTL / Responsive / Card-based UI

## 📁 Project Structure

```text
dr-iran-doust-frontend/
│
├── assets/
│   ├── css/
│   ├── js/
│   ├── images/
│   ├── icons/
│   └── fonts/
│
├── components/
│
├── pages/
│   ├── public/
│   ├── auth/
│   ├── student/
│   ├── payment/
│   └── system/
│
├── pwa/
│   ├── manifest.json
│   └── service-worker.js
│
├── index.html
├── README.md
└── .gitignore
```

## 🚀 Getting Started

### Prerequisites

- Git
- A modern web browser
- Visual Studio Code (recommended)
- Live Server extension (recommended)

### Clone Repository

```bash
git clone https://github.com/Arian-Azar/dr-iran-doust-frontend-Learn-Site.git

cd dr-iran-doust-frontend-Learn-Site
```

### Run Locally

Open the project folder in VS Code.

Install the Live Server extension and open `index.html` using Live Server.

Alternatively, run:

```bash
python -m http.server 5500
```

Then visit:

```text
http://localhost:5500
```

## 🔐 Backend Integration

The frontend is designed for future integration with the private backend repository.

Backend architecture:

- Python
- Django
- Daphne
- PostgreSQL
- Redis

Django REST Framework is not used.

The frontend will communicate with Django through standard HTTP requests, Django views and JSON responses where necessary.

No backend credentials, API secrets or environment files should be committed to this public repository.

## 📱 Progressive Web App

The project is designed to support PWA capabilities.

Planned capabilities:

- Web App Manifest
- Service Worker
- Installable application
- Application icons
- Responsive experience
- Selective offline caching

## 🔒 Security Notes

- Never commit API secrets or credentials.
- Do not store private backend configuration in this repository.
- Validate sensitive operations on the backend.
- Do not rely on frontend checks for payment or course authorization.
- Use HTTPS in production.

## 🛣 Roadmap

- [ ] Complete public website
- [ ] Complete authentication interfaces
- [ ] Student dashboard
- [ ] Course learning environment
- [ ] Online examination interface
- [ ] Payment interfaces
- [ ] Responsive optimization
- [ ] PWA implementation
- [ ] Django backend integration
- [ ] Production deployment

## 👨‍💻 Developer

<div align="center">

**Arian Azar**

Computer Engineering | Network & Software Engineering

[![GitHub](https://img.shields.io/badge/GitHub-Arian--Azar-181717?style=for-the-badge&logo=github)](https://github.com/Arian-Azar)

</div>

## 📌 Related Repository

**Main Platform — Private Repository**

`dr-iran-doust-platform`

The private repository contains the complete application source code, backend, infrastructure and deployment configuration.

---

<div align="center">

**Dr. Iran-Doust Online Learning Platform**

*Learn • Practice • Excel*

Made with care for better online education.

</div>