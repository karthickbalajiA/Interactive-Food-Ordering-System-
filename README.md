# 🍽️ Food Ordering System (C++)

## 📌 Overview
This is a console-based Food Ordering System developed using C++ and Object-Oriented Programming (OOP) concepts.  
It allows customers to browse menu items, manage a cart, place orders, and enables admins to manage menu and orders efficiently.

---

## 🚀 Features

### 👤 Customer
- Enter personal details
- View menu (Full / Veg / Non-Veg / Special / Combo)
- Add items to cart
- Edit cart (update, remove, clear)
- View bill with total price
- Place order
- Track order status
- Give ratings (1–5)

### 🔐 Admin
- Password-protected login
- View menu items
- Add new items (Normal / Special / Combo)
- Delete items
- View orders
- Update order status
- View customer reviews
- Calculate average rating

---

## 🧠 OOP Concepts Used
- Encapsulation – Data hiding inside classes  
- Inheritance – SpecialItem, ComboItem inherit from MenuItem  
- Polymorphism – Virtual function getPrice()  
- Abstraction – Simplified interface for operations  

---

## ⚙️ Additional Concepts
- Templates (showList)
- Operator Overloading (+)
- Exception Handling (try-catch)
- File Handling (ifstream, ofstream)
- STL (vector)

---

## 📂 File Structure
Project/
│── main.cpp  
│── ELproject.txt  
│── data.txt  
│── README.md  

---

## 📥 Input File Format (ELproject.txt)
Each line should follow:
id name description price type category discount

### Example:
1 Burger TastyBurger 120 Veg Normal 0  
2 Pizza CheesePizza 250 Veg Special 10  
3 Combo1 MealCombo 300 NonVeg Combo 15  

---

## ▶️ How to Run

### Compile
g++ main.cpp -o foodsystem

### Run
./foodsystem

---

## 📊 Order Status Flow
Placed → Preparing → OutForDelivery → Delivered

---

## ⚠️ Error Handling
- Invalid item ID handled using exceptions  
- File not found handling  
- Quantity validation  
- Order ID validation  

---

## ⭐ Functional Highlights
- Dynamic menu loading from file  
- Cart system with total calculation  
- Formatted bill generation  
- Review system stored in file  
- Average rating calculation  

---

## 🔐 Admin Login
Password: admin

---

## 🛠️ Future Improvements
- GUI version (Qt / Web)
- Database integration (MySQL)
- Online payment system
- User authentication
- Memory optimization using smart pointers

---

## 👨‍💻 Author
C++ Mini Project for learning OOP and system design.
