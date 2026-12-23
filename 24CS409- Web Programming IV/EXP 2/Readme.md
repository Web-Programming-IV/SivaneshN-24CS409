Exno:2	BUILDING REST APIs WITH EXPRESS.JS & MONGODB	
Aim
To build REST APIs using Express.js and MongoDB for the Urban Furniture accounting project that create, read, update and delete (CRUD) product records, and to test them using Thunder Client.
Algorithm
1.	Create a server folder, initialise it using npm and install express, mongoose, cors and dotenv.
2.	Store the MongoDB connection string (MONGO_URI) and the port number (PORT) in the .env file.
3.	Create the Product model with name, type, sales price, cost and category fields using a Mongoose schema.
4.	Create an Express router with POST, GET, PUT and DELETE routes for the product resource.
5.	Validate the product id and the input data, and return suitable HTTP status codes (200, 201, 400, 404 and 500).
6.	Create the Express server, use the JSON middleware, mount the router at /api/products and connect to MongoDB.
7.	Run the server, send requests using Thunder Client and verify the responses and the data stored in MongoDB.
Software Required
•	MongoDB Atlas
•	Node.js
•	Express.js
•	Mongoose
•	dotenv
•	cors
•	npm
•	Visual Studio Code
•	Thunder Client
Program
1. Model – models/Product.js
const mongoose = require("mongoose");

const productSchema = new mongoose.Schema(
{
name: { type: String, required: true, trim: true },
type: { type: String, enum: ["goods", "service", "combo"], default: "goods" },
sales_price: { type: Number, required: true, min: 0 },
cost: { type: Number, required: true, min: 0 },
category: { type: String, trim: true, default: "General" }
},
{ timestamps: true }
);

module.exports = mongoose.model("Product", productSchema);
2. Routes – routes/productRoutes.js
const express = require("express");
const mongoose = require("mongoose");
const Product = require("../models/Product");

const router = express.Router();

router.param("id", (req, res, next, id) => {
if (!mongoose.isValidObjectId(id)) {
return res.status(400).json({ message: "Invalid product id." });
}
next();
});

router.post("/", async (req, res) => {
try {
const product = await Product.create(req.body);
res.status(201).json(product);
} catch (error) {
res.status(400).json({ message: error.message });
}
});

router.get("/", async (req, res) => {
try {
const products = await Product.find().sort({ createdAt: -1 });
res.json(products);
} catch (error) {
res.status(500).json({ message: error.message });
}
});

router.get("/:id", async (req, res) => {
try {
const product = await Product.findById(req.params.id);
if (!product) return res.status(404).json({ message: "Product not found." });
res.json(product);
} catch (error) {
res.status(500).json({ message: error.message });
}
});

router.put("/:id", async (req, res) => {
try {
const product = await Product.findByIdAndUpdate(req.params.id, req.body, {
returnDocument: "after",
runValidators: true
});
if (!product) return res.status(404).json({ message: "Product not found." });
res.json(product);
} catch (error) {
res.status(400).json({ message: error.message });
}
});

router.delete("/:id", async (req, res) => {
try {
const product = await Product.findByIdAndDelete(req.params.id);
if (!product) return res.status(404).json({ message: "Product not found." });
res.json({ message: "Product deleted successfully." });
} catch (error) {
res.status(500).json({ message: error.message });
}
});

module.exports = router;
3. Server – server.js
require("dotenv").config();
const cors = require("cors");
const express = require("express");
const mongoose = require("mongoose");
const productRoutes = require("./routes/productRoutes");

const app = express();
const port = process.env.PORT || 5000;

app.use(cors());
app.use(express.json());
app.use("/api/products", productRoutes);

mongoose.connect(process.env.MONGO_URI)
.then(() => {
console.log("Connected to MongoDB");
app.listen(port, () => {
console.log(`Server is running at http://localhost:${port}`);
});
})
.catch((error) => {
console.error("Could not connect to MongoDB:", error.message);
});
4. Sample Requests (Thunder Client)
POST   http://localhost:5000/api/products
{ "name": "Office Chair", "type": "goods", "sales_price": 4500, "cost": 3000, "category": "Furniture" }

GET    http://localhost:5000/api/products
GET    http://localhost:5000/api/products/<id>

PUT    http://localhost:5000/api/products/<id>
{ "sales_price": 4800 }

DELETE http://localhost:5000/api/products/<id>
Result
Thus REST APIs for product management in the Urban Furniture project were built successfully using Express.js and MongoDB, and the create, read, update and delete operations were tested using Thunder Client.
