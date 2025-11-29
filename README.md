#  Expense Tracker Application

A mobile application designed to help users manage income and expenses, understand spending habits, and improve financial discipline. The tracker enables users to maintain a clear picture of their financial activity and identify potential issues before they occur.

---

## 📌 Project Overview

The Expense Tracker provides:
- Detailed tracking of income and expenses  
- Monthly and yearly analytics  
- Spending-limit alerts  
- Automated and manual expense input  
- Financial suggestions and tax-related insights  

The application is built with a focus on usability, financial awareness, and personal budgeting.

---

##  Key Features

### **Financial Management & Reporting**
- **Comprehensive Analytics:** Monthly and yearly graphical reports.
- **Custom Visualization:** Pie charts, bar charts, and other visualizations.
- **Expense Breakdown:** Category-wise analysis of spending.
- **Spending Limits & Alerts:** Daily/monthly limits with alerts on breach.
- **Advanced Analysis:** Compares current vs. previous spending, and against demographic medians.
- **Financial Suggestions:** Data-driven insights for long-term financial improvement.

### **Expense Tracking & Input**
- **Manual Entry:** Add physical expenses manually.
- **Automated Tracking:** Reads device messages (with permission) to auto-record expenses.
- **Category Management:** Create, edit, and delete expense categories.
- **Tax Assistance:** Suggests eligible deductions based on income slab, capital gains, and expenditure.
- **Report Export:** Export data to Excel for taxation purposes.

### **Security & Notifications**
- **Secure Authentication:** Login, registration, and password recovery.
- **Biometric Integration:** Native API support for fingerprint/face authentication.
- **Encrypted Passwords:** Keystroke-level password encryption.
- **Reminders & Alerts:**  
  - Daily reminders to add expenses  
  - Payment reminders (credit card, electricity bill, EMIs, SIPs)  
  - Budget warnings  
  - Security alerts  
- **Toast Messages:** Used for user notifications and alerts.

---

##  Technology Stack

| Category | Tool/Technology | Usage |
|---------|----------------|-------|
| Development | Android Studio | Primary IDE |
| Languages | Python, Java | Application logic |
| Storage | SQLite | Local database (users, transactions, categories) |
| Cloud | Firebase | Notifications and connectivity |
| Version Control | GitHub | Source code management |
| QA/Testing | Lint | Static code analysis |
| UI Automation | Appium Server, Selenium, TestNG | UI testing and automation |

---

##  Code Structure & Database

The database logic is handled by **LocalDatabaseHelper.java**, using SQLite.

### **Database Schema Summary**

| Table Name | Purpose | Key Columns |
|------------|----------|--------------|
| **users** | Stores user account details | user_id (PK), name, email, phonenumber, password |
| **categories** | Stores expense categories and budgets | category_id (PK), name, budget |
| **transactions** | Records income and expense entries | transaction_id (PK), user_id (FK), tdate, category_id (FK), type, amount, description |
| **messages** | Stores parsed message info for automated tracking | message_id (PK), message, msg_date, category_id (FK), type, amount, shopname |
| **shops** | Maps shop names to categories | shop_id (PK), shop_name, category_id (FK) |

---

##  Quality Assurance & Testing

### **1. Static Code Analysis**
Used **Lint** to identify:
- Potential bugs  
- Security issues  
- Performance problems  
- Accessibility/internationalization concerns  

### **2. Unit Testing**
- Implemented using **JUnit** and **TestCase**
- Core classes tested:
  - CategoryData  
  - TransactionData  
- Verified methods such as `getId()`, `getName()`, `getAmount()`, etc.

### **3. UI Testing**
- Automated testing with **Appium Server**, **Selenium**, and **TestNG**
- Verified:
  - User login flow  
  - Navigation  
  - Expense input screens  

### **4. Additional Testing**
- **Performance Testing:** Memory, CPU, and energy monitoring  
- **Compatibility Testing:** Ensured app consistency across device types and Android versions  

---

##  Screenshots & Visual Demo

### 1. Login & Registration  
<img width="872" height="623" alt="image" src="https://github.com/user-attachments/assets/074813c3-7844-4feb-b52d-215b6115a8bc" /> 

### 2. Expense Tracking & Input  
<img width="569" height="613" alt="image" src="https://github.com/user-attachments/assets/964410c9-be2f-42d9-b36b-4fed8db000ff" />

### 3. EMI and tax calculations 
<img width="851" height="602" alt="image" src="https://github.com/user-attachments/assets/214dd27d-14e0-4104-9c95-dd36ea10fa11" />

### 4. Analytics 
<img width="574" height="623" alt="image" src="https://github.com/user-attachments/assets/e9be344d-0990-4fc2-9f71-b49370c6e7e4" />

### 5.Biometrics & Reports
<img width="568" height="629" alt="image" src="https://github.com/user-attachments/assets/6718bc43-4624-4547-8436-5dd0858cb70a" />



