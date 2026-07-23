# 🚀 InternGrow C++ Programming Track

Welcome to the **InternGrow C++ Programming Track** - a comprehensive collection of professional-grade C++ applications demonstrating advanced object-oriented programming concepts and design patterns.

## 📋 Project Overview

This repository contains **three complete C++ projects** built as part of the InternGrow internship program, showcasing real-world applications with robust functionality, user management, and data persistence.

---

# 📁 PROJECT 1: 🎓 Automated Semester CGPA Planner

## Overview

The **Automated Semester CGPA Planner** is an intelligent academic performance tracking application that empowers students to monitor, analyze, and optimize their cumulative GPA across multiple semesters. Built with robust OOP principles, this system provides comprehensive tools for academic planning and performance visualization.

## ✨ Key Features

### Core Functionality
- 📚 **Multi-Semester Management** - Add and manage academic data across unlimited semesters
- 📊 **Automatic CGPA Calculation** - Real-time cumulative GPA calculation on 4.0 scale
- 📈 **Performance Tracking** - Monitor individual course grades and credits
- 🎯 **GPA Goal Planning** - Calculate minimum required GPA for target CGPA achievement
- 💾 **Data Persistence** - Automatically save and load semester data

### Grade Tracking
```
A+  = 4.0 (90-100)
A   = 3.9 (85-89)
A-  = 3.7 (80-84)
B+  = 3.3 (75-79)
B   = 3.0 (70-74)
B-  = 2.7 (65-69)
C+  = 2.3 (60-64)
C   = 2.0 (55-59)
D   = 1.0 (40-54)
F   = 0.0 (Below 40)
```

## 🎮 User Interface

### Main Menu Options:
1. **Add Semester** - Create new semester with courses
2. **View CGPA Report** - Display comprehensive performance analysis
3. **Calculate Minimum GPA Needed** - Determine required performance (UPGRADE)
4. **Exit** - Close application

## 🏗️ Technical Architecture

### Classes & Methods

**Semester Class:**
- Stores semester number and course list
- Calculates semester GPA
- Manages individual course data

**Course Class:**
- Holds course information (name, credits, grade)
- Grade-to-point conversion
- Credit-weighted calculation

**CGPAPlanner Class:**
- Main controller class
- Manages multiple semesters
- Calculates overall CGPA
- Handles file I/O operations
- Provides statistical analysis

## 🚀 Compilation & Usage

### Compile:
```bash
g++ -std=c++11 main.cpp -o cgpa_planner
```

### Run:
```bash
./cgpa_planner
```

## 💡 Use Cases

| Use Case | Benefit |
|----------|---------|
| **Academic Planning** | Plan courses strategically to maintain/improve CGPA |
| **Scholarship Tracking** | Monitor GPA requirements for scholarships |
| **Career Preparation** | Track academic standing for job applications |
| **Performance Analysis** | Identify strengths and improvement areas |
| **Progress Monitoring** | See growth trajectory across semesters |

## 🔒 Data Storage

- **Storage Method:** Text file based
- **Data Preserved:** Semester data, courses, grades, calculations
- **Automatic Saving:** Data saved after each operation
- **Portability:** Can easily transfer data files between systems

---

# 📁 PROJECT 2: 🏦 Object-Oriented Banking Engine

## Overview

The **Object-Oriented Banking Engine** is a sophisticated financial management system that demonstrates enterprise-level software design patterns and advanced C++ capabilities. This comprehensive banking platform showcases polymorphism, inheritance, and encapsulation through a fully functional multi-customer, multi-account banking system.

## ✨ Key Features

### Banking Operations
- 👥 **Multi-Customer Management** - Register and manage multiple customers
- 💰 **Multiple Account Types** - Support for Savings, Checking, and Credit accounts
- 💳 **Financial Transactions** - Deposit and withdrawal operations with validation
- 📊 **Transaction History** - Complete audit trail of all account activities
- 💹 **Automated Financial Calculations** - Monthly charges, interest, and fees
- 🔍 **Comprehensive Reporting** - Bank summary and individual account details
- 🎯 **Polymorphic Architecture** - Advanced OOP design with account type variations (UPGRADE)

### Account Types

**Savings Account:**
- Earns interest on balance
- Limited monthly withdrawals
- Ideal for long-term savings

**Checking Account:**
- Monthly maintenance fees
- Unlimited transactions
- Practical for daily use

**Credit Account:**
- Credit line based operations
- Interest on outstanding balance
- Monthly payment requirements

## 🎮 User Interface

### Main Menu (Bank Level)
```
1. Register New Customer
2. Select Customer
3. View Bank Summary
4. Exit
```

### Customer Menu (Customer Level)
```
1. Create New Account
2. Select Account
3. View All My Accounts
4. Back to Main Menu
```

### Account Menu (Account Level)
```
1. Deposit Money
2. Withdraw Money
3. View Account Details
4. View Transaction History
5. Apply Monthly Charges/Interest
6. Back to Customer Menu
```

## 🏗️ Technical Architecture

### Class Hierarchy

```
Bank
├── Customer (Multiple customers)
│   ├── Account (Multiple accounts per customer)
│   │   ├── SavingsAccount
│   │   ├── CheckingAccount
│   │   └── CreditAccount
│   └── Account Data
└── Bank Summary
```

### Core Classes

**Bank Class:**
- Customer registration and management
- Bank-wide reporting
- System initialization and control

**Customer Class:**
- Customer profile management
- Account ownership tracking
- Customer-specific operations

**Account Class (Base):**
- Transaction management
- Balance tracking
- Basic account operations
- Virtual methods for account-specific behavior

**SavingsAccount Class:**
- Interest calculation logic
- Withdrawal limitations
- Balance growth tracking

**CheckingAccount Class:**
- Monthly fee application
- Transaction frequency tracking
- Daily overdraft protection

**CreditAccount Class:**
- Credit line management
- Interest on outstanding balance
- Payment tracking

**Transaction Class:**
- Timestamp recording
- Transaction type (Deposit/Withdrawal)
- Amount and balance tracking
- Complete audit trail

## 💰 Financial Operations

### Deposit Process
1. Select account
2. Enter deposit amount
3. System validates amount
4. Transaction recorded
5. Balance updated
6. Confirmation displayed

### Withdrawal Process
1. Select account
2. Enter withdrawal amount
3. System validates:
   - Sufficient balance
   - Account-specific limits
   - Credit line (for credit accounts)
4. Transaction processed
5. Balance updated
6. Confirmation or rejection displayed

## 📊 Reporting Features

### Bank Summary Report
- Total customers in system
- Total accounts managed
- Overall bank assets
- Account type distribution
- Transaction volume statistics

### Customer View
- All customer accounts
- Individual account balances
- Account type information
- Aggregated customer wealth

### Account Details
- Account type and number
- Current balance
- Account holder name
- Account status
- Interest/fee information

### Transaction History
- Complete list of all transactions
- Transaction timestamps
- Transaction types (Deposit/Withdrawal)
- Amounts and resulting balances
- Chronological ordering

## 🚀 Compilation & Usage

### Compile:
```bash
g++ -std=c++11 main.cpp -o banking_engine
```

### Run:
```bash
./banking_engine
```

## 💡 Practical Applications

| Application | Use Case |
|------------|----------|
| **Banking System** | Backend for small/medium banks |
| **Educational Tool** | Learn OOP and design patterns |
| **Financial Modeling** | Test banking algorithms |
| **Account Management** | Multi-account household finance |
| **Transaction Tracking** | Personal financial audit |

---

# 📁 PROJECT 3: 🔐 Secure User Authentication System

## Overview

The **Secure User Authentication System** is an enterprise-grade user management and security platform that demonstrates best practices in user authentication, password security, and account protection. This comprehensive system showcases practical security implementations while maintaining clean object-oriented design principles.

## ✨ Key Features

### Authentication & Security
- 👤 **User Registration** - Secure account creation with validation
- 🔒 **User Login** - Robust authentication with password verification
- 🛡️ **Account Lockout** - Protection against brute force attacks (UPGRADE)
- ✔️ **Password Validation** - Strong password requirements enforcement
- 📝 **Username Validation** - Format and constraint checking
- 👨‍💼 **Admin Functions** - User management capabilities
- 💾 **Persistent Storage** - File-based credential management
- 🔄 **Session Management** - User state tracking

### Security Features

**Strong Password Requirements:**
- ✓ Minimum 6 characters
- ✓ At least 1 digit (0-9)
- ✓ Support for special characters
- ✓ Case-sensitive validation

**Username Requirements:**
- ✓ 4-20 characters long
- ✓ Alphanumeric characters only
- ✓ Underscore allowed
- ✓ No spaces or special characters

**Account Protection:**
- ✓ Account lockout after failed attempts
- ✓ Failed login attempt tracking
- ✓ Automatic account recovery
- ✓ Admin override capabilities

## 🎮 User Interface

### Main Menu
```
1. Register New User
2. Login
3. View All Users (Admin)
4. Delete User
5. Exit
```

### Registration Process
```
Step 1: Enter desired username
Step 2: Username validated
Step 3: Enter password
Step 4: Password validated
Step 5: Account created successfully
```

### Login Process
```
Step 1: Enter username
Step 2: Check account status (not locked)
Step 3: Enter password
Step 4: Verify password
Step 5: Grant or deny access
```

## 🏗️ Technical Architecture

### Class Design

**User Class:**
- Username and password storage
- Account status management
- Failed login attempt tracking
- Account lockout handling
- User profile information

**AuthenticationSystem Class:**
- User registration logic
- Login verification
- Password validation
- Username format checking
- File I/O operations
- Admin operations
- Account lockout management

### Key Methods

**Registration:**
- Validate username format
- Check username availability
- Validate password strength
- Hash and store credentials
- Prevent duplicate accounts

**Login:**
- Verify username exists
- Check account lock status
- Validate password
- Track failed attempts
- Update session state
- Lock account if threshold reached

**Validation:**
- Username format checker
- Password strength evaluator
- Character set validator
- Length requirement checker

## 🔒 Security Implementation

### Password Handling
```
Input Password → Validation → Storage
                    ↓
          Minimum 6 characters
          At least 1 digit
          Special chars allowed
```

### Account Lockout Mechanism
```
Failed Login Attempt Counter
        ↓
3 failed attempts → Account Locked
        ↓
Admin unlock or time-based recovery
```

## 🚀 Compilation & Usage

### Compile:
```bash
g++ -std=c++11 main.cpp -o auth_system
```

### Run:
```bash
./auth_system
```

## 💡 Usage Examples

### Example 1: New User Registration
```
Menu Option: 1 (Register New User)
Username: john_doe
Status: ✓ Valid username (8 chars, alphanumeric)
Password: SecurePass123
Status: ✓ Valid password (13 chars, contains digit)
Result: User registered successfully!
```

### Example 2: Successful Login
```
Menu Option: 2 (Login)
Username: john_doe
Password: SecurePass123
Status: ✓ Password correct
Result: Login successful! Welcome john_doe
```

### Example 3: Failed Login with Account Lockout
```
Menu Option: 2 (Login)
Username: john_doe
Attempt 1: Wrong password ✗
Attempt 2: Wrong password ✗
Attempt 3: Wrong password ✗
Result: Account locked due to security concerns
Admin unlock required to restore access
```

---

## 🛠️ Technology Stack (All Projects)

- **Language:** C++ (C++11 and later)
- **Paradigm:** Object-Oriented Programming (OOP)
- **Data Storage:** File-based persistence
- **Compilation:** Standard C++ compiler (g++, clang, MSVC)

---

## 🚀 Getting Started

### Prerequisites
- C++ compiler (GCC 4.9+, Clang 3.5+, or MSVC 2013+)
- Basic terminal/command line knowledge

### Compilation & Execution

#### For CGPA Planner:
```bash
cd "automated semesterCGPAplanner"
g++ -std=c++11 main.cpp -o cgpa_planner
./cgpa_planner
```

#### For Banking Engine:
```bash
cd "Banking Engine"
g++ -std=c++11 main.cpp -o banking_engine
./banking_engine
```

#### For Authentication System:
```bash
cd "secure user authentication system"
g++ -std=c++11 main.cpp -o auth_system
./auth_system
```

---

## 📊 Key OOP Concepts Demonstrated

✨ **Encapsulation** - Private data members with public interfaces  
✨ **Inheritance** - Class hierarchies for code reuse  
✨ **Polymorphism** - Virtual functions and dynamic dispatch  
✨ **Abstraction** - Abstract data types and interfaces  
✨ **File I/O** - Data persistence and file handling  
✨ **STL Containers** - Vectors, strings, and collections  

---

## 📚 Project Structure

```
InternGrow_CPP_Programming_Track/
│
├── automated semesterCGPAplanner/
│   ├── main.cpp
│   └── InternGrow_Task1_CGPAPlanner.h
│
├── Banking Engine/
│   ├── main.cpp
│   └── InternGrow_Task4_BankingEngine.h
│
├── secure user authentication system/
│   ├── main.cpp
│   └── InternGrow_Task2_Authentication.h
│
└── InternGrow_Cpp_Programming_Track.pdf
```

---

## 🎓 Learning Outcomes

By exploring these projects, you'll gain understanding of:

1. **Design Patterns** - Real-world software design principles
2. **Data Structure Implementation** - Building efficient data structures
3. **User Management** - Handling multiple users and their data
4. **Security Basics** - Authentication and data validation
5. **File Handling** - Reading and writing persistent data
6. **Code Organization** - Structuring large C++ projects
7. **User Interface Design** - Creating interactive CLI applications

---

## 🔧 Customization & Extension Ideas

### CGPA Planner Extensions:
- Add weighted course requirements
- Implement course prerequisites tracking
- Add grade prediction based on current performance
- Export CGPA reports to PDF

### Banking Engine Extensions:
- Add loan management system
- Implement interest calculation algorithms
- Create customer credit rating system
- Add transaction filtering and search

### Authentication System Extensions:
- Implement two-factor authentication (2FA)
- Add email verification
- Create password recovery mechanism
- Add role-based access control (RBAC)
- Implement encryption for stored passwords

---

## 📝 Notes

- All projects use file-based storage for data persistence
- The systems are designed for educational purposes with room for enterprise features
- Upgrade features are clearly marked and demonstrate advanced OOP concepts
- Each project is independently compilable

---

## 💡 Tips for Usage

1. **Start Simple** - Run the authentication system first to understand basic I/O
2. **Explore Menus** - Each project has interactive menus to explore features
3. **Test Validation** - Try entering invalid data to see error handling
4. **Review Headers** - Check .h files to understand class structures
5. **Modify & Experiment** - Don't hesitate to modify code and see results

---

## 📄 License

This project is part of the InternGrow C++ Programming Track - Educational Use

---

## 👨‍💻 About InternGrow

InternGrow is an intensive internship program focused on developing practical C++ programming skills through real-world projects and industry-standard practices.

---

## 🤝 Support & Questions

For questions or issues regarding these projects:
- Review the code comments in header files
- Check the interactive help menus within each application
- Experiment with different inputs and use cases

---

**Happy Coding! 🎉**

*Last Updated: July 2026*
