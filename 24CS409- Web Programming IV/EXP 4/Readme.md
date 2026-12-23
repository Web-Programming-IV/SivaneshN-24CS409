Exno:4	USER AUTHENTICATION WITH JWT
Aim
To understand JSON Web Token (JWT) authentication and to implement secure signup, login and protected routes for the Urban Furniture accounting project using MongoDB, Express.js, React.js and Node.js.
Algorithm
1.	Install Node.js and create two folders: server (backend) and client (frontend).
2.	In the server folder install express, mongoose, cors, dotenv, bcryptjs and jsonwebtoken, and store MONGO_URI and JWT_SECRET in the .env file.
3.	Create the User model with name, login ID, email, password and role fields using a Mongoose schema.
4.	Create the POST /auth/signup route that hashes the password using bcryptjs, saves the user and returns a JWT.
5.	Create the POST /auth/login route that checks the password and returns a signed JWT that expires in one day.
6.	Create a verifyToken middleware that reads the Bearer token and protects the GET /profile route.
7.	Create the React application using Vite, install axios, design the login and signup form, store the token in localStorage and send it in the Authorization header.
8.	Run the server and the client, sign up, log in, view the profile and verify that requests without a valid token are rejected.
Software Required
•	MongoDB Atlas
•	Node.js
•	Express.js
•	React.js
•	Vite
•	Mongoose
•	Axios
•	bcryptjs
•	jsonwebtoken (JWT)
•	npm
•	Visual Studio Code
•	Google Chrome
Program
1. Backend Program – models/User.js
const mongoose = require("mongoose");

const userSchema = new mongoose.Schema(
{
name: { type: String, required: true, trim: true },
login_id: { type: String, required: true, unique: true, trim: true },
email: { type: String, required: true, unique: true, lowercase: true, trim: true },
password: { type: String, required: true },
role: { type: String, enum: ["admin", "user", "contact"], default: "user" }
},
{ timestamps: true }
);

module.exports = mongoose.model("User", userSchema);
2. Backend Program – server.js
require("dotenv").config();

const bcrypt = require("bcryptjs");
const cors = require("cors");
const express = require("express");
const jwt = require("jsonwebtoken");
const mongoose = require("mongoose");
const User = require("./models/User");

const app = express();
const port = process.env.PORT || 5000;

app.use(cors());
app.use(express.json());

function createToken(user) {
return jwt.sign(
{ id: user._id, role: user.role },
process.env.JWT_SECRET,
{ expiresIn: "1d" }
);
}

function verifyToken(req, res, next) {
const header = req.headers.authorization || "";
const token = header.startsWith("Bearer ") ? header.slice(7) : null;

if (!token) {
return res.status(401).json({ message: "Token is missing." });
}
try {
req.user = jwt.verify(token, process.env.JWT_SECRET);
next();
} catch (error) {
res.status(401).json({ message: "Invalid or expired token." });
}
}

app.post("/auth/signup", async (req, res) => {
try {
const { name, login_id, email, password } = req.body;
if (!name || !login_id || !email || !password) {
return res.status(400).json({ message: "All fields are required." });
}
const hashed = await bcrypt.hash(password, 10);
const user = await User.create({ name, login_id, email, password: hashed });
res.status(201).json({ token: createToken(user), name: user.name });
} catch (error) {
res.status(400).json({ message: "User already exists or data is invalid." });
}
});

app.post("/auth/login", async (req, res) => {
const { login_id, password } = req.body;
const user = await User.findOne({
$or: [{ login_id: String(login_id) }, { email: String(login_id).toLowerCase() }]
});

if (!user || !(await bcrypt.compare(password || "", user.password))) {
return res.status(401).json({ message: "Invalid login ID or password." });
}
res.json({ token: createToken(user), name: user.name });
});

app.get("/profile", verifyToken, async (req, res) => {
const user = await User.findById(req.user.id).select("-password");
res.json(user);
});

async function startServer() {
if (!process.env.MONGO_URI || !process.env.JWT_SECRET) {
throw new Error("MONGO_URI and JWT_SECRET must be set in server/.env.");
}
await mongoose.connect(process.env.MONGO_URI);
console.log("Connected to MongoDB");
app.listen(port, () => {
console.log(`Server is running at http://localhost:${port}`);
});
}

startServer().catch((error) => {
console.error("Could not start the server:", error.message);
process.exit(1);
});
3. Frontend Program – src/App.jsx
import React, { useEffect, useState } from "react";
import axios from "axios";

const API = "http://localhost:5000";

function App() {
const [mode, setMode] = useState("login");
const [form, setForm] = useState({ name: "", login_id: "", email: "", password: "" });
const [token, setToken] = useState(localStorage.getItem("token"));
const [profile, setProfile] = useState(null);
const [message, setMessage] = useState("");

useEffect(() => {
if (!token) return;
axios.get(`${API}/profile`, { headers: { Authorization: `Bearer ${token}` } })
.then((response) => setProfile(response.data))
.catch(() => logout());
}, [token]);

function handleChange(event) {
setForm({ ...form, [event.target.name]: event.target.value });
}

async function handleSubmit(event) {
event.preventDefault();
try {
const response = await axios.post(`${API}/auth/${mode}`, form);
localStorage.setItem("token", response.data.token);
setToken(response.data.token);
setMessage("");
} catch (error) {
setMessage(error.response?.data?.message || "Request failed.");
}
}

function logout() {
localStorage.removeItem("token");
setToken(null);
setProfile(null);
}

if (token && profile) {
return (
<main>
<h1>Urban Furniture - Dashboard</h1>
<p>Welcome, {profile.name} ({profile.role})</p>
<p>Email: {profile.email}</p>
<button onClick={logout}>Logout</button>
</main>
);
}

return (
<main>
<h1>Urban Furniture - {mode === "login" ? "Login" : "Sign Up"}</h1>
<form onSubmit={handleSubmit}>
{mode === "signup" && (
<>
<input name="name" placeholder="Full name"
value={form.name} onChange={handleChange} required />
<input name="email" type="email" placeholder="Email"
value={form.email} onChange={handleChange} required />
</>
)}
<input name="login_id" placeholder="Login ID"
value={form.login_id} onChange={handleChange} required />
<input name="password" type="password" placeholder="Password"
value={form.password} onChange={handleChange} required />
<button type="submit">{mode === "login" ? "Login" : "Create account"}</button>
</form>
{message && <p>{message}</p>}
<button onClick={() => setMode(mode === "login" ? "signup" : "login")}>
{mode === "login" ? "New here? Sign up" : "Have an account? Login"}
</button>
</main>
);
}
Result
Thus the MERN stack was studied and JWT authentication was implemented successfully for the Urban Furniture project, in which users sign up and log in through React, Express and Node.js verify the token, and MongoDB stores the users with hashed passwords.

export default App;
