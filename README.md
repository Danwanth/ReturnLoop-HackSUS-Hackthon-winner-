# ReturnLoop – Basic Carpooling Platform 🚗

ReturnLoop is a simple carpooling web application developed during HackSUS Hackathon.
The project focuses on matching users traveling on the same route by checking ride information stored in a database.

The platform was built as a basic full-stack web application using React, Node.js, Express, and MySQL through Apache XAMPP.

---

# 🛠️ Tech Stack

## Frontend

* React.js
* JavaScript
* HTML
* CSS

## Backend

* Node.js
* Express.js

## Database

* MySQL (Apache XAMPP)

---

# ⚙️ How It Works

* Users enter:

  * Starting location
  * Destination
* The backend checks the database for existing rides with the same route
* If a matching ride exists, the user can join that ride
* Otherwise, a new ride entry is created in the database

The application mainly demonstrates:

* Database connectivity
* CRUD operations
* Basic route matching logic
* Frontend-backend communication

---

# 📂 Project Structure

```bash
ReturnLoop/
│── client/              # React frontend
│── server/              # Express backend
│── routes/              # API routes
│── models/              # Database queries
│── public/              # Static files
│── package.json
│── README.md
```

---

# 🔧 Backend Functionality

The backend handles:

* Ride creation
* Fetching available rides
* Matching routes from the database
* Sending matched results to the frontend

REST APIs were used for communication between the frontend and backend.

---

# 🗄️ Database Usage

MySQL was used to store:

* User ride details
* Pickup locations
* Destinations
* Ride availability

Apache XAMPP was used to run the local MySQL server during development.

---

# 🧪 Installation

## Clone Repository

```bash
git clone https://github.com/Danwanth/ReturnLoop-HackSUS-Hackthon-winner-.git
cd ReturnLoop-HackSUS-Hackthon-winner-
```

## Install Dependencies

### Frontend

```bash
cd client
npm install
```

### Backend

```bash
cd ../server
npm install
```

## Start XAMPP

* Start Apache
* Start MySQL

## Run Backend

```bash
npm start
```

## Run Frontend

```bash
cd client
npm start
```

---

# 🏆 Achievement

Winner – HackSUS Hackathon

---

# 🔗 Repository

[ReturnLoop GitHub Repository](https://github.com/Danwanth/ReturnLoop-HackSUS-Hackthon-winner-?utm_source=chatgpt.com)
