# 📦 SmartStock AI
### Intelligent Inventory and Demand Management

An intelligent inventory management platform that helps businesses track stock, predict product demand, identify stockout risks and make smarter restocking decisions using Machine Learning.

<p align="center">
  <a href="https://smartstock-ai-frontend.vercel.app/">
    🚀 Check Out the Live Demo
  </a>
</p>

---

## ✨ Features

- 🔐 **Role-Based Authentication** – Admin, Manager and Staff access.
- 📊 **Dashboard** – Inventory statistics, sales insights and charts.
- 📦 **Product Management** – Manage products and product details.
- 🏬 **Inventory Management** – Track stock levels and updates.
- 🛒 **Sales Management** – Record sales and update inventory automatically.
- 🤖 **Demand Prediction** – Predict product demand using Tribuo CART Regression.
- ⚠️ **Stockout Risk Analysis** – Identify products at risk of running out.
- 🔄 **Reorder Recommendations** – Generate suggested reorder quantities.
- 🏢 **Supplier Management** – Manage supplier information.
- 🚚 **Supplier Orders** – Manage orders and track delivery status.

---

## 🔄 How It Works

Sales History → Demand Prediction → Stockout Risk Analysis → Reorder Recommendations → Manager Approval → Supplier Order → Inventory Update

---

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React, Vite, JavaScript, Recharts |
| Backend | Java 21, Spring Boot |
| Database | Supabase PostgreSQL |
| ORM | Spring Data JPA, Hibernate |
| Machine Learning | Oracle Tribuo, CART Regression |
| Authentication | JWT |
| Deployment | Vercel, Render, Docker |

---

## 📸 Screenshots

### Login
![Login](screenshots/login.png)

### Dashboard
![Dashboard](screenshots/dashboard.png)

### Demand Forecast
![Demand Forecast](screenshots/demand-forecast.png)

### Stockout Risk
![Stockout Risk](screenshots/stockout-risk.png)

### Reorder Recommendations
![Reorders](screenshots/reorders.png)

### Inventory Management
![Inventory](screenshots/inventory.png)

### Supplier Orders
![Supplier Orders](screenshots/supplier-orders.png)

---

## ⚙️ Getting Started

### Prerequisites
- Java 21
- Node.js and npm
- Supabase PostgreSQL

### 1. Clone the Repository

```bash
git clone https://github.com/kotturuDivya04/smartstock-ai.git
cd SmartStock-AI
```

### 2. Backend Setup

Create `backend/.env` with your database configuration:

```env
DB_URL=jdbc:postgresql://<your-host>:5432/postgres?sslmode=require
DB_USERNAME=<your-db-username>
DB_PASSWORD=<your-db-password>
DB_DRIVER=org.postgresql.Driver
JWT_SECRET=<your-strong-random-secret>
```

Run the backend:

**Windows**
```bash
cd backend
.\mvnw.cmd spring-boot:run
```

**Linux/macOS**
```bash
cd backend
./mvnw spring-boot:run
```

Backend: `http://localhost:8080`

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend: `http://localhost:5173`

Configure `frontend/.env` to use live API mode and connect to your local backend.

---

## 🌱 Future Enhancements

- Automated stockout alerts.
- CSV/Excel import and export.
- Multi-warehouse inventory management.
- Barcode and QR code scanning.

---

## 👩‍💻 About

Developed by [Divya Kotturu](https://github.com/kotturuDivya04).

---

<p align="center">
  ⭐ If you like this project, consider giving it a star!
</p>
