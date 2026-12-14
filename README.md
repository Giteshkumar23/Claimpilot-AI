# 🚀 ClaimPilot AI
### AI-Assisted Life Insurance Claim Processing Platform

**Simplifying Life Insurance Claims Through Digital Innovation.**

ClaimPilot AI is a full-stack web application designed to simplify and organize the initial stages of life insurance claim processing. It provides a centralized platform where claimants can initiate claims, submit supporting documents, review nominee information, and track claim progress.

The project aims to make the insurance claim journey more transparent, accessible, and user-friendly through modern web technologies, with AI-powered assistance planned for future development.

---

## 📌 Table of Contents

- [About the Project](#-about-the-project)
- [Problem Statement](#-problem-statement)
- [Proposed Solution](#-proposed-solution)
- [Key Features](#-key-features)
- [Application Workflow](#-application-workflow)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [Project Structure](#-project-structure)
- [Installation and Setup](#-installation-and-setup)
- [Current Development Status](#-current-development-status)
- [Future Enhancements](#-future-enhancements)
- [Project Team](#-project-team)
- [Acknowledgements](#-acknowledgements)

---

## 💡 About the Project

Life insurance provides financial protection to families, but initiating a claim can be confusing and time-consuming. Claimants often face difficulties understanding documentation requirements, submitting the necessary information, and tracking the progress of their claims.

**ClaimPilot AI** addresses these challenges by providing a structured digital environment for the initial claim submission journey.

The platform focuses on simplifying document submission, identifying missing information, reviewing nominee-related details, and improving visibility into claim progress.

The system is designed to support the initial claim workflow. Final claim verification, approval, and settlement remain the responsibility of the insurance company.

## 🎯 Problem Statement

Traditional life insurance claim initiation can involve several challenges:

- Difficulty understanding required claim documents.
- Manual effort involved in collecting and submitting documents.
- Incomplete information during claim submission.
- Challenges in reviewing nominee-related details.
- Limited visibility into claim progress and pending actions.
- Repeated communication to clarify missing information.

## 💻 Proposed Solution

ClaimPilot AI introduces a centralized digital platform that organizes the initial insurance claim process.

The application provides a structured workflow through which users can:

1. Start a new life insurance claim.
2. Enter claimant and policy information.
3. Upload supporting claim documents.
4. Review document completeness.
5. Capture and review nominee-related information.
6. Track claim progress and pending actions.

The goal is to create a more organized and convenient claim initiation experience.

## ✨ Key Features

### 1. Guided Claim Initiation
A structured interface for entering claimant details, policy information, and claim-related information.

### 2. Document Upload
Supports uploading supporting documents through the web application.

### 3. Document Readiness Checks
Designed to help identify missing or incomplete documents during initial claim preparation.

### 4. Nominee Information Review
Provides functionality to capture and review nominee-related information.

### 5. Claim Status Tracking
A structured dashboard to help users understand claim progress and pending actions.

### 6. AI-Assisted Guidance (Planned)
Future integration with Google Gemini for intelligent claim-related assistance and document guidance.

---

## 🔄 Application Workflow

The proposed workflow follows five major stages:

| Step | Process | Description |
|---|---|---|
| 01 | Start Claim | Enter claimant and policy details |
| 02 | Upload Documents | Submit supporting claim documents |
| 03 | Document Check | Identify missing or incomplete documents |
| 04 | Nominee Review | Review nominee-related information |
| 05 | Track Status | View claim progress and pending actions |

---

## 🛠️ Technology Stack

The project uses modern technologies for frontend development, backend operations, database management, and file handling.

| Technology | Purpose |
|---|---|
| React.js | Frontend user interface |
| Vite | Development and build tool |
| Tailwind CSS | Responsive UI styling |
| JavaScript | Application programming |
| Node.js | Backend runtime |
| Express.js | Backend framework and REST APIs |
| MongoDB | Database management |
| Mongoose | MongoDB object modeling |
| Axios | API communication |
| Multer | Document upload handling |
| Render | Application deployment |
| Google Gemini | Planned AI integration |

---

## 🏗️ System Architecture

ClaimPilot AI follows a client-server architecture.

```text
             USER
               |
               v
       REACT.JS + VITE
        (Frontend UI)
               |
               v
        AXIOS API LAYER
               |
               v
       NODE.JS + EXPRESS
          (Backend)
               |
          +----+----+
          |         |
          v         v
       MONGODB    MULTER
       DATABASE   FILE UPLOADS
          |
          v
    CLAIM INFORMATION

    FUTURE INTEGRATION
       GOOGLE GEMINI
       (AI Assistance)
```

---

## 📂 Project Structure

The repository is organized into separate frontend and backend components.

```text
Claimpilot-AI/
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── ...
│
├── backend/
│   ├── package.json
│   └── ...
│
├── Documentation/
│   └── Project-Report.pdf
│
├── Presentation/
│   └── ClaimPilot-AI-Presentation.pptx
│
├── .gitignore
└── README.md
```

*Note: The structure above illustrates the intended organization. Adjust folder and file names to match the actual repository.*

---

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- [Node.js](https://nodejs.org/)
- [MongoDB](https://www.mongodb.com/)
- [Git](https://git-scm.com/)
- Visual Studio Code (recommended)

### Step 1: Clone the Repository

```bash
git clone https://github.com/Giteshkumar23/Claimpilot-AI.git
```

### Step 2: Navigate to the Project

```bash
cd Claimpilot-AI
```

### Step 3: Install Frontend Dependencies

```bash
cd frontend
npm install
```

### Step 4: Install Backend Dependencies

Open another terminal:

```bash
cd backend
npm install
```

### Step 5: Configure Environment Variables

Create a `.env` file in the backend directory and configure the database connection and other required settings according to the backend configuration.

**Important:** Never commit your `.env` file, database credentials, or API keys to GitHub.

### Step 6: Run the Application

Start the backend and frontend using the scripts defined in their respective `package.json` files.

For example, if the configured development scripts use Vite and Nodemon:

```bash
npm run dev
```

Run the command from the appropriate frontend or backend directory.

---

## 📊 Current Development Status

ClaimPilot AI is an academic project with its core application structure and deployment setup established.

| Component | Status |
|---|---|
| React + Vite Frontend | Implemented |
| Node.js + Express Backend | Implemented |
| MongoDB Connection | Reported successful |
| Multer File Handling | Integrated |
| Render Deployment Setup | Configured |
| Complete End-to-End Integration | Requires validation |
| Authentication and Protected Routes | Requires validation |
| Gemini AI Integration | Planned |

*The listed implementation status reflects the project documentation. Individual features should be verified against the latest application before being considered production-ready.*

---

## 🔮 Future Enhancements

The project has several opportunities for further development:

- **AI-Based Document Assistance:** Integrate Google Gemini for intelligent claim-related guidance.
- **Advanced Document Verification:** Explore OCR and document analysis to identify incomplete or unreadable information.
- **Improved Nominee Validation:** Enhance nominee information checking.
- **Real-Time Claim Tracking:** Introduce improved claim updates and notifications.
- **Secure Authentication:** Strengthen authentication, authorization, and access control.
- **Insurance Company Integration:** Explore integration with insurance company systems and APIs.

---

## 👨‍💻 Project Team

Developed as an academic project by:

| Team Member | Role |
|---|---|
| Gitesh Kumar | Project Team Member |
| Durgesh Dewangan | Project Team Member |
| Takeshwar Nirmalkar | Project Team Member |

**Project Guide:** Mr. Ankit Katakwar

**Institution:** Shri Shankaracharya Technical Campus, Bhilai

**Department:** Information Technology

**Degree:** Bachelor of Technology (B.Tech)

---

## 🙏 Acknowledgements

We sincerely thank our project guide, Mr. Ankit Katakwar, for his valuable guidance, support, and encouragement throughout the development of ClaimPilot AI.

We also express our gratitude to the faculty members and the Department of Information Technology at Shri Shankaracharya Technical Campus, Bhilai, for their academic support and resources.

---

## 📚 References

- [React Documentation](https://react.dev/)
- [Vite Documentation](https://vite.dev/)
- [Node.js Documentation](https://nodejs.org/docs/)
- [Express.js Documentation](https://expressjs.com/)
- [MongoDB Documentation](https://www.mongodb.com/docs/)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [Google Gemini API Documentation](https://ai.google.dev/gemini-api/docs)

---

<div align="center">

### ⭐ ClaimPilot AI

**Making the First Steps of Life Insurance Claims Simpler and More Transparent.**

Built with dedication by the ClaimPilot AI Project Team.

</div>
