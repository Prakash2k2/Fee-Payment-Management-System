#  Fee Payment Management System


---

##  Welcome to Prama Engineering College Fee Payment Portal

>  A modern, efficient, and user-friendly fee payment management system designed specifically for educational institutions.

---

##  Table of Contents

- [About the Project](#about-the-project)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Screenshots](#screenshots)

---

## 📌 About the Project

The **Fee Payment Management System** is a comprehensive web application built to streamline and automate the fee collection process for educational institutions. It provides separate interfaces for students and administrators, making fee management simple, transparent, and efficient.

###  Purpose

- Simplify the fee payment process for students
- Provide administrators with powerful tools to manage fees, track payments, and generate reports
- Eliminate manual paperwork and reduce errors
- Offer real-time payment tracking and notifications

---

##  Features

###  Student Features

| Feature | Description |
|---------|-------------|
|  **Dashboard** | View pending fees, payment history, and account summary |
|  **Make Payment** | Secure online payment via multiple modes (UPI, Net Banking, Card) |
|  **Payment History** | Access complete payment records with receipts |
|  **Pending Payments** | View and pay outstanding fees easily |
|  **Profile** | Manage personal information and preferences |

###  Admin Features

| Feature | Description |
|---------|-------------|
|  **Dashboard** | Overview of collections, pending payments, and statistics |
|  **Student Management** | View and manage student records |
|  **Fees Management** | Create and manage fee structures |
|  **Payment Tracking** | Track all payment transactions in real-time |
|  **Reports** | Generate detailed reports and analytics |
|  **Settings** | Configure system preferences |

---

##  Tech Stack

### Frontend

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-19.0-61DAFB?style=flat&logo=react&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-5.4-646CFF?style=flat&logo=vite&logoColor=white)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=flat&logo=bootstrap&logoColor=white)

### Additional Libraries

- **Font Awesome** - Icon library
- **jsPDF** - PDF generation for receipts
- **html2canvas** - Screenshot functionality

---

##  Getting Started

### Prerequisites

Before running the project, ensure you have the following installed:

- Node.js (v18 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Prakash2k2/Fee-Payment-Management-System.git
   ```

2. **Navigate to the project directory**
   ```bash
   cd Fee-Payment-Management-System
   ```

3. **Install dependencies**
   ```bash
   npm install
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser**
   Navigate to `http://localhost:5173` to view the application.


---

##  Project Structure

```
Fee-Payment-Management-System/
├── public/                  # Static assets
├── src/
│   ├── assets/             # Images, fonts, etc.
│   ├── components/        # React components
│   │   ├── admin/         # Admin-specific components
│   │   ├── auth/          # Authentication components
│   │   ├── common/        # Shared components
│   │   └── student/       # Student-specific components
│   ├── contexts/          # React contexts (Auth, Theme)
│   ├── layouts/           # Layout components
│   ├── pages/             # Page components
│   ├── services/          # API service modules
│   ├── styles/            # Global styles
│   ├── utils/             # Utility functions
│   ├── App.jsx            # Main App component
│   ├── main.jsx           # Entry point
│   └── routes.jsx         # Route definitions
├── index.html             # HTML entry point
├── package.json           # Dependencies
├── vite.config.js         # Vite configuration
└── README.md             # This file
```

---

##  Screenshots


### Home Page
![Home Page](public/screenshots/home.png)

### Login Page
![Login Page](public/screenshots/login.png)

### Student Dashboard
![Student Dashboard](public/screenshots/student-dashboard.png)

### Admin Dashboard
![Admin Dashboard](public/screenshots/admin-dashboard.png)

### Payment Page
![Payment Page](public/screenshots/payment.png)

---

<p align="center">
  Made with ❤️ by <strong>Prama Engineering College Fee Payment Portal</strong>
</p>
