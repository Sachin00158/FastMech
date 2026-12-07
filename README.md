# 🚗 FastMech – On-Road Mechanic Finder & Breakdown Assistance

FastMech is a full-stack web application designed to connect stranded vehicle owners with nearby mechanics. It helps users discover nearby garages, request roadside assistance, track service requests, and manage repair payments through a single platform.

The application uses location-based services to simplify finding mechanical assistance, especially when users experience vehicle breakdowns in unfamiliar locations.

---

## ✨ Features

### 👤 Customer Features

- **Phone Authentication:** Secure user login using Firebase Phone Authentication (OTP).
- **Live Location Detection:** Detects the user's current GPS location.
- **Nearby Mechanic Finder:** Discovers nearby garages and mechanic locations using OpenStreetMap and Overpass API.
- **Service Booking:** Book mechanics based on vehicle type, required service, and availability.
- **SOS Assistance:** Request emergency roadside assistance with a single action.
- **Booking Tracking:** Monitor booking progress and service status.
- **Digital Payments:** Generate dynamic UPI QR codes for payments.
- **Invoice Generation:** Generate, print, and download digital invoices.
- **Mechanic Reviews:** Rate mechanics and share service feedback.

### 🔧 Mechanic Features

- **Mechanic Dashboard:** Manage incoming service requests.
- **Request Management:** Accept or reject customer requests.
- **Job Status Updates:** Update service progress from accepted to completed.
- **Dynamic Billing:** Generate repair bills with custom amounts and notes.
- **Customer Details:** View relevant booking and customer information.

### 🗺️ Location & Mapping

- Interactive maps powered by Leaflet.js.
- OpenStreetMap integration.
- GPS-based user location detection.
- Nearby garage discovery using Overpass API.
- Distance-based mechanic discovery.

---

## 🛠️ Technology Stack

| Component | Technology | Purpose |
|---|---|---|
| Frontend | HTML5, CSS3, JavaScript | User interface and application logic |
| Backend | Node.js, Express.js | REST APIs and server-side logic |
| Database | MongoDB, Mongoose | Data storage and database operations |
| Authentication | Firebase Authentication | Phone number OTP verification |
| Maps | Leaflet.js | Interactive map rendering |
| Map Data | OpenStreetMap | Map tiles and geographic data |
| Location Search | Overpass API | Nearby garage discovery |
| Real-time Communication | Socket.IO | Real-time service request updates |
| Payments | UPI QR Code API | Dynamic payment QR generation |

---

## 📁 Project Structure

```text
FastMech/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   └── node_modules/
│
├── public/
│   ├── index.html
│   ├── style.css
│   ├── app.js
│   └── mechanic_app_data.json
│
├── .env
├── .gitignore
└── README.md
```

---

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have the following installed:

- Node.js (v14 or higher)
- npm
- MongoDB (local installation or MongoDB Atlas)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/FastMech.git

cd FastMech
```

### 2. Install Dependencies

Navigate to the backend directory:

```bash
cd backend
```

Install the required packages:

```bash
npm install
```

If dependencies are not already listed in `package.json`, install:

```bash
npm install express mongoose cors dotenv socket.io
```

### 3. Configure Environment Variables

Create a `.env` file in the backend directory:

```env
PORT=3000

MONGO_URI=your_mongodb_connection_string

GOOGLE_MAPS_KEY=

SEED_LAT=19.8762
SEED_LNG=75.3433
```

Replace the MongoDB connection string with your local MongoDB URI or MongoDB Atlas connection string.

**Important:** Never commit your `.env` file or expose database credentials in a public repository.

### 4. Start the Backend Server

```bash
node server.js
```

Expected output:

```text
Running on http://localhost:3000
```

### 5. Launch the Frontend

If the frontend is served through Express static middleware, open:

```text
http://localhost:3000
```

Alternatively, use VS Code Live Server if your frontend is configured to run independently.

---

## 🚀 How to Use

### Customer Workflow

1. Log in using your registered mobile number.
2. Allow location access.
3. Discover nearby mechanics.
4. Select a mechanic and required service.
5. Submit a booking or SOS request.
6. Track the service request.
7. Complete payment using the available payment options.
8. Generate your invoice and submit a review.

### Mechanic Workflow

1. Log in using a registered mechanic account.
2. Access the mechanic dashboard.
3. View incoming service requests.
4. Accept or reject requests.
5. Update the job status.
6. Enter repair charges and additional notes.
7. Generate the final customer bill.

---

## 🔮 Future Enhancements

The following improvements can extend the application's capabilities:

- **Live Mechanic Tracking:** Track the mechanic's real-time movement during service.
- **In-App Chat:** Enable direct communication between customers and mechanics.
- **Admin Dashboard:** Manage users, mechanics, bookings, and service complaints.
- **Payment Gateway Integration:** Integrate Razorpay or Stripe for verified online payments.
- **Mechanic Verification:** Introduce identity and business verification.
- **Push Notifications:** Notify users about booking updates and mechanic arrivals.
- **AI-Powered Assistance:** Introduce an AI-based vehicle troubleshooting assistant.

---

## 🎯 Project Objective

The primary objective of FastMech is to make roadside mechanical assistance more accessible by combining location-based discovery, service booking, real-time communication, and digital billing into one platform.

The project demonstrates practical implementation of full-stack web development, REST API integration, database management, authentication, and geolocation services.

---

---

## 👨‍💻 Authors

This project was collaboratively developed by:

- **Sachin Patekar**
- **Reshma Parate**
- **Afnan Khan**
- **Shubham Kakde**



