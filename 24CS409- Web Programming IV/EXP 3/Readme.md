Exno:3	BUILDING THE FRONTEND WITH REACT	
Aim
To build the frontend of the Urban Furniture accounting application using React, with reusable components, client-side routing and Axios, so that product data from the backend API is displayed, searched and viewed in list and card layouts.
Algorithm
1.	Create the React application using Vite and install react-router-dom, axios, lucide-react, react-hot-toast and Tailwind CSS.
2.	Create an Axios client with the base URL /api that adds the login token to every request.
3.	Write the product API functions to get, create and update products.
4.	Create a reusable DataTable component that receives columns and data as props and shows loading and empty states.
5.	Create the ProductList component, load the products using useEffect and store them using useState.
6.	Add a search box to filter products and buttons to switch between list view and card view.
7.	Define the routes using React Router and protect them so that only staff users can open the product pages.
8.	Run the backend and the frontend, log in, open the Products page and verify the output.
Software Required
•	Node.js
•	npm
•	React.js
•	Vite
•	React Router DOM
•	Axios
•	Tailwind CSS
•	Express.js and MongoDB (backend)
•	Visual Studio Code
•	Google Chrome
Program
1. Frontend Program – src/api/client.js
import axios from 'axios';

const client = axios.create({ baseURL: '/api' });

client.interceptors.request.use(config => {
const token = localStorage.getItem('uf-token');
if (token) config.headers.Authorization = `Bearer ${token}`;
return config;
});

client.interceptors.response.use(
res => res,
err => {
if (err.response?.status === 401) {
localStorage.removeItem('uf-token');
localStorage.removeItem('uf-user');
window.location.href = '/login';
}
return Promise.reject(err);
}
);

export default client;
2. Frontend Program – src/api/products.js
import client from './client';
export const getProducts  = () => client.get('/products');
export const getProduct   = (id) => client.get(`/products/${id}`);
export const createProduct = (data) => client.post('/products', data);
export const updateProduct = (id, data) => client.put(`/products/${id}`, data);
3. Frontend Program – src/components/DataTable.jsx
// DataTable — sortable table with loading skeleton, empty state, and clickable rows
import { Loader2 } from 'lucide-react';

export default function DataTable({ columns, data, onRowClick, loading, emptyMessage = 'No records found.' }) {
return (
<div className="table-wrapper">
<table className="table">
<thead>
<tr>
{columns.map(col => (
<th key={col.key}>{col.label}</th>
))}
</tr>
</thead>
<tbody>
{loading ? (
<tr>
<td colSpan={columns.length} className="text-center py-10">
<Loader2 className="animate-spin inline-block text-primary-500" size={28} />
</td>
</tr>
) : data.length === 0 ? (
<tr>
<td colSpan={columns.length} className="text-center py-10 text-gray-400 dark:text-gray-600">
{emptyMessage}
</td>
</tr>
) : (
data.map((row, i) => (
<tr
key={row.id ?? i}
className={onRowClick ? 'clickable' : ''}
onClick={() => onRowClick?.(row)}
>
{columns.map(col => (
<td key={col.key}>
{col.render ? col.render(row[col.key], row) : (row[col.key] ?? '—')}
</td>
))}
</tr>
))
)}
</tbody>
</table>
</div>
);
}
4. Frontend Program – src/pages/master/products/ProductList.jsx
import { useEffect, useState } from 'react';
import { useNavigate } from 'react-router-dom';
import { Plus, Search, List, LayoutGrid } from 'lucide-react';
import PageHeader from '../../../components/PageHeader';
import DataTable from '../../../components/DataTable';
import StatusBadge from '../../../components/StatusBadge';
import { getProducts } from '../../../api/products';
import toast from 'react-hot-toast';

export default function ProductList() {
const navigate = useNavigate();
const [products, setProducts] = useState([]);
const [loading, setLoading] = useState(true);
const [view, setView] = useState('list');
const [search, setSearch] = useState('');

useEffect(() => {
getProducts()
.then(r => setProducts(r.data.data))
.catch(() => toast.error('Failed to load products.'))
.finally(() => setLoading(false));
}, []);

const filtered = products.filter(p =>
p.name.toLowerCase().includes(search.toLowerCase()) ||
(p.category ?? '').toLowerCase().includes(search.toLowerCase())
);

const fmt = n => `₹${Number(n ?? 0).toLocaleString('en-IN')}`;
const cols = [
{ key: 'image_url', label: '', render: (url, row) => (
<div className="w-8 h-8 rounded-lg bg-gray-100 dark:bg-gray-800 flex items-center justify-center text-gray-500 font-bold text-xs overflow-hidden">
{url ? <img src={url} alt={row.name} className="w-8 h-8 object-cover rounded-lg" /> : row.name?.[0]}
</div>
)},
{ key: 'name',        label: 'Product' },
{ key: 'category',   label: 'Category' },
{ key: 'type',        label: 'Type',         render: v => <StatusBadge status={v} /> },
{ key: 'sales_price', label: 'Sales Price',  render: v => fmt(v) },
{ key: 'cost',        label: 'Cost',         render: v => fmt(v) },
];

return (
<div>
<PageHeader title="Products" subtitle="Manage your product catalog">
<button className="btn-primary" onClick={() => navigate('/products/new')} id="new-product-btn">
<Plus size={15} /> New Product
</button>
</PageHeader>

<div className="flex flex-col sm:flex-row gap-3 mb-4">
<div className="relative flex-1 max-w-sm">
<Search size={15} className="absolute left-3 top-1/2 -translate-y-1/2 text-gray-400" />
<input className="input pl-9" placeholder="Search products..." value={search} onChange={e => setSearch(e.target.value)} />
</div>
<div className="flex gap-1 p-1 bg-gray-100 dark:bg-gray-800 rounded-lg">
<button onClick={() => setView('list')} className={`btn-icon btn-sm ${view === 'list' ? 'bg-white dark:bg-gray-700 shadow-sm' : ''}`}><List size={15} /></button>
<button onClick={() => setView('kanban')} className={`btn-icon btn-sm ${view === 'kanban' ? 'bg-white dark:bg-gray-700 shadow-sm' : ''}`}><LayoutGrid size={15} /></button>
</div>
</div>

{view === 'list' ? (
<DataTable columns={cols} data={filtered} loading={loading} onRowClick={r => navigate(`/products/${r.id}`)} emptyMessage="No products yet." />
) : (
<div className="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-4">
{filtered.map(p => (
<div key={p.id} className="card p-4 cursor-pointer hover:shadow-md transition-shadow" onClick={() => navigate(`/products/${p.id}`)}>
<div className="w-full h-28 bg-gray-100 dark:bg-gray-800 rounded-lg mb-3 flex items-center justify-center text-3xl text-gray-300 dark:text-gray-600 overflow-hidden">
{p.image_url ? <img src={p.image_url} alt={p.name} className="w-full h-28 object-cover rounded-lg" /> : '📦'}
</div>
<p className="font-semibold text-sm text-gray-900 dark:text-gray-100 truncate">{p.name}</p>
<p className="text-xs text-gray-500 dark:text-gray-400">{p.category}</p>
<div className="flex items-center justify-between mt-2">
<StatusBadge status={p.type} />
<span className="text-xs font-semibold text-primary-600 dark:text-primary-400">₹{Number(p.sales_price).toLocaleString('en-IN')}</span>
</div>
</div>
))}
</div>
)}
</div>
);
}
5. Frontend Program – src/App.jsx (product route)
import { Routes, Route, Navigate } from 'react-router-dom';
import ProtectedRoute from './components/ProtectedRoute';
import Layout from './components/Layout';
import ProductList  from './pages/master/products/ProductList';

const STAFF = ['admin', 'accountant'];
const ALL   = ['admin', 'accountant', 'contact', 'user'];

export default function App() {
return (
<Routes>
<Route element={<ProtectedRoute roles={ALL}><Layout /></ProtectedRoute>}>
<Route path="/products"      element={<ProtectedRoute roles={STAFF}><ProductList /></ProtectedRoute>} />
</Route>
</Routes>
);
}
Result
Thus the frontend of the Urban Furniture accounting application was built using React, and the products received from the backend API were successfully displayed, searched and viewed using reusable components and routing.
