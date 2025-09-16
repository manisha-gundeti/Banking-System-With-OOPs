🏦 Banking System – OOPS in Python

📌 Project Overview

This project demonstrates a Banking System implemented using Object-Oriented Programming (OOP) concepts in Python.
It simulates real-world banking operations such as deposits, withdrawals, interest addition, and overdraft handling.

The project highlights how Encapsulation, Inheritance, and Polymorphism can be applied to solve business problems efficiently, making the code reusable, secure, and extendable.

🚀 Business Problem

Banks need to manage thousands of customer accounts efficiently. Customers may have:

  * Savings Account → earns interest, but no overdraft allowed.

  * Current Account → overdraft facility available, but no interest.

Without proper structure, banking systems often face issues like:

   * Code duplication

   * Difficult debugging

   * Lack of reusability and scalability

🛠️ OOPS Solution

The solution is built with three main classes:

1. BankAccount (Base Class)

   * Attributes: account_number, holder_name, __balance (private)

   * Methods: deposit(), withdraw(), get_balance()

2. SavingsAccount (Derived Class)

   * Inherits from BankAccount

   * Adds add_interest() method (5% interest rate by default)

3. CurrentAccount (Derived Class)

   * Inherits from BankAccount

   * Overrides withdraw() to allow overdrafts up to -5000

✅ Features Implemented

* Deposit money 💰

* Withdraw money 💸

* Add interest (Savings Account only) 📈

* Overdraft handling (Current Account only) 🏦

* Balance checking 📊

* Encapsulation for data security 🔒

📖 Example Scenarios (Q&A)

1. Ravi deposits 2000 in a Savings Account → New Balance = 2000

2. Sneha tries to withdraw 10000 with only 5000 → Transaction fails: Insufficient balance

3. Arjun adds interest on 10000 → New Balance = 10500

4. Priya withdraws 6000 from a Current Account with 2000 → Allowed (Overdraft used), New Balance = -4000

5. Meera’s private balance accessed directly → Error: AttributeError

6. Withdraw behaves differently in Savings vs Current Accounts → Demonstrates Polymorphism

🖥️ How to Run

Clone this repository:

git clone : (https://github.com/manisha-gundeti/Banking-System-With-OOPs/new/main?filename=README.md)
cd Banking-System-OOPS


Open the Jupyter Notebook:

jupyter notebook "Banking system-OOPS Project.ipynb"


Run the cells to test the project.

🎯 Concepts Covered

* Encapsulation → Secure balance with private variables

* Inheritance → Reuse base class features in derived classes

* Polymorphism → Same method behaves differently (withdraw for Savings vs Current)

* Exception Handling → Prevent invalid deposits/withdrawals

🔮 Future Enhancements

-> Add Loan Accounts and Fixed Deposits

-> Connect with a database for persistent storage

-> Build a GUI/Web App for real-world usage
 
 Author:

Manisha Gundeti | Passionate about OOPS & Real-World A
