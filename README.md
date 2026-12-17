<div align="center">

# 🛍️ E-Commerce Shopify

### A Modern Full-Stack E-Commerce Website

<img src="https://img.shields.io/badge/React.js-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
<img src="https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
<img src="https://img.shields.io/badge/Express.js-API-000000?style=for-the-badge&logo=express&logoColor=white" />
<img src="https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white" />
<img src="https://img.shields.io/badge/Bootstrap-UI-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white" />

**[🎬 Watch Video Demo](https://drive.google.com/file/d/1fQ6K3koglrCEzCBmpTL7Q1b4klYgCm5Y/view?usp=sharing)** ·

</div>

---

## 📑 Table of Contents

- [About the Project](#-about-the-project)
- [Key Features](#-key-features)
- [Screenshots](#️-screenshots)
- [Tech Stack](#️-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#️-getting-started)
- [Database Configuration](#️-database-configuration)
- [Project Objectives](#-project-objectives)
- [Future Improvements](#-future-improvements)
- [Developer](#-developer)

---

## 📌 About the Project

**E-Commerce Shopify** is a modern, responsive full-stack e-commerce website inspired by professional online shopping platforms. It offers a clean and smooth shopping experience with reusable components, product pages, category-based sections and an admin area.

The frontend is built with **React.js** and the backend with **Node.js**, with **MongoDB Atlas** planned for cloud database connectivity. The project demonstrates component-based architecture, API integration and responsive UI development.

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🏠 Attractive Homepage | Modern introduction to the online store |
| 📱 Responsive Design | Layout that adapts to different screen sizes |
| 🛒 Product Browsing | Product pages, categories and collections |
| 🧩 Reusable Components | Organized React frontend architecture |
| 🔐 Admin Section | Separate area for administration |
| 🧭 Easy Navigation | Smooth routing between pages |
| 🔗 API Integration | Communication with the backend using Axios |
| 🗄️ Database Setup | MongoDB Atlas configuration |

---

## 🖼️ Screenshots

### 🏠 Home Page
The homepage provides an attractive introduction to the online store.

![Home Page](Frontend/screenshots/home.png)

### ℹ️ About Us Page
Learn more about the store.

![About Us](Frontend/screenshots/aboutus.png)

### 🛍️ Catalog Page
Explore products and shopping categories.

![Catalog](Frontend/screenshots/catalog.png)

### 🛒 Collection Page
Browse different product collections.

![Collection](Frontend/screenshots/colllection.png)

### 🏷️ Sale Page
Discover products available on sale.

![Sale](Frontend/screenshots/sale.png)

### 👤 Account Page
User account interface and related sections.

![Account](Frontend/screenshots/account.png)

---

## 🛠️ Tech Stack

### Frontend

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling |
| JavaScript | Interactive functionality |
| React.js | Component-based UI |
| Bootstrap 5 | Responsive design |
| React Bootstrap | UI components |
| React Router DOM | Page navigation |
| Axios | API communication |
| Vite | Development server and build tool |
| React Icons | Icons |

### Backend

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js | Backend framework |
| MongoDB Atlas | Cloud database |
| Mongoose | Object data modeling |

### Tools

`Visual Studio Code` · `Git & GitHub` · `Postman` · `MongoDB Atlas` · `npm`

---

## 📂 Project Structure

```text
E-Commerce-Shopify/
├── Backend/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── package.json
│
├── Frontend/
│   ├── public/
│   │   ├── images/
│   │   │   ├── about/
│   │   │   ├── best/
│   │   │   ├── blog/
│   │   │   ├── brand/
│   │   │   ├── catalog/
│   │   │   ├── collection/
│   │   │   ├── deals/
│   │   │   ├── gift/
│   │   │   ├── items/
│   │   │   └── most-viewed/
│   │   └── screenshots/
│   │
│   ├── src/
│   │   ├── Admin/
│   │   │   ├── pages/
│   │   │   └── ui/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── ui/
│   │   ├── App.css
│   │   ├── App.jsx
│   │   └── main.jsx
│   │
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) and npm
- Git
- A MongoDB Atlas account

### 1. Clone the Repository

```bash
https://github.com/nirmaldholu4/Final-Project
```

### 2. Run the Frontend

```bash
cd Frontend
npm install
npm run dev
```

Open the localhost URL shown in your terminal.

### 3. Set Up the Backend

Open a new terminal in the project root:

```bash
cd Backend
npm install
```

### 4. Configure Environment Variables

Create a `.env` file inside the `Backend` folder:

```env
PORT=5000
MONGO_URI=your_mongodb_atlas_connection_string
```

### 5. Start the Backend

```bash
npm start
```

> **Note:** Use the start command configured in `Backend/package.json`.

---

## 🗄️ Database Configuration

1. Create a MongoDB Atlas account.
2. Create a new cluster.
3. Create a database user.
4. Configure network access.
5. Copy the connection string.
6. Add it to `MONGO_URI` in your `.env` file.

> ⚠️ **Security Note:** Never upload database passwords, API keys or `.env` files to GitHub.

---

## 🎯 Project Objectives

- Develop a full-stack e-commerce website
- Understand React.js and component-based development
- Create reusable UI components
- Build responsive layouts
- Understand frontend and backend communication
- Learn REST API integration and database connectivity
- Improve practical web development skills

---

## 🚀 Future Improvements

- [ ] User registration and login
- [ ] Product search and filtering
- [ ] Shopping cart management
- [ ] Wishlist
- [ ] Secure online payments
- [ ] Order management
- [ ] Admin product management
- [ ] User profile management
- [ ] Improved database integration

---

## 👩‍💻 Developer

**nirmal dholu**
🎓 BCA Student · 💻 Full Stack Developer Learner

🔗 [GitHub Profile](https://github.com/nirmaldholu4) ·

---

## ❤️ Acknowledgement

This project is part of my practical learning journey in full-stack web development. Through it, I aim to improve my frontend development, backend programming, database management and real-world application development skills.

---

<div align="center">

### ⭐ Thank You for Visiting!

If you like this project, please give it a star on GitHub.

Made with ❤️ by **Nirmal Dholu**

</div>
