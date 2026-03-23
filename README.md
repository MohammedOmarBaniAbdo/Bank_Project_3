# Advanced Bank Management System (C++)

A console-based advanced bank management system built using C++.

## Description
This project simulates a banking system with user authentication and permission control.

It allows managing client accounts, performing financial transactions, and controlling user access levels using a role-based system.

## Features

### Client Management
- View all clients
- Add new clients
- Search for a client by account number
- Update client information
- Delete client

### Transactions
- Deposit money
- Withdraw money
- Display total balances

### User Management
- Login system (Username & Password)
- Add new users
- Delete users
- Update user information
- Search for users

### Permissions System
- Full access (Admin)
- Custom permissions using bitwise operations:
  - View clients
  - Add clients
  - Delete clients
  - Update clients
  - Find clients
  - Transactions
  - Manage users

## Technologies Used
- C++
- File Handling (fstream)
- STL (vector, string)
- Templates (generic data loading)
- Bitwise operations (permissions system)

## How It Works
- Client data is stored in: `Project3.txt`
- User data is stored in: `Users.txt`
- Each record is saved in one line using a delimiter (#//#)
- The system reads and updates files dynamically

## How to Run

Compile:

g++ main.cpp -o app

Run:

./app

## Author
Mohammed Omar Bani Abdo  
Software Engineering Student
