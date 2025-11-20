# 🍽️ Food Ordering System – Full Stack Java & MySQL Project

## 📌 Project Overview

This is a full-stack backend project built from scratch using **Java Core**, **JDBC**, **Servlets**, and **MySQL**. It simulates an online food ordering platform where users can register, browse restaurants, view menus, place orders, and track their order history. The backend is designed to be modular and scalable with a relational database structure.

---

## 🧰 Technologies Used

- **Java Core** – Business logic and object models
- **JDBC (Java Database Connectivity)** – Interaction with MySQL database
- **Servlets** – Backend request/response handling
- **MySQL** – Relational database management
- **HTML/CSS** (if used for UI)

## Project Features

* User registration and login
* Restaurant listing and viewing
* Menu display for each restaurant
* Add to cart functionality using HttpSession
* Order placement with backend processing
* Order history viewing through SQL JOIN queries
* Complete database-driven architecture

## Database Design (MySQL Schema)

Users Table
Fields: user_id, name, email, password

Restaurants Table
Fields: restaurant_id, restaurant_name, address

Menu Items Table
Fields: item_id, restaurant_id, item_name, price

Orders Table
Fields: order_id, user_id, order_date, total_amount

Order Items Table
Fields: order_item_id, order_id, item_id, quantity, price

## System Workflow

1. User registers or logs in.
2. User selects a restaurant.
3. Application loads menu items for that restaurant from the database.
4. User adds items to the cart, maintained using HttpSession.
5. User performs checkout and places an order.
6. Order details are stored in the orders and order_items tables.
7. User can view order history using JOIN-based queries.

## Backend Architecture

Servlets

* LoginServlet
* RegisterServlet
* RestaurantServlet
* MenuServlet
* CartServlet
* OrderServlet
* OrderHistoryServlet

DAO Layer
Handles database operations using JDBC.
Example: UserDAO, RestaurantDAO, OrderDAO

Models
Java classes representing objects such as User, Restaurant, Item, CartItem, and Order.

## Key Highlights

* Designed an end-to-end food ordering workflow similar to real-world food delivery applications.
* Implemented session management for handling user-specific cart data.
* Used foreign keys and normalization in MySQL to maintain data integrity.
* Practiced core development concepts such as MVC, CRUD operations, SQL joins, and transactions.
* Built a complete backend system fully integrated with Java and MySQL.

