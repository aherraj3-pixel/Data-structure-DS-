# Data-structure-DS-

Data-structure assignments and **illustrative sample interactions** for every program currently in this repository. These examples show expected console behavior; they were not captured by running the programs. For each new program, add its source-file link and a representative sample interaction here.

## Programs

1. [Smart Library System](<U1%20:%201.Smart%20Library%20System>)
2. [Student Performance & Ranking Management System](<U1%20:%202.%20Student%20Performance%20%26%20Ranking%20Management%20System>)
3. [Bank Token Management System](<U2%20:%203.Bank%20Token%20Management%20System>)
4. [Folder Management in Binary Trees](<P1%20:%20Folder%20management%20in%20binary%20trees>)
5. [File Management Using Binary Search Tree (BST)](<P2%20:%20File%20Management%20Using%20Binary%20Search%20Tree%20(BST)>)
6. [Smart Hospital Patient Record Management System](<P3%20:%20Smart%20Hospital%20Patient%20Record%20Management%20System>)
7. [E-Commerce Product Catalog & Inventory System](<P4%20:%20E-Commerce%20Product%20Catalog%20%26%20Inventory%20System>)

## 1. Smart Library System — sample interaction

This example adds two books, sorts by ID, and displays the sorted list.

```text
===== SMART LIBRARY =====
1. Add Book
2. Display Books
3. Search Book
4. Sort Books by ID
5. Exit
Enter your choice: 1
Enter Book ID: 102
Enter Book Title: Data Structures
Book Added!

===== SMART LIBRARY =====
1. Add Book
2. Display Books
3. Search Book
4. Sort Books by ID
5. Exit
Enter your choice: 1
Enter Book ID: 101
Enter Book Title: C++ Basics
Book Added!

===== SMART LIBRARY =====
1. Add Book
2. Display Books
3. Search Book
4. Sort Books by ID
5. Exit
Enter your choice: 4
Books sorted by ID (ascending)!

===== SMART LIBRARY =====
1. Add Book
2. Display Books
3. Search Book
4. Sort Books by ID
5. Exit
Enter your choice: 2
===== LIBRARY BOOKS =====

Book ID: 101
Book Title: C++ Basics

Book ID: 102
Book Title: Data Structures
```

## 2. Student Performance & Ranking Management System — sample interaction

This example adds two students and ranks them from highest to lowest marks.

```text
===== STUDENT MANAGEMENT SYSTEM =====
1. Add Student
2. Display Students
3. Search Student
4. Rank Students (Highest to Lowest Marks)
5. Exit
Enter your choice: 1
Enter Roll Number: 12
Enter Marks: 78
Student Added!

===== STUDENT MANAGEMENT SYSTEM =====
1. Add Student
2. Display Students
3. Search Student
4. Rank Students (Highest to Lowest Marks)
5. Exit
Enter your choice: 1
Enter Roll Number: 15
Enter Marks: 92
Student Added!

===== STUDENT MANAGEMENT SYSTEM =====
1. Add Student
2. Display Students
3. Search Student
4. Rank Students (Highest to Lowest Marks)
5. Exit
Enter your choice: 4
===== STUDENT RANKING (Highest to Lowest Marks) =====
Rank 1 -> Roll Number: 15  Marks: 92
Rank 2 -> Roll Number: 12  Marks: 78
```

## 3. Bank Token Management System — sample interaction

This example issues two tokens, displays the waiting customers, serves one, and returns to the main menu.

```text
========== MAIN MENU ==========
1. Queue  - Serve customers in token order
2. Stack  - Service history (latest first)
3. Bank Token System (menu-driven)
4. Exit
Enter your option: 3

===== BANK TOKEN SYSTEM =====
1. Issue Token
2. Display Tokens
3. Serve Customer
4. Exit
Enter your choice: 1
Enter Token Number: 201
Token Issued!

===== BANK TOKEN SYSTEM =====
1. Issue Token
2. Display Tokens
3. Serve Customer
4. Exit
Enter your choice: 1
Enter Token Number: 202
Token Issued!

===== BANK TOKEN SYSTEM =====
1. Issue Token
2. Display Tokens
3. Serve Customer
4. Exit
Enter your choice: 2
===== WAITING CUSTOMERS =====
Token: 201
Token: 202

===== BANK TOKEN SYSTEM =====
1. Issue Token
2. Display Tokens
3. Serve Customer
4. Exit
Enter your choice: 3
Serving Token: 201

===== BANK TOKEN SYSTEM =====
1. Issue Token
2. Display Tokens
3. Serve Customer
4. Exit
Enter your choice: 4
Returning to main menu...
```

## 4. Folder Management in Binary Trees — program output

The program builds a fixed folder tree, displays it in preorder, then searches for an existing and a missing folder.

```text
Folder Structure (Preorder): Main Documents Assignments Notes Pictures 

Searching for Notes: Folder found!
Searching for Videos: Folder not found!
```

## 5. File Management Using Binary Search Tree (BST) — sample interaction

The program starts with four default files. This example displays them alphabetically and exits.

```text
===== File Management using BST =====
1. Insert a file
2. Search a file
3. Display files in alphabetical order
4. Exit
Enter your choice: 3
Files in Alphabetical Order: Assignment Notes Project Report 

===== File Management using BST =====
1. Insert a file
2. Search a file
3. Display files in alphabetical order
4. Exit
Enter your choice: 4
Exiting program...
```

## 6. Smart Hospital Patient Record Management System — sample interaction

This example registers a patient, searches for that patient's ID, and exits.

```text
===== Smart Hospital Management System =====
1. Register Patient
2. Search Patient (by ID)
3. Display All Patients
4. Delete Patient
5. Show Hash Table
6. Exit
Enter your choice: 1
Enter Patient ID: 101
Enter Patient Name: Asha Patel
Enter Age: 20
Enter Disease: Flu
Patient registered successfully!

===== Smart Hospital Management System =====
1. Register Patient
2. Search Patient (by ID)
3. Display All Patients
4. Delete Patient
5. Show Hash Table
6. Exit
Enter your choice: 2
Enter Patient ID to search: 101

Patient Found!
Patient ID : 101
Name       : Asha Patel
Age        : 20
Disease    : Flu

===== Smart Hospital Management System =====
1. Register Patient
2. Search Patient (by ID)
3. Display All Patients
4. Delete Patient
5. Show Hash Table
6. Exit
Enter your choice: 6
Exiting program...
```

## 7. E-Commerce Product Catalog & Inventory System — sample interaction

This example selects chaining, adds a product, searches for it, and exits.

```text
=== E-Commerce Product Catalog & Inventory System ===
Select collision resolution technique:
1. Chaining
2. Open Addressing (Linear Probing)
Enter your choice (1 or 2): 1

--- E-Commerce Inventory System [Chaining] ---
1. Add Product
2. Search Product
3. Update Product
4. Remove Product
5. Display All Products
6. Display Hash Table
7. Exit
Enter your choice: 1
Enter Product ID: 1001
Enter Product Name: Keyboard
Enter Product Price: 49.99
Enter Available Quantity: 5
Product added successfully!

--- E-Commerce Inventory System [Chaining] ---
1. Add Product
2. Search Product
3. Update Product
4. Remove Product
5. Display All Products
6. Display Hash Table
7. Exit
Enter your choice: 2
Enter Product ID to search: 1001

Product Found!
Product ID   : 1001
Product Name : Keyboard
Price        : 49.99
Quantity     : 5

--- E-Commerce Inventory System [Chaining] ---
1. Add Product
2. Search Product
3. Update Product
4. Remove Product
5. Display All Products
6. Display Hash Table
7. Exit
Enter your choice: 7
Exiting program...
```
