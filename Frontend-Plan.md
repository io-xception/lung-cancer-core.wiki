# 🫁 Lung Cancer Detection — Frontend Architecture Overview

This project is part of a full-stack deep learning application designed to detect lung cancer from CT scans. The frontend serves as the user interface for uploading images, viewing predictions, and interacting with the system.

---

## 🔧 Tech Stack (Frontend)

| Purpose        | Technology |
| -------------- | ---------- |
| Core Framework | **React.js** |
| UI Components        | **Material UI (MUI)** or **Chakra UI** |
| State Management     | **Redux Toolkit** or **Zustand**       |
| Routing              | **React Router**                       |
| Forms + Validation   | **Formik + Yup**                       |
| HTTP Requests        | **Axios**                              |
| File Handling        | **React Dropzone**                     |
| Auth (Optional)      | **Firebase Auth / Auth0**              |
| Visualization        | **Plotly.js / D3.js / Chart.js**       |
| DICOM Viewing        | **Cornerstone.js + DicomParser**       |
| Styling              | **Tailwind CSS** or **Sass**           |
| Linting & Formatting | **ESLint + Prettier**                  |
| Testing              | **Jest + React Testing Library**       |

---

## 📁 Directory Structure

```
src/
├── assets/            # Icons, logos, default images
├── components/        # Reusable UI components
├── features/          # Redux slices or Zustand modules
│   ├── auth/
│   ├── scan/
│   └── history/
├── pages/             # Upload, Results, History, Login
├── services/          # Axios API handlers
├── utils/             # Helper functions
├── App.js             # Routing and layout
└── index.js           # React DOM render
```

---

## 🧩 Frontend Functionality

### 1. **Upload CT Scans**

- Accept JPG, PNG, or DICOM files
- Drag-and-drop interface with preview
- Validate file type and size
- POST to backend via `/api/predict`

### 2. **Display Prediction**

- Show cancer detection result: ✅ / ❌
- Confidence score (e.g., 87%)
- Optional: Grad-CAM heatmap overlay
- Downloadable report as PDF

### 3. **History View**

- Table of previous predictions
- Sort/filter by confidence, date
- Click to revisit results

### 4. **Authentication (Optional)**

- Email/password login (Firebase or Auth0)
- Google OAuth support
- Protected routes for history/results

### 5. **Navigation and Layout**

- Navbar with links: Home, Upload, Results, History, Login/Logout
- Show current user info

---

## 🔗 API Integration

| Endpoint             | Method | Payload               | Response                             |
| -------------------- | ------ | --------------------- | ------------------------------------ |
| `/api/predict`       | POST   | `file: <image>`       | `{ result, confidence, heatmap }`    |
| `/api/history`       | GET    | -                     | `[{ id, date, result, confidence }]` |
| `/api/result/:id`    | GET    | -                     | Detailed result                      |
| `/api/auth/login`    | POST   | `{ email, password }` | Auth token                           |
| `/api/auth/register` | POST   | `{ email, password }` | Auth token                           |

---

## 🎯 Stretch Goals

- Progressive Web App (PWA)
- Real-time inference updates (WebSockets/SSE)
- Admin dashboard for usage stats
- Multi-modal input (e.g., age, gender)
- i18n support for multilingual UI
- Full test suite with Jest + Cypress

---

## ✅ Learning Coverage

| Area                   | Tools                       |
| ---------------------- | --------------------------- |
| React Development      | React, Tailwind, MUI        |
| State Management       | Redux Toolkit / Zustand     |
| API Handling           | Axios, Async/Await          |
| File Uploads           | Dropzone, Base64 conversion |
| DICOM Rendering        | Cornerstone.js              |
| Authentication         | Firebase/Auth0              |
| Charts & Visualization | D3, Plotly, Chart.js        |
| Testing                | Jest, Cypress               |
| Linting/Formatting     | ESLint, Prettier            |

---
