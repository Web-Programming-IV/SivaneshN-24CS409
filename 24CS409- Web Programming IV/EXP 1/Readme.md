Exno:1	INTRODUCTION TO MERN STACK
Aim
To understand the MERN stack (MongoDB, Express.js, React.js and Node.js) and to build a simple Product Management application for the Urban Furniture accounting project that adds and lists products using all four technologies.
Algorithm
1.	Install Node.js and create two folders: server (backend) and client (frontend).
2.	In the server folder install express, mongoose, cors and dotenv, and store the MongoDB connection string (MONGO_URI) in the .env file.
3.	Create the Product model with name, type, sales price, cost and category fields using a Mongoose schema.
4.	Create the Express server with GET /products and POST /products routes and connect it to MongoDB.
5.	Create the React application using Vite and install axios in the client folder.
6.	Design a form to add a product and a list that loads products from the API using axios and useEffect.
7.	Run the server and the client, add products from the form and verify that they are displayed and stored in MongoDB.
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
1. Backend Program – models/Product.js
const mongoose = require("mongoose");

const productSchema = new mongoose.Schema(
{
name: { type: String, required: true, trim: true },
type: { type: String, enum: ["goods", "service", "combo"], default: "goods" },
sales_price: { type: Number, required: true, min: 0 },
cost: { type: Number, required: true, min: 0 },
category: { type: String, trim: true }
},
{ timestamps: true }
);

module.exports = mongoose.model("Product", productSchema);
2. Backend Program – server.js
require("dotenv").config();

const cors = require("cors");
const express = require("express");
const mongoose = require("mongoose");
const Product = require("./models/Product");

const app = express();
const port = process.env.PORT || 5000;

app.use(cors());
app.use(express.json());

app.get("/products", async (req, res) => {
try {
const products = await Product.find().sort({ createdAt: -1 });
res.json(products);
} catch (error) {
res.status(500).json({ message: "Could not retrieve products." });
}
});

app.post("/products", async (req, res) => {
try {
const product = await Product.create(req.body);
res.status(201).json(product);
} catch (error) {
res.status(400).json({ message: error.message });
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
import React, { useEffect, useState } from "react";
import axios from "axios";

const API_URL = "http://localhost:5000/products";
const EMPTY = { name: "", type: "goods", sales_price: "", cost: "", category: "" };

function App() {
const [products, setProducts] = useState([]);
const [form, setForm] = useState(EMPTY);
const [message, setMessage] = useState("");

useEffect(() => {
axios.get(API_URL)
.then((response) => setProducts(response.data))
.catch(() => setMessage("Could not load products. Is the server running?"));
}, []);

function handleChange(event) {
setForm({ ...form, [event.target.name]: event.target.value });
}

async function handleSubmit(event) {
event.preventDefault();
try {
const response = await axios.post(API_URL, form);
setProducts([response.data, ...products]);
setForm(EMPTY);
setMessage("Product added successfully.");
} catch (error) {
setMessage(error.response?.data?.message || "Could not add product.");
}
}

return (
<main>
<h1>Urban Furniture - Product Management</h1>
<form onSubmit={handleSubmit}>
<input name="name" placeholder="Product name"
value={form.name} onChange={handleChange} required />
<select name="type" value={form.type} onChange={handleChange}>
<option value="goods">Goods</option>
<option value="service">Service</option>
<option value="combo">Combo</option>
</select>
<input name="sales_price" type="number" min="0" placeholder="Sales price"
value={form.sales_price} onChange={handleChange} required />
<input name="cost" type="number" min="0" placeholder="Cost"
value={form.cost} onChange={handleChange} required />
<input name="category" placeholder="Category"
value={form.category} onChange={handleChange} />
<button type="submit">Add Product</button>
</form>
{message && <p>{message}</p>}
<h2>Products</h2>
{products.length === 0 ? (
<p>No products added yet.</p>
) : (
<ul>
{products.map((product) => (
<li key={product._id}>
<strong>{product.name}</strong> ({product.type}) - Rs.{" "}
{product.sales_price}, {product.category}
</li>
))}
</ul>
)}
</main>
);
}

export default App;
Result
Thus the MERN stack was studied and a Product Management application for the Urban Furniture project was built successfully, in which React sends data through Express and Node.js to be stored in and retrieved from MongoDB.
