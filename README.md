

# AWS Project – Hosting HTML Website & IAM Setup

## 📌 Project Overview

This project demonstrates how I used **Amazon Web Services (AWS)** to host a static website and manage users using IAM.
I worked on the following tasks:

1. **EC2 Instance (Amazon Linux 2) with Apache**

   * Launched an **EC2 instance**.
   * Installed **Apache web server**.
   * Deployed and hosted an **HTML website** using Apache.
   * Verified website accessibility from another desktop system.

2. **Amazon S3 – File Uploads & Versioning**

   * Created an **S3 bucket** for storing project files.
   * Enabled **S3 versioning** to maintain backup of uploaded files.
   * Tested versioning by deleting the main file → restored successfully.
   * Created another bucket named **`htmlhosting`** to host my **HTML + CSS static website** using **S3 Static Website Hosting**.

3. **IAM (Identity and Access Management)**

   * Created **IAM Users, Groups, Roles, and Policies**.
   * Assigned appropriate permissions to users.
   * Logged in with the new IAM user in another tab to test access.

---

## 🚀 Technologies Used

* **Amazon EC2 (Linux 2)**
* **Apache Web Server**
* **Amazon S3 (Static Hosting + Versioning)**
* **AWS IAM (Users, Groups, Roles, Policies)**

---

## 📂 Project Workflow

1. Launch EC2 → Install Apache → Deploy HTML site.
2. Create S3 bucket → Enable versioning → Upload/Delete/Restore file.
3. Host HTML+CSS website via **S3 Static Hosting**.
4. Create IAM users/groups/roles → Assign permissions → Test with login.

---

## 📸 Screenshots

(Add screenshots of your EC2 terminal, S3 bucket versioning, and IAM console here)

---

## ✅ Key Learnings

* How to host a website on **EC2 with Apache**.
* How **S3 versioning** helps in backup & recovery.
* Hosting a **static website using S3**.
* Creating and managing **IAM users and permissions**.

---

## 🔗 Future Improvements

* Add **CloudFront** for CDN distribution.
* Use **Route 53** for custom domain.
* Enable **SSL/HTTPS** with ACM.

---

👉 This project helped me understand **AWS Cloud fundamentals** including compute, storage, and access management.

