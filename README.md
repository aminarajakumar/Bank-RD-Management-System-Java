# Bank RD Management System

## Overview
The Bank RD Management System is a Java console application developed using Object-Oriented Programming (OOP) concepts. The application validates customer information, calculates recurring deposit maturity amount, and demonstrates exception handling with custom validation.

---

## Features

- Customer data validation
- Monthly deposit input
- Tenure selection (5 or 10 years)
- Age validation
- Gender validation
- Interest calculation
- Maturity amount calculation
- Custom exception handling
- Layered architecture (Main, Service, Account, Exception)

---

## Technologies Used

- Java
- Eclipse IDE
- OOP Concepts
- Exception Handling

---

## Project Structure

```
Bank
│
├── src
│   ├── com.wipro.bank.acc
│   │      ├── Account.java
│   │      └── RDAccount.java
│   │
│   ├── com.wipro.bank.service
│   │      └── BankService.java
│   │
│   ├── com.wipro.bank.exception
│   │      └── BankValidationException.java
│   │
│   └── com.wipro.bank.main
│          └── Main.java
```

---

## Input

- Monthly Deposit
- Tenure (5 or 10 years)
- Age
- Gender

Example:

```
Enter Monthly Deposit: 1000
Enter Tenure (5 or 10): 5
Enter Age: 19
Enter Gender (Male/Female): Female
```

---

## Sample Output

```
Total Deposit : 60000.0
Interest      : 30600.0
Maturity Amt  : 90600.0
```

---

## Concepts Implemented

- Classes and Objects
- Packages
- Encapsulation
- Inheritance
- Method Calling
- Exception Handling
- Custom Exceptions
- Validation
- Java Console Application

---

## Future Enhancements

- GUI using JavaFX or Swing
- Database integration using JDBC
- Customer account management
- Multiple deposit schemes
- Transaction history

---


