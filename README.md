Bank Management System (Java + MySQL)

A Desktop-based Bank Management System developed using **Core Java (Swing + AWT) and MySQL (JDBC)**.

This project allows users to create accounts, login securely, and perform banking operations like deposit, withdrawal, fast cash, and balance enquiry.


## 📌 Features

- 🔐 User Signup (3-step registration process)
- 🔑 Secure Login with PIN
- 💰 Deposit Money
- 💸 Withdraw Money
- ⚡ Fast Cash
- 📊 Balance Enquiry
- 🗄 MySQL Database Connectivity using JDBC

---

## 🛠 Tech Stack

- Java (Core Java, Swing, AWT)
- JDBC
- MySQL
- IntelliJ IDEA
- MySQL Workbench


## 📂 Project Structure


Bank-Management-System/
│
├── src/
│ └── bank.management.system/
│ ├── BalanceEnquiry.java
│ ├── Con.java
│ ├── Deposit.java
│ ├── FastCash.java
│ ├── login.java
│ ├── main_Class.java
│ ├── mini.java
│ ├── Pin.java
│ ├── Signup.java
│ ├── Signup2.java
│ ├── Signup3.java
│ ├── Withdrawl.java
│
├── icon/
├── .gitignore
├── Bank Management System.iml


Update database credentials in Con.java

Connection c = DriverManager.getConnection(
    "jdbc:mysql://localhost:3306/bankmanagementsystem",
    "your_username",
    "your_password"
);



