Exno:5	FORM VALIDATION & ERROR HANDLING IN REACT	
Aim
To understand form validation and error handling in React and to build an Add Contact form for the Urban Furniture accounting project that validates input in the browser and on the server, and shows clear error messages to the user.
Algorithm
1.	Install Node.js and create two folders: server (backend) and client (frontend).
2.	In the server folder install express, mongoose, cors and dotenv, and store MONGO_URI in the .env file.
3.	Create the Contact model with name, email, phone and type fields, and make the email unique.
4.	Create the Express server with GET /contacts and POST /contacts routes, and validate the input using a validateContact function that returns an errors object.
5.	Return status 400 for invalid data, 409 for a duplicate email and 500 for other server errors.
6.	Create the React application using Vite and install axios in the client folder.
7.	Design the form with state for values, errors and touched fields, and validate name, email and phone using a validate function while typing and on blur.
8.	Block submission when errors exist, disable the button while saving, and show the server errors and network errors below the fields.
9.	Run the server and the client, enter wrong and correct data, and verify the error messages and the saved contacts in MongoDB.
Software Required
•	MongoDB Atlas
•	Node.js
•	Express.js
•	React.js
•	Vite
•	Mongoose
•	Axios
•	npm
•	Visual Studio Code
•	Google Chrome
Program
1. Backend Program – models/Contact.js
const mongoose = require("mongoose");

const contactSchema = new mongoose.Schema(
{
name: { type: String, required: true, trim: true },
email: { type: String, required: true, unique: true, lowercase: true, trim: true },
phone: { type: String, required: true, trim: true },
type: { type: String, enum: ["customer", "vendor", "both"], default: "customer" }
},
{ timestamps: true }
);

module.exports = mongoose.model("Contact", contactSchema);
2. Backend Program – server.js
require("dotenv").config();

const cors = require("cors");
const express = require("express");
const mongoose = require("mongoose");
const Contact = require("./models/Contact");

const app = express();
const port = process.env.PORT || 5000;

app.use(cors());
app.use(express.json());

function validateContact(body) {
const errors = {};
const name = String(body.name || "").trim();
const email = String(body.email || "").trim();
const phone = String(body.phone || "").trim();

if (name.length < 3) errors.name = "Name must be at least 3 characters.";
if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) errors.email = "Enter a valid email address.";
if (!/^[6-9]\d{9}$/.test(phone)) errors.phone = "Phone must be a valid 10-digit number.";
if (!["customer", "vendor", "both"].includes(body.type)) errors.type = "Select a valid type.";

return errors;
}

app.get("/contacts", async (req, res) => {
const contacts = await Contact.find().sort({ createdAt: -1 });
res.json(contacts);
});

app.post("/contacts", async (req, res) => {
const errors = validateContact(req.body);
if (Object.keys(errors).length > 0) {
return res.status(400).json({ message: "Validation failed.", errors });
}

try {
const { name, email, phone, type } = req.body;
const contact = await Contact.create({ name, email, phone, type });
res.status(201).json(contact);
} catch (error) {
if (error.code === 11000) {
return res.status(409).json({
message: "Email already exists.",
errors: { email: "This email is already registered." }
});
}
console.error("Could not add contact:", error);
res.status(500).json({ message: "Server error. Please try again." });
}
});

async function startServer() {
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
import React, { useState } from "react";
import axios from "axios";

const API_URL = "http://localhost:5000/contacts";
const EMPTY = { name: "", email: "", phone: "", type: "customer" };

function validate(values) {
const errors = {};
if (values.name.trim().length < 3) errors.name = "Name must be at least 3 characters.";
if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(values.email.trim())) errors.email = "Enter a valid email address.";
if (!/^[6-9]\d{9}$/.test(values.phone.trim())) errors.phone = "Phone must be a valid 10-digit number.";
return errors;
}

function App() {
const [values, setValues] = useState(EMPTY);
const [errors, setErrors] = useState({});
const [touched, setTouched] = useState({});
const [message, setMessage] = useState({ text: "", ok: false });
const [isSubmitting, setIsSubmitting] = useState(false);

function handleChange(event) {
const next = { ...values, [event.target.name]: event.target.value };
setValues(next);
setErrors(validate(next));
}

function handleBlur(event) {
setTouched({ ...touched, [event.target.name]: true });
setErrors(validate(values));
}

async function handleSubmit(event) {
event.preventDefault();
const found = validate(values);
setErrors(found);
setTouched({ name: true, email: true, phone: true });
if (Object.keys(found).length > 0) return;

setIsSubmitting(true);
try {
await axios.post(API_URL, values);
setValues(EMPTY);
setErrors({});
setTouched({});
setMessage({ text: "Contact added successfully.", ok: true });
} catch (error) {
if (error.response?.data?.errors) {
setErrors(error.response.data.errors);
setTouched({ name: true, email: true, phone: true });
}
setMessage({
text: error.response?.data?.message || "Cannot reach the server. Check your connection.",
ok: false
});
} finally {
setIsSubmitting(false);
}
}

const show = (field) => touched[field] && errors[field];

return (
<main>
<h1>Urban Furniture - Add Contact</h1>
<form onSubmit={handleSubmit} noValidate>
<label htmlFor="name">Name</label>
<input id="name" name="name" value={values.name}
onChange={handleChange} onBlur={handleBlur} />
{show("name") && <p role="alert" style={{ color: "red" }}>{errors.name}</p>}

<label htmlFor="email">Email</label>
<input id="email" name="email" value={values.email}
onChange={handleChange} onBlur={handleBlur} />
{show("email") && <p role="alert" style={{ color: "red" }}>{errors.email}</p>}

<label htmlFor="phone">Phone</label>
<input id="phone" name="phone" value={values.phone}
onChange={handleChange} onBlur={handleBlur} />
{show("phone") && <p role="alert" style={{ color: "red" }}>{errors.phone}</p>}

<label htmlFor="type">Type</label>
<select id="type" name="type" value={values.type} onChange={handleChange}>
<option value="customer">Customer</option>
<option value="vendor">Vendor</option>
<option value="both">Both</option>
</select>

<button type="submit" disabled={isSubmitting}>
{isSubmitting ? "Saving..." : "Add Contact"}
</button>
</form>
{message.text && (
<p role="status" style={{ color: message.ok ? "green" : "red" }}>{message.text}</p>
)}
</main>
);
}

export default App;
Result
Thus form validation and error handling were implemented successfully for the Urban Furniture project, in which React validates the input and shows error messages, Express and Node.js validate the data again on the server, and MongoDB stores only the valid contacts.
