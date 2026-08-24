# Bank Management Application

A console-based Bank Management Application developed in C++ to simulate core banking operations using Object-Oriented Programming (OOP) and file handling.

## 📌 Project Description

The Bank Management Application allows users to manage customer bank accounts and perform basic banking operations through a simple menu-driven console interface.

The application uses Object-Oriented Programming concepts to organize account-related data and operations. File handling is used to store account information persistently so that records remain available after the application is closed.

## ✨ Features

* Create a new bank account
* Display all customer accounts
* Deposit money
* Withdraw money
* Check account balance
* Store account information permanently using file handling
* Menu-driven console interface
* Prevent duplicate account numbers
* Validate deposit and withdrawal amounts
* Prevent withdrawals greater than the available balance

## 🛠️ Technologies Used

* **Programming Language:** C++
* **Concepts:** Object-Oriented Programming (OOP)
* **Data Storage:** File Handling
* **Data Structure:** STL Vector
* **Interface:** Console-based

## 🧱 OOP Concepts Used

This project demonstrates several important Object-Oriented Programming concepts:

* **Class and Objects** – `BankAccount` class represents a customer bank account.
* **Encapsulation** – Account data members are kept private and accessed through member functions.
* **Constructor** – Used to initialize account information.
* **Member Functions** – Used to perform operations such as deposit and withdrawal.
* **Abstraction** – Banking operations are implemented through simple functions for the user.

## 👤 Account Information

The application stores the following information:

| Field          | Description                                  |
| -------------- | -------------------------------------------- |
| Account Number | Unique identification number for the account |
| Customer Name  | Name of the account holder                   |
| Account Type   | Savings or Current                           |
| Balance        | Current account balance                      |

## 💰 Banking Operations

### Create Account

Creates a new customer account with an account number, customer name, account type, and initial deposit.

### Deposit

Adds money to an existing account and updates the account balance.

### Withdraw

Allows the customer to withdraw money only when the requested amount is valid and does not exceed the available balance.

### Balance Check

Displays the current balance and basic account information for a selected account.

### Display Accounts

Displays all stored customer accounts in a formatted table.

## 💾 File Handling

Account information is stored in:

```text
accounts.txt
```

The application loads saved accounts when it starts and updates the file after account creation, deposits, and withdrawals.

This provides persistent storage of customer records.

## ▶️ How to Run

### Using g++

Compile the program:

```bash
g++ main.cpp -o bank_management
```

Run the application:

```bash
./bank_management
```

### Using Clang++ on macOS

Compile:

```bash
clang++ main.cpp -o bank_management
```

Run:

```bash
./bank_management
```

### Windows

After compiling, run:

```bash
bank_management.exe
```

## 📋 Application Menu

The application provides the following menu:

```text
============================================
          BANK MANAGEMENT APPLICATION
============================================
1. Create Account
2. Display All Accounts
3. Deposit Money
4. Withdraw Money
5. Check Balance
6. Exit
============================================
Enter your choice:
```

## 🎯 Expected Outcome

The project provides a functional console-based banking system capable of creating accounts, performing deposits and withdrawals, checking balances, displaying customer records, and maintaining persistent account information using file handling.

## 👨‍💻 Author

Internship Project – Task 2
