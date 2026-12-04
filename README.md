# Data-structure-DS-

Data-structure assignments and example interactions. The sample sessions below are **illustrative**; they are included to help review the programs and were not captured from a program run.

## Programs

1. [Smart Library System](<U1%20:%201.Smart%20Library%20System>)
2. [Student Performance & Ranking Management System](<U1%20:%202.%20Student%20Performance%20%26%20Ranking%20Management%20System>)
3. [Bank Token Management System](<U2%20:%203.Bank%20Token%20Management%20System>)

## 1. Smart Library System — sample interaction

This example adds two books, displays them, sorts by ID, and displays the sorted list.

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

This example opens the bank token system, issues two tokens, displays the waiting customers, serves one, and returns to the main menu.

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
