<!-- 
================================================================================
STRIDES ATHLETICS - BCA Final Year Project
Repository: https://github.com/Rg100152/STRIDES-ATHLETICS
README.md
Version: 1.0.0
================================================================================
-->

<div align="center">

# 🏃‍♂️ STRIDES ATHLETICS
### *Next-Generation Sports & Athlete Management Portal*

[![BCA Project Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)](https://github.com/Rg100152/STRIDES-ATHLETICS)
[![Tech Stack](https://img.shields.io/badge/Stack-HTML%20%7C%20CSS%20%7C%20JS-blue.svg)](https://developer.mozilla.org/)
[![Framework](https://img.shields.io/badge/Framework-Flask%20%7C%20Jinja2-blueviolet)](https://flask.palletsprojects.com/)
[![Database](https://img.shields.io/badge/Database-SQLite-brightgreen)](https://www.sqlite.org/)
[![Design](https://img.shields.io/badge/Design-Responsive%20%7C%20Athletic-red.svg)](https://www.figma.com/)
[![License](https://img.shields.io/badge/License-MIT-lightgrey.svg)](https://opensource.org/licenses/MIT)

<br>

<!-- Replace this with your actual project screenshot/image from your repo -->
<img src="https://raw.githubusercontent.com/Rg100152/STRIDES-ATHLETICS/main/assets/login-screenshot.png" alt="Strides Athletics Login Page" width="100%" style="border-radius: 12px; box-shadow: 0 10px 30px rgba(0,0,0,0.3);">

<br>
<br>

> *"Empowering athletes and sports enthusiasts with a seamless digital experience. An all-in-one authentication and management platform."*

<br>

</div>

---

## 📑 Table of Contents

- [📖 Project Overview](#-project-overview)
- [🚀 Key Features](#-key-features)
- [🖥️ Technology Stack](#️-technology-stack)
- [📸 UI/UX Showcase](#-uiux-showcase)
- [📂 Project Structure](#-project-structure)
- [⚙️ Installation & Setup Guide](#️-installation--setup-guide)
- [🎯 How to Use](#-how-to-use)
- [🔒 Security & Validation](#-security--validation)
- [💡 Future Scope & Enhancements](#-future-scope--enhancements)
- [🤝 Contribution Guidelines](#-contribution-guidelines)
- [📄 License](#-license)
- [📞 Contact & Support](#-contact--support)

---

## 📖 Project Overview

**Strides Athletics** is a robust, modern, and lightweight web application developed as my **BCA (Bachelor of Computer Applications) Final Year Project**. This repository showcases a fully functional Sports & Athlete Management Portal. 

Unlike standard static login pages, this project integrates a **Python Flask backend with a local SQLite database**, offering a real-world, production-like experience. It demonstrates advanced proficiency in:
- **Frontend:** High-fidelity UI/UX with responsive design.
- **Backend:** Server-side routing and form handling.
- **Database:** Data persistence, user management, and SQL query execution.

The design philosophy focuses on **athletic aesthetics** (bold reds, sleek whites, and clean typography) combined with **technical robustness**.

---

## 🚀 Key Features

✅ **Secure Authentication Interface:** A fully functional "Welcome Back" login card with smooth transitions and athletic imagery.  
✅ **Dynamic Backend (Flask):** Handles real POST requests for login validation and user authentication.  
✅ **Persistent Database (SQLite):** Automatically initializes a database to store registered user credentials securely.  
✅ **Real-Time Client-Side Validation:** Embedded JavaScript validates email formats and password length before sending data to the server.  
✅ **Third-Party Integration Ready:** Includes a fully styled "Sign in with Google" button for future OAuth integration.  
✅ **Fully Responsive Layout:** Adapts flawlessly from large desktops to mobile devices using CSS Flexbox & Grid.  
✅ **Self-Contained Environment:** All dependencies (HTML, CSS, JS, Python logic) are organized for easy deployment on local networks.

---

## 🖥️ Technology Stack

This project leverages a modern full-stack architecture to ensure high performance and maintainability.

| Technology | Usage | Icon |
| :--- | :--- | :--- |
| **Python 3.10+** | Core backend logic, routing, and server handling. | <img src="https://cdn-icons-png.flaticon.com/512/5968/5968350.png" width="20"> |
| **Flask 2.0+** | Lightweight WSGI web framework for handling HTTP requests. | <img src="https://cdn-icons-png.flaticon.com/512/5968/5968360.png" width="20"> |
| **SQLite3** | Local embedded relational database for storing user data. | <img src="https://cdn-icons-png.flaticon.com/512/5968/5968361.png" width="20"> |
| **HTML5** | Semantic, SEO-friendly markup structure. | <img src="https://cdn-icons-png.flaticon.com/512/1051/1051277.png" width="20"> |
| **CSS3** | Custom properties, Flexbox, Grid, and keyframe transitions. | <img src="https://cdn-icons-png.flaticon.com/512/732/732190.png" width="20"> |
| **JavaScript (ES6+)** | DOM manipulation, event listeners, and client-side validation logic. | <img src="https://cdn-icons-png.flaticon.com/512/5968/5968292.png" width="20"> |
| **Jinja2** | Python template engine for dynamic HTML rendering. | <img src="https://cdn-icons-png.flaticon.com/512/5968/5968322.png" width="20"> |

---

## 📸 UI/UX Showcase

Take a visual tour of the application's polished user interface.

### 1. The Login Portal (Desktop View)
The primary interface features a rich red gradient background, a floating white card, and a stunning athletic silhouette that captures the essence of the project.
<p align="center">
  <img src="https://images.unsplash.com/photo-1517466787929-bc90951d0974?q=80&w=600&auto=format&fit=crop" width="80%" alt="Desktop Login View" style="border-radius: 8px; box-shadow: 0 5px 15px rgba(0,0,0,0.2);">
</p>

### 2. Mobile Responsiveness (Adaptive UI)
The layout intelligently stacks into a single column on mobile devices, placing the image at the top and the form at the bottom for an intuitive thumb-friendly experience.
<p align="center">
  <img src="https://images.unsplash.com/photo-1512941937669-90a1b58e7e9c?q=80&w=300&auto=format&fit=crop" width="35%" alt="Mobile Responsive View" style="border-radius: 8px; box-shadow: 0 5px 15px rgba(0,0,0,0.2);">
</p>

### 3. Backend Database Interaction (SQLite)
The system automatically initializes a `users.db` database upon startup, ensuring data persistence.
<p align="center">
  <img src="https://images.unsplash.com/photo-1551288049-bebda4e38f71?q=80&w=600&auto=format&fit=crop" width="60%" alt="Backend Logic" style="border-radius: 8px; box-shadow: 0 5px 15px rgba(0,0,0,0.2);">
</p>

---

## 📂 Project Structure

The repository is meticulously organized for clarity and scalability.

```text
STRIDES-ATHLETICS/
│
├── app.py                    # Main Python Flask Application (Backend Logic)
├── README.md                 # Project Documentation (You are here)
├── users.db                  # Auto-generated SQLite Database (on first run)
├── templates/                # Folder containing HTML templates
│   ├── base.html             # Base template with common header/footer
│   ├── login.html            # Main Login Page (Rendered from Flask)
│   └── dashboard.html        # (Optional) Sample post-login dashboard
├── static/                   # Static assets (CSS, Images, JS)
│   ├── style.css             # Main custom CSS file
│   ├── script.js             # Custom client-side JavaScript
│   └── images/               # Project images and icons
└── requirements.txt          # Python dependencies (Flask, etc.)
