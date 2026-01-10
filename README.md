# 💱 Currency Converter Web Application

A simple Java-based web application that allows users to convert one currency into another using predefined exchange rates. The project demonstrates basic web development using Java Servlets, JSP, and HTML.

---

## 📌 Project Overview

**Project Name:** Currency Converter  
**Repository:** CURRENCY_CONVERTER  
**Type:** Web Application  
**Visibility:** Public  

This application allows users to:
- Log in to the system
- Enter an amount and select currencies
- Convert the amount using conversion logic in Java
- Display the converted value on a result page

---

## 🛠️ Technology Stack

| Layer        | Technology |
|--------------|-----------|
| Frontend     | HTML, JSP |
| Backend      | Java Servlets |
| Server       | Apache Tomcat |
| Configuration| web.xml |
| IDE          | Eclipse / IntelliJ |
| Language     | Java |

---
## 📂 Project Structure

CURRENCY_CONVERTER/
│
├── Answer.java # Conversion logic
├── val2.java # Validation helper
├── valServlet.java # Main servlet controller
├── index.jsp # Home page
├── Login.jsp # Login page
├── Main.jsp # Conversion UI
├── error.jsp # Error display page
├── signIn.html # Sign-in page
├── test.jsp # Testing page
├── web.xml # Servlet configuration
└── README.md # Project documentation


---

## ⚙️ How It Works

1. User opens the application via `index.jsp`
2. User logs in or signs up
3. User enters:
   - Source currency
   - Target currency
   - Amount
4. Request is sent to `valServlet.java`
5. `Answer.java` performs the conversion
6. Result is displayed on `Main.jsp`

---

## 🚀 How to Run the Project

1. Clone the repository:
   ```bash
   git clone https://github.com/KATHIRVELM387/CURRENCY_CONVERTER.git


