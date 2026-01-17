# ResQ - Safety & Security Platform

A comprehensive safety and security solution designed to detect threats, verify identities, and provide real-time protection through multiple integrated applications.

## 🎯 Project Overview

ResQ is a hackathon project aimed at creating an intelligent safety ecosystem with components for threat detection, student verification, and emergency response. The platform integrates AI-powered detection systems with mobile security features and backend infrastructure.

## 📦 Project Components

### 1. **Landing Page**
- Repository: [landing-](https://github.com/rudra629/landing-)
- Developed by: Rudra Tpoly
- Description: Official landing page and project showcase
- Tech Stack: HTML, CSS, JavaScript

### 2. **Fight Detection System**
- Repository: [fight-detection](https://github.com/rudra629/fight-detection)
- Developed by: Rudra Tpoly
- Description: AI-powered real-time fight detection using computer vision
- Tech Stack: Python, OpenCV, TensorFlow/PyTorch

### 3. **Scream Detection System**
- Repository: [scream-det](https://github.com/rudra629/scream-det)
- Developed by: Rudra Tpoly
- Description: Audio-based emergency scream detection system
- Tech Stack: Python, TensorFlow, Audio Processing Libraries

### 4. **Student Verification App (BLE Beacon)**
- Repository: [Student-verification-app](https://github.com/Rishabsshah/Student-verification-app)
- Developed by: Rishab Tpoly
- Description: Student authentication and verification using Bluetooth Low Energy (BLE) beacon technology
- Tech Stack: React Native / Flutter, BLE APIs

### 5. **ResQ Backend**
- Repository: [resq_backend](https://github.com/shivansht5963/resq_backend)
- Developed by: Shivansh Tiwari
- Description: Core API and server infrastructure managing all platform operations
- Tech Stack: Node.js/Python, Express/Flask, Database (PostgreSQL/MongoDB)

### 6. **ResQ Student App**
- Repository: [resq_student_app](https://github.com/shivansht5963/resq_student_app)
- Developed by: Shivansh Tiwari
- Description: Student-facing mobile application for safety features and notifications
- Tech Stack: React Native / Flutter, Mobile OS APIs

### 7. **Mobile Security App**
- Repository: [mobile](https://github.com/shivansht5963/mobile)
- Developed by: Shivansh Tiwari
- Description: Comprehensive mobile security application with integrated threat detection
- Tech Stack: Kotlin/Swift, Android/iOS APIs

## 🚀 Key Features

- **Real-time Threat Detection**: AI-powered fight and scream detection systems
- **Student Verification**: Secure BLE beacon-based identity verification
- **Mobile Security**: Comprehensive security suite on mobile devices
- **Backend Infrastructure**: Scalable API for all platform components
- **Real-time Alerts**: Instant notifications for detected threats
- **User-friendly Interface**: Intuitive mobile and web interfaces

## 👥 Team Members

| Name | Role | Repositories |
|------|------|---|
| Rudra Tpoly | AI & Detection Systems | Landing Page, Fight Detection, Scream Detection |
| Rishab Tpoly | Mobile & IoT Integration | Student Verification App |
| Shivansh Tiwari | Backend & App Development | ResQ Backend, Student App, Security App |

## 🛠️ Technology Stack

- **Frontend**: React Native, Flutter, HTML/CSS/JS
- **Backend**: Node.js/Python, Express/Flask
- **AI/ML**: TensorFlow, PyTorch, OpenCV
- **Mobile**: Android, iOS, BLE Technology
- **Database**: PostgreSQL/MongoDB
- **APIs**: RESTful APIs

## 📋 Installation & Setup

Each component has its own repository with detailed setup instructions. To get started:

1. Clone each repository from the links provided above
2. Follow the specific README.md in each repository for dependencies and setup
3. Configure environment variables and API endpoints
4. Run tests and deploy according to component-specific instructions

## 🔒 Security Features

- Multi-layer threat detection
- Secure student verification with BLE encryption
- Real-time alert systems
- Privacy-focused data handling
- Encrypted communications between services

## 📊 Architecture

The ResQ platform uses a microservices architecture:

```
┌─────────────────────────────────────────────────┐
│         User Interfaces                         │
│  (Landing Page, Mobile Apps)                    │
└────────────┬────────────────────────────────────┘
             │
┌────────────▼────────────────────────────────────┐
│     ResQ Backend (API Gateway)                  │
│     Database Layer                              │
└────────────┬────────────────────────────────────┘
             │
    ┌────────┼────────┐
    │        │        │
┌───▼──┐ ┌──▼──┐ ┌──▼─────┐
│Fight │ │Scream│ │Student │
│Detect│ │Detect│ │Verify  │
└──────┘ └──────┘ └────────┘
```

## 🎓 Hackathon Context

This project was developed as a comprehensive solution for modern safety and security challenges, particularly focused on:
- Emergency threat detection in public spaces
- Campus security and student verification
- Real-time alert and response systems

## 📝 License

[Specify your license - e.g., MIT, Apache 2.0]

## 🤝 Contributing

For contributions or issues, please refer to individual repository guidelines.

## 📞 Contact

For inquiries, reach out to the team members listed above via their respective GitHub profiles.

---

**Submission Date**: January 17, 2026
**Status**: Complete Hackathon Submission Package
