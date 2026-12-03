<div align="center">

# 🧶 HandMade

### An e-commerce platform celebrating Tunisian craftsmanship

*Built during a full stack internship at Wind Consulting and delivered to the client*

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Sequelize](https://img.shields.io/badge/Sequelize-52B0E7?style=for-the-badge&logo=sequelize&logoColor=white)

🏢 **Wind Consulting, Mahdia** · 📅 **June – August 2024** · ✅ **Delivered to the client**

</div>

---

## 📖 Overview

HandMade is an online marketplace dedicated to Tunisian handcrafted products. It lets customers browse a catalogue, discover products, fill a cart and place orders, while the backend manages users, products, orders and transactions through a REST API.

## ✨ Features

| | Feature |
|---|---|
| 🛍️ | Product catalogue and detailed product pages |
| 🛒 | Shopping cart |
| 💳 | Complete checkout flow |
| 👤 | Customer account area |
| 🔌 | REST API for users, products, orders and transactions |

## 💼 My contribution

I worked on both sides of the application during my internship:

- **Frontend:** built the React.js interface: catalogue, product pages, cart, checkout flow and customer area
- **Backend:** designed the Node.js and Express.js backend and its REST API for users, products, orders and transactions
- **Data:** modeled the relational database with Sequelize and MySQL
- **Quality:** carried out functional testing and fixed the issues found before delivering the platform to the client

## 🏗️ Architecture

```mermaid
flowchart LR
    A[React client] <-->|REST API| B[Express server]
    B <-->|Sequelize| C[(MySQL)]
```

## 🛠️ Tech stack

| Layer | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js, Express.js |
| Database | MySQL |
| ORM | Sequelize |

## 🚀 Getting started

```bash
# 1. Install dependencies in the backend and frontend folders
npm install

# 2. Create a MySQL database and add a .env file in the backend
#    folder with your own database credentials (never commit it)

# 3. Start the backend, then the frontend
npm start
```

## ⚠️ Notice

This project was developed during an internship. It contains no client data, credentials or real customer information, and any data shown is fictional.

