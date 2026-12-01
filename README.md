# Inventory Management System

A full-stack web application designed for managing inventory across multiple warehouses, product listings, user roles, and stock update requests. Built with **React.js** (CoreUI Admin Template) on the frontend, **Node.js** & **Express.js** on the backend, and **MySQL** for data persistence.

---

## 🚀 Features & User Roles

### 🔑 Authentication & Authorization
- **Token-based Security**: Custom header-based authentication (`token`).
- **Role-Based Access Control**: Strict access separation between **Admin** and **Supervisor** roles.

### 🛡️ Admin Role
- **Warehouse Management**: Create, view, update, and delete warehouses. Assign supervisors to specific warehouses and manage capacity.
- **Supervisor Management**: Create, update, toggle active/inactive status, or delete supervisor accounts.
- **Product Catalog Management**: Manage global products, upload product images, and map products to specific warehouses.
- **Stock Request Approval**: Review stock adjustment requests submitted by supervisors and approve or reject them to update warehouse stock levels.
- **Audit & History**: View detailed request logs and approval histories.

### 📋 Supervisor Role
- **Assigned Warehouse View**: View products and stock availability within the supervisor's assigned warehouse.
- **Stock Adjustment Requests**: Submit requests to increase or decrease stock quantities for assigned products.
- **Request Tracking**: Monitor the status (Pending, Approved, Rejected) of submitted stock requests.

---

## 🏗️ Technology Stack

| Layer | Technology |
|---|---|
| **Frontend** | React 18, CoreUI React Admin Template, Redux, Axios, Bootstrap, Material-UI, React Router v6 |
| **Backend** | Node.js, Express.js, CORS, Multer (Image uploads), Express Validator |
| **Database** | MySQL |
| **Authentication** | Token-based header authorization & `bcrypt` password hashing |

---

## 📁 Project Structure

```
Inventory-Management-System/
├── Backend/                       # Node.js + Express API server
│   ├── db/
│   │   └── dbConnection.js        # MySQL connection configuration
│   ├── middleWare/                # Auth & image upload middlewares
│   ├── routes/                    # Express API routes
│   │   ├── Admin/                 # Admin routes (Products, Warehouses, Supervisors, Requests)
│   │   ├── Supervisor/            # Supervisor routes (Create/View Requests, Products)
│   │   └── Auth.js                # Login & Registration endpoints
│   ├── upload/                    # Static image directory for product photos
│   ├── index.js                   # Server entry point
│   └── package.json
├── Frontend/                      # React.js web application
│   ├── public/
│   ├── src/
│   │   ├── components/            # Shared UI components
│   │   ├── layout/                # CoreUI layout structure
│   │   ├── middleware/            # Route authorization guards (Admin, Guest)
│   │   ├── views/                 # UI views for Admin & Supervisor workflows
│   │   ├── routes.js              # Frontend routing table
│   │   └── App.js
│   └── package.json
├── inventory .sql                 # Database dump & table schema
└── Manegment.postman_collection.json # Postman collection for API testing
```

---

## ⚙️ Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v14 or higher)
- [MySQL Server](https://www.mysql.com/) (e.g., via XAMPP, WampServer, or standalone MySQL)
- `npm` or `yarn`

---

### 1. Database Setup
1. Start your MySQL server.
2. Create a new database named `inventory`.
3. Import the database schema from `inventory .sql`:
   ```bash
   mysql -u root -p inventory < "inventory .sql"
   ```
4. Verify database credentials in `Backend/db/dbConnection.js`:
   ```javascript
   host: "localhost",
   user: "root",
   password: "",
   database: "inventory",
   port: "3306"
   ```

---

### 2. Backend Setup
1. Navigate to the `Backend` directory:
   ```bash
   cd Backend
   ```
2. Install backend dependencies:
   ```bash
   npm install
   ```
3. Start the server:
   ```bash
   npm start
   ```
   The backend API runs on `http://localhost:3000`.

---

### 3. Frontend Setup
1. Open a new terminal window and navigate to the `Frontend` directory:
   ```bash
   cd Frontend
   ```
2. Install frontend dependencies:
   ```bash
   npm install
   ```
3. Start the React development server:
   ```bash
   npm start
   ```
   The application runs on `http://localhost:3000` (or `http://localhost:3001` if port 3000 is occupied).

---

## 🔌 API Endpoints Overview

| Method | Endpoint | Description | Auth Required |
|---|---|---|---|
| `POST` | `/auth/login` | User login (Admin / Supervisor) | No |
| `POST` | `/auth/register` | User registration | No |
| `GET` / `POST` / `PUT` / `DELETE` | `/warehouse` | Manage warehouses | Admin Token |
| `GET` / `POST` / `PUT` / `DELETE` | `/Supervisors` | Manage supervisor accounts | Admin Token |
| `GET` / `POST` / `PUT` / `DELETE` | `/products` | Manage products & uploaded images | Admin Token |
| `GET` / `PUT` | `/StockRequests` | Review and process stock requests | Admin Token |
| `GET` | `/RequestsHistory` | View stock requests history | Admin Token |
| `GET` | `/showProducts` | View products in supervisor's warehouse | Supervisor Token |
| `POST` | `/CreateRequest` | Create stock increase/decrease request | Supervisor Token |
| `GET` | `/showHistoryOfRequests` | View supervisor's request history | Supervisor Token |

---

## 🧪 Postman Collection
A pre-configured Postman collection is included at the root of the project:
- `Manegment.postman_collection.json`

Import this file into [Postman](https://www.postman.com/) to test and interact with the REST API routes.
