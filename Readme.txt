# 🏦 Banking System Project

![Java](https://img.shields.io/badge/Java-21-blue) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.0.3-green) ![MySQL](https://img.shields.io/badge/MySQL-8.0-yellow) ![Maven](https://img.shields.io/badge/Maven-3.9-red)

A beginner-friendly **Banking System backend application** built with **Spring Boot, Spring Data JPA, and Thymeleaf**.  
Simulates a simple banking system where users can **create accounts, deposit, withdraw, and delete accounts** via a minimal but functional UI.

---

## ✨ Features

- **Create Account:** Add users with account holder name and initial balance.  
- **View Accounts:** Display all accounts with details.  
- **Deposit Money:** Increase account balance.  
- **Withdraw Money:** Decrease balance (cannot go negative).  
- **Delete Account:** Remove accounts completely.  
- **Simple UI:** Frontend with **Thymeleaf & Bootstrap**, colorful buttons.

---

## 🛠 Tech Stack

- **Backend:** Java, Spring Boot  
- **Frontend:** Thymeleaf, HTML, Bootstrap  
- **Database:** MySQL  
- **ORM:** Spring Data JPA (Hibernate)  
- **Tools:** IntelliJ IDEA, Maven  

---

## 📂 Project Structure
banking_system/
├─ src/
│ ├─ main/java/com/bank/banking_system/
│ │ ├─ controller/ ← REST controllers
│ │ ├─ entity/ ← JPA entities (Account)
│ │ ├─ repository/ ← Spring Data JPA repositories
│ │ └─ service/ ← Business logic (Service layer)
│ └─ main/resources/templates/
│ └─ index.html ← Frontend UI
├─ pom.xml ← Maven dependencies
└─ .gitignore ← Ignore build/IDE files