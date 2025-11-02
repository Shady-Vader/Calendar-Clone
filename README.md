# 🗓️ Google Calendar Clone — React, Hooks, Context API & Tailwind CSS

A fully functional **Google Calendar Clone** built using **React.js**, **React Hooks**, **React Context API**, and **Tailwind CSS**.  
This project replicates key features of Google Calendar — including creating, editing, deleting, and hiding events — with a modern, responsive UI powered by Tailwind CSS.

---

## Features

-  **Create, Edit, Delete, and Hide Events** — Add new events, modify existing ones, or remove them with ease.  
-  **Recurring and Overlapping Event Handling** — Detects and manages conflicting or repeating events gracefully.  
-  **State Management via React Context API** — Centralized state sharing between all components without prop drilling.  
-  **Responsive, Google-like Design** — Built entirely with Tailwind CSS for clean, adaptive layouts.  
-  **Dynamic Calendar Generation** — Automatically generates calendar views for the current month and highlights today’s date.  
-  **Modular Components** — Easily reusable React components for scalability and clarity.  
-  **Smooth Animations and Interactions** — Transition effects and hover states implemented using Tailwind’s built-in utilities.

---

## 🏗️ Project Architecture
src/
├── components/
│ ├── Header.jsx # Displays app logo, current month/year
│ ├── Day.jsx # Renders each day in the calendar grid
│ ├── Event.jsx # Displays individual event details
│ ├── NewEvent.jsx # Modal/form to add new events
│
├── context/
│ ├── ContextWrapper.jsx # Global state provider using React Context API
│
├── util.js # Shared utility functions like getMonth() & getCurrentClass()
│
├── App.js # Root component, manages layout & logic
├── index.js # Application entry point
├── index.css # Tailwind CSS entry file
└── reportWebVitals.js

**Core technologies:**
- ⚛️ **React 19** — Component-based UI development  
- 🪝 **React Hooks** — Functional and stateful logic  
- 🧠 **Context API** — Global state management  
- 💨 **Tailwind CSS 3/4** — Utility-first CSS for styling  
- 🧰 **CRACO** — Configuration override for PostCSS and Tailwind in CRA  

---

## Business Logic & Edge Cases

### 🕓 Event Management
- **Create Event:** Adds a new event object to the state and re-renders the calendar.
- **Edit Event:** Updates an existing event’s details using the unique event ID.
- **Delete Event:** Removes the event from state and UI.
- **Hide Event:** Temporarily hides events without deleting data.

### 🔁 Recurring & Overlap Handling
- **Recurring Events:** Supports repetitive scheduling (daily, weekly, monthly).
- **Overlap Conflicts:** Detects time overlaps and adjusts event placement in the UI to prevent visual clutter.

---

## 🎬 Animations & Interactions

- Smooth hover and fade animations via Tailwind’s transition utilities.
- Interactive modals for adding/editing events.
- Subtle scaling and opacity transitions for day/event cards.
- Focus and active states for accessibility.

---

## 🧰 Setup Instructions

### 1️⃣ Clone the repository
git clone https://github.com/Shady-Vader/Calendar-Clone/
cd calendar-clone

### 2️⃣ Install dependencies
If you’re using Yarn:
yarn install
Or npm:
npm install

### 3️⃣ Configure Tailwind CSS (for CRA + CRACO setup)
Ensure you have:
tailwind.config.js
postcss.config.js
Correct craco.config.js (for PostCSS overrides)
If missing, initialize them:
npx tailwindcss init -p
In src/index.css:
@tailwind base;
@tailwind components;
@tailwind utilities;
Start the development server
yarn start
Your app will be available at http://localhost:3000


## Future Enhancements

Here are some potential improvements and advanced features planned for future versions of the project:

- **Google OAuth Integration**  
  Enable user authentication and personalized calendar sync using Google accounts.

- **Cloud Sync (Firebase / Supabase)**  
  Store and sync events in real-time across devices using cloud databases.

- **Mobile Calendar View**  
  Implement responsive layouts optimized for mobile and tablet screens.

- **Week / Day View Switching**  
  Allow users to toggle between monthly, weekly, and daily views for better event visualization.

- **AI Event Suggestions**  
  Introduce natural language processing to automatically create events from user text (e.g., “Meeting at 4 PM tomorrow”).

- **Drag-and-Drop Event Rescheduling**  
  Let users drag events on the calendar to change dates or times intuitively.

- **ICS File Import / Export**  
  Support importing and exporting calendar events using the standard `.ics` file format.

- **Reminders & Notifications**  
  Add in-app or browser notifications for upcoming events.

- **Dark Mode Toggle**  
  Provide a seamless switch between light and dark themes using Tailwind’s dark mode utilities.

- **Collaborative Sharing**  
  Enable multiple users to share, view, or edit shared calendars.
