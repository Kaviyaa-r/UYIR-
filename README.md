# 🚦 UYIR – AI-Powered Community Road Safety Platform

> **Transforming citizen road hazard reports into actionable insights using Artificial Intelligence.**

---

## 📌 Overview

**UYIR** is an AI-powered community road safety platform that enables citizens to report road hazards such as potholes, road cracks, waterlogging, damaged roads, and other infrastructure issues. The platform leverages **Computer Vision and Artificial Intelligence** to automatically verify reports, estimate hazard severity, prioritize repairs, detect duplicate reports, and identify infrastructure hotspots, enabling authorities to make faster and smarter maintenance decisions.

Unlike traditional complaint management systems that rely entirely on manual verification, UYIR intelligently analyzes uploaded images and assists authorities in identifying the most critical road issues first.

---

# 🎯 Problem Statement

Road hazards are one of the leading causes of accidents, vehicle damage, and traffic congestion. Existing complaint systems often face several challenges:

* Manual verification of every complaint
* Duplicate reports for the same issue
* No prioritization based on severity
* Delayed maintenance due to high report volume
* Lack of data-driven decision making

As the number of citizen reports increases, it becomes increasingly difficult for authorities to determine which issues require immediate attention.

---

# 💡 Solution

UYIR introduces an AI-assisted approach to road infrastructure management.

Citizens can report hazards by uploading an image along with the location and description. The AI engine automatically:

* Verifies whether the uploaded image contains a valid road hazard
* Detects the type of hazard using YOLOv8
* Estimates the severity of the hazard
* Detects duplicate reports from nearby users
* Calculates a priority score based on severity and report frequency
* Helps authorities focus on the most critical road issues first

This transforms thousands of citizen reports into organized, actionable intelligence for faster road maintenance.

---

# ✨ Key Features

### 👥 Citizen Features

* Secure User Registration & Login
* GPS-enabled Hazard Reporting
* Upload Road Images
* Real-time Report Tracking
* Personal Dashboard
* View Report Status
* Interactive Hazard Map

### 👨‍💼 Admin Features

* Centralized Admin Dashboard
* View All Reported Hazards
* AI-assisted Report Verification
* Filter by Status and Severity
* Update Repair Status
* Issue Prioritization
* Infrastructure Analytics

### 🤖 AI Features

* Road Hazard Detection using YOLOv8
* AI-based Image Verification
* Hazard Classification
* Severity Estimation
* Confidence Score Generation
* Duplicate Report Detection
* Priority Score Calculation
* Hotspot Identification using Heatmaps

---

# 🤖 AI Pipeline

```text
Citizen Uploads Road Image
            │
            ▼
Image Validation
            │
            ▼
YOLOv8 Hazard Detection
            │
            ▼
Severity Estimation
            │
            ▼
Duplicate Report Detection
            │
            ▼
Priority Score Calculation
            │
            ▼
MongoDB Storage
            │
            ▼
Admin Dashboard & Citizen Dashboard
```

---

# 🏗️ System Architecture

```text
                    USER
                     │
             React Frontend
                     │
        ┌────────────┼────────────┐
        │            │            │
     Authentication  Report    Dashboard
                     │
                     ▼
           Express.js Backend API
                     │
     ┌───────────────┼─────────────────┐
     │               │                 │
 MongoDB Atlas   Flask AI Service   Cloudinary
                     │
              YOLOv8 + OpenCV
                     │
       Severity & Priority Engine
                     │
              Duplicate Detection
                     │
                     ▼
             Admin Decision Support
```

---

# 🔄 Workflow

1. Citizen logs into the platform.
2. User uploads a road hazard image.
3. GPS location is automatically captured.
4. Backend stores the report.
5. AI validates the uploaded image.
6. YOLOv8 detects the road hazard.
7. AI estimates hazard severity.
8. Duplicate reports are identified.
9. Priority score is generated.
10. Report is stored in MongoDB.
11. Admin dashboard displays prioritized issues.
12. Authorities verify and update the repair status.
13. Citizens receive updated report status.

---

# 🛠️ Tech Stack

| Category        | Technology              |
| --------------- | ----------------------- |
| Frontend        | React.js                |
| Backend         | Node.js, Express.js     |
| Database        | MongoDB Atlas           |
| Authentication  | JWT, bcrypt             |
| AI Service      | Python, Flask           |
| Computer Vision | YOLOv8, OpenCV          |
| Image Storage   | Cloudinary              |
| Maps            | Leaflet / OpenStreetMap |
| Version Control | Git & GitHub            |
| Deployment      | Vercel, Render          |

---

# 📂 Project Structure

```text
uyir/

frontend/
│
├── src/
│   ├── components/
│   ├── pages/
│   ├── services/
│   ├── context/
│   └── utils/

backend/
│
├── controllers/
├── routes/
├── models/
├── middleware/
├── services/
└── uploads/

ai-service/
│
├── detection/
├── preprocessing/
├── severity/
├── duplicate_detection/
├── priority_engine/
├── models/
└── app.py
```

---

# 🚀 Future Enhancements

* Road deterioration prediction using AI
* Video-based hazard detection
* Mobile application
* Push notifications
* Government API integration
* Predictive maintenance analytics
* Smart city dashboard
* LLM-powered report summarization
* Real-time traffic impact analysis
* CCTV and drone-based monitoring

---

🎯 Project Goal

The goal of UYIR is not just to collect citizen complaints, but to build an intelligent decision-support platform that helps authorities answer a critical question:

> **"Among thousands of reported road hazards, which ones should be repaired first?"**

By combining community participation with Artificial Intelligence, UYIR enables faster, smarter, and data-driven road maintenance, ultimately improving public safety and urban infrastructure management.

---

👨‍💻 Author

**Kaviyaa R**

B.Tech – Computer Science and Business Systems (CSBS)

Passionate about Artificial Intelligence, Full-Stack Development, and building technology solutions that create real-world social impact.

---

## ⭐ If you found this project interesting, consider giving it a star on GitHub!

