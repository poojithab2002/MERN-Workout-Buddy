## 🏋️‍♀️ Workout Buddy — MERN Stack App

### 📘 Overview  
Workout Buddy is a simple fitness tracker built using the **MERN stack** (MongoDB, Express.js, React.js, Node.js).  
It allows users to log workouts with exercise name, load (in kg), and number of reps — helping you keep track of progress efficiently.

---

### 🧩 Tech Stack  
- **MongoDB Atlas** – Cloud-hosted database for storing workouts  
- **Express.js** – API framework handling routes and server logic  
- **React.js** – Frontend UI for displaying and adding workouts  
- **Node.js** – Runtime environment for backend  

---

### 🚀 Features  
✅ Add new workouts  
✅ View all workouts in real time  
✅ Connected backend & frontend via REST APIs  
✅ Data stored securely in MongoDB Atlas  

---

### ⚙️ How to Run the App Locally

#### 1️⃣ Clone the repository
```bash
git clone https://github.com/<your-username>/mern-workout-buddy.git
cd "mern-workout-buddy"
```

#### 2️⃣ Install dependencies

**Backend:**
```bash
cd backend
npm install
```

**Frontend:**
```bash
cd ../frontend
npm install
```

#### 3️⃣ Add your MongoDB connection

**Inside backend/.env file:**
```bash
PORT=4000
MONGO_URI=mongodb+srv://<your-username>:<your-password>@<cluster-url>/?appName=MERNapp
```

#### 4️⃣ Get your MongoDB Atlas URL
```bash
Go to MongoDB Atlas and sign in or create a free account.
Create a new cluster (free tier is fine).
Add a database user with username and password.
Under Network Access, allow access from your IP or choose “Allow access from anywhere.”
Click Connect → Connect your application → Driver: Node.js → Version: latest.
Copy the connection string that looks like this:
mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/?appName=MERNapp
Paste that in your .env file as MONGO_URI.
```

#### 5️⃣ Run the servers

**Start backend:**
```bash
cd backend
npm run dev
```
**Start frontend (in a new terminal):**
```bash
cd frontend
npm start
```

#### 6️⃣ View in browser
```bash
Frontend → http://localhost:3000
Backend API → http://localhost:4000/api/workouts
```

