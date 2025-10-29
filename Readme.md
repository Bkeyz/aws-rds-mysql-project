# ☁️ AWS RDS Cloud Database Project

**Author:** Shofolahan Bolaji David *(Bkeyz)*  
**Date:** October 29, 2025  

---

## 📘 Overview
This project demonstrates how to create and manage a **cloud-based MySQL database** using **Amazon RDS**.  
It also connects the RDS instance to **MySQL Workbench** for performing real SQL operations.

---

## ⚙️ Steps Completed
1. ✅ Created an RDS MySQL instance on AWS.  
2. ✅ Configured inbound rules in the Security Group for MySQL (port 3306).  
3. ✅ Connected to RDS via MySQL Workbench.  
4. ✅ Created and queried a database `bkeyz-student-portal`.  
5. ✅ Inserted and updated student records with profile photos hosted in **AWS S3**.  
6. ✅ Exported the database and uploaded project files to **GitHub**.

---

## 🧠 SQL Operations Performed
- `CREATE DATABASE`
- `CREATE TABLE`
- `INSERT INTO`
- `UPDATE`
- `SELECT`
- `ALTER TABLE`

---

## 🧾 Sample SQL Code

```sql
CREATE TABLE students (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(50),
  email VARCHAR(100),
  photo_url VARCHAR(255),
  course VARCHAR(100),
  registration_date DATE
);
