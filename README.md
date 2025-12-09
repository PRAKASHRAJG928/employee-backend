Employee Management System (EMS) – Backend

The backend for the Employee Management System (EMS) is a RESTful API built using Node.js, Express.js, and MongoDB. It handles authentication, business logic, data persistence, role-based access control, and report generation for the EMS application.


---

📌 Project Overview

This backend powers the EMS Frontend by providing secure APIs for managing employees, departments, attendance, leaves, salaries, and reports. It supports separate roles for Admin and Employee with JWT-based authentication.


---

✅ Features

🔐 Authentication & Authorization

Secure login using JWT

Role-based access control (Admin / Employee)

Password hashing using bcrypt

Protected API routes


👥 Employee Management

Create, read, update, and delete employees

Assign departments and manage salary details

Soft or hard delete support


🏢 Department Management

Add, update, and delete departments

Associate employees with departments


📝 Leave Management

Employees can apply for leave

Admin can approve or reject leave requests

Leave status tracking


📅 Attendance Management

Mark attendance (Present / Absent / Sick / Leave)

Update attendance records

Attendance history tracking


💰 Salary Management

Add and update salary details

Salary retrieval for employees


📊 Reports

Generate attendance reports

Export reports in Excel format using ExcelJS

Support for future PDF report generation


⚙️ Settings

Admin and Employee password update functionality



---

🛠 Tech Stack

Runtime: Node.js

Framework: Express.js

Database: MongoDB (Mongoose ODM)

Authentication: JWT

Password Security: bcrypt

Report Generation: ExcelJS

Validation: express-validator / Joi

Environment Config: dotenv

