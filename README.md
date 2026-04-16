#  AI Study Planner (Vue.js Project)

## Overview

The AI Study Planner is a smart productivity web application built using Vue.js. It helps students create optimized study schedules, track progress, and visualize performance through an interactive dashboard.

Unlike basic to-do apps, this project uses logic-based prioritization to dynamically generate study plans based on user input such as subjects, difficulty, and deadlines.

---

## ✨ Features

### 🧠 Smart Study Plan Generation

* Users input subjects, topics, and deadlines
* App automatically generates a structured study schedule
* Prioritizes tasks based on urgency and difficulty

### 📊 Progress Tracking

* Track completed and pending tasks
* Visual indicators for daily and weekly progress

### 📈 Performance Analytics

* Charts showing completion rate and productivity
* Helps users identify weak areas

### 🔄 Real-Time Updates

* Changes reflect instantly using Vue reactivity
* Watchers update schedules dynamically

### 💾 Data Persistence

* Saves user data using LocalStorage / backend (if implemented)
* Resume progress anytime

---

## 🏗️ Project Structure

```
ai-study-planner/
│
├── public/
│   └── index.html
│
├── src/
│   ├── assets/          # Images, styles
│   ├── components/      # Reusable UI components
│   │   ├── TaskCard.vue
│   │   ├── StudyForm.vue
│   │   ├── ProgressChart.vue
│   │
│   ├── views/           # Page-level components
│   │   ├── Dashboard.vue
│   │   ├── Planner.vue
│   │
│   ├── store/           # Pinia state management
│   │   └── plannerStore.js
│   │
│   ├── router/          # Vue Router setup
│   │   └── index.js
│   │
│   ├── App.vue          # Root component
│   ├── main.js          # App entry point
│
└── package.json
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/ai-study-planner.git
cd ai-study-planner
```

### 2️⃣ Install Dependencies

```bash
npm install
```

### 3️⃣ Run the Development Server

```bash
npm run dev
```

App will run at:

```
http://localhost:5173/
```

---

## 🧩 Key Concepts Used

### 🔹 Vue Reactivity

* Reactive data updates UI automatically
* Used for task updates and schedule generation

### 🔹 Computed Properties

* Used for filtering tasks and calculating progress

### 🔹 Watchers

* Monitor changes in user input
* Regenerate schedules dynamically

### 🔹 Components

* Modular UI (TaskCard, Charts, Forms)

### 🔹 State Management (Pinia)

* Centralized data handling
* Easy data sharing across components

### 🔹 Vue Router

* Navigation between Dashboard and Planner views

---

## 📊 How the AI Logic Works

1. User enters:

   * Subject
   * Difficulty level
   * Deadline

2. System calculates:

   * Priority score
   * Time distribution

3. Generates:

   * Daily study plan
   * Balanced workload

---

## 🎯 Future Improvements

* Add real AI API integration (OpenAI)
* Notifications & reminders
* User authentication
* Cloud database (Firebase)
* Mobile responsiveness improvements

---

## 🧪 Example Use Case

1. Add subjects like:

   * Math (High difficulty, 5 days)
   * Physics (Medium, 3 days)

2. App generates:

   * Daily breakdown of study sessions

3. Track progress:

   * Mark tasks complete
   * View analytics

---

## 🏁 Conclusion

This project demonstrates advanced Vue.js concepts like reactivity, component architecture, and state management while solving a real-world problem. It goes beyond CRUD by implementing logic-driven scheduling and dynamic UI updates.

---

## 📌 Tech Stack

* Vue.js 3
* Pinia
* Vue Router
* Chart.js (optional)
* CSS / Tailwind (optional)

---

## 📄 License

MIT License


(I used AI to write to Read me file so if incase of any doubt pls do contact thank you )
