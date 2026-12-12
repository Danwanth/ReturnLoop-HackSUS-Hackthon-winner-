# ReturnLoop – Carpooling Web App 🚗

🏆 **Winner – HackSUS Hackathon (March 2025)**

ReturnLoop is a carpooling web app built during the HackSUS Hackathon. Riders sign up, request rides, and post pooling offers that everyone can browse, grouped by route and date. It is a server-rendered **Flask** app backed by a **MySQL** database.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Flask (routing, sessions, Jinja2 templates) |
| Database | MySQL via `mysql-connector-python` (run locally with XAMPP) |
| Frontend | HTML, CSS (server-rendered Jinja2 templates) |
| Algorithms | Dijkstra's shortest path with a min-heap (`heapq`) |

---

## ✨ Features

- **Accounts:** sign up (name, email, phone, gender, password), log in and log out using Flask sessions. Signing up with an email that already exists is blocked.
- **Get a Ride:** a user enters a start location and destination, and the request is saved to the `rides` table with their email (or as `anonymous` if they are not logged in).
- **Pooling board:** users post a pooling offer (pickup, destination, date). All offers are listed for everyone, sorted by pickup, destination and date, with the poster's name joined from the `users` table.
- **Shortest-distance helper:** `app.py` models 10 Kochi areas (Aluva, Edappally, Kaloor, MG Road, Fort Kochi, Willingdon Island, Thevara, Vyttila, Kakkanad, Tripunithura) as a weighted graph of road distances in km, and implements Dijkstra's algorithm with a min-heap to find the shortest distance between two areas (for example, Aluva → Fort Kochi = 31 km).

---

## 🔀 Routes

| Route | Methods | What it does |
|---|---|---|
| `/` | GET | Home page (shows the logged-in user's name) |
| `/signup` | GET, POST | Create an account |
| `/login` | GET, POST | Log in and start a session |
| `/logout` | GET | End the session |
| `/get_ride` | GET, POST | Submit a ride request |
| `/pooling` | GET, POST | View all pooling offers and post a new one |

---

## 📂 Project Structure

```bash
ReturnLoop/
├── app.py              # Flask app: routes, database access, Kochi graph and Dijkstra
├── templates/
│   ├── home.html
│   ├── signup.html
│   ├── login.html
│   ├── get_ride.html
│   └── pooling.html
├── static/
│   └── styles.css
└── README.md
```

---

## 🗄️ Database Setup

The app connects to a MySQL database named `returnloop`. Start **MySQL** from the XAMPP control panel, then run this in phpMyAdmin (SQL tab) or the MySQL shell:

```sql
CREATE DATABASE IF NOT EXISTS returnloop;
USE returnloop;

CREATE TABLE users (
    id       INT AUTO_INCREMENT PRIMARY KEY,
    name     VARCHAR(100) NOT NULL,
    email    VARCHAR(255) NOT NULL UNIQUE,
    phone    VARCHAR(20),
    gender   VARCHAR(20),
    password VARCHAR(255) NOT NULL
);

CREATE TABLE rides (
    id             INT AUTO_INCREMENT PRIMARY KEY,
    start_location VARCHAR(100) NOT NULL,
    destination    VARCHAR(100) NOT NULL,
    email          VARCHAR(255)
);

CREATE TABLE pooling (
    id          INT AUTO_INCREMENT PRIMARY KEY,
    pickup      VARCHAR(100) NOT NULL,
    destination VARCHAR(100) NOT NULL,
    date        DATE NOT NULL,
    email       VARCHAR(255)
);
```

> Keep `name` as the second column of `users`: the login code reads the user's name from that position.

---

## 🧪 Run Locally

```bash
git clone https://github.com/Danwanth/ReturnLoop-HackSUS-Hackthon-winner-.git
cd ReturnLoop-HackSUS-Hackthon-winner-

python -m venv venv
venv\Scripts\activate          # Windows  (macOS/Linux: source venv/bin/activate)
pip install flask mysql-connector-python

python app.py
```

Open **http://127.0.0.1:5000**.

The database login is set in `get_db_connection()` in `app.py` (default XAMPP settings: user `root`, empty password, host `localhost`). Change it there if your MySQL setup is different.

---

## 🚧 Limitations and Next Steps

This was built in a single hackathon, so a few things are still on the list:

- Passwords are stored in plain text; they should be hashed (for example with `werkzeug.security`).
- The Flask secret key is hard-coded in `app.py`; it should come from an environment variable.
- The Dijkstra helper is not yet called from any page; the plan is to show the shortest distance on the Get a Ride page.
- Riders are not matched automatically: the pooling board lists every offer and users pick one themselves.
- Success and error messages are set with `flash()` but the templates do not display them yet.

---

## 🏆 Achievement

**Winner – HackSUS Hackathon (2025)**
