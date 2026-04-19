# 🚀 LearnQuest

LearnQuest is an interactive, browser-based gamified educational platform that combines core academic subjects with modern gaming mechanics (XP, badges, leaderboards, streaks) to drive student retention.

## 🔗 Live Demo
**[Play LearnQuest Here](https://shrutiw011.github.io/LearnQuestApp/)**

---

## 🛠️ How It Was Built (Architecture & Technical Decisions)

### 1. Single Page Application (SPA) Strategy
The entire application was built using **Vanilla HTML, CSS, and JavaScript**. 
- **Why?** I wanted to ensure maximum portability and zero-latency page loads. By managing the DOM directly (injecting game modules and hiding/showing UI panels via JavaScript), the application never has to refresh the browser, resulting in a smooth, desktop-app-like experience.

### 2. Zero-Server Persistence via IndexedDB
Instead of setting up a traditional SQL backend (like Node.js + PostgreSQL), I utilized the browser's native **IndexedDB API**.
- **Why?** IndexedDB allows for robust, asynchronous NoSQL data storage completely locally. 
- **How it works:** When a user creates an account, plays a game, or earns a badge, an asynchronous `dbSave()` function triggers a transaction to the local `LearnQuestDB`. This ensures that even if you close the tab or restart the computer, your XP, streaks, and account details are safely stored.

### 3. Client-Side Authentication & Session Management
- **Passwords & Registration:** The app processes username rules via Regex and checks password strength locally. 
- **Session state:** Upon successful login, the app uses `sessionStorage` to keep the user logged in. This was chosen over `localStorage` for the active token so that logging out properly clears the active session, while the core database remains intact in `IndexedDB`.

### 4. Dynamic UI & Gamification Engine
- **CSS Animations:** CSS Keyframes are used over JS-based animations for performance (e.g., the `xpFloat` animation that triggers when completing a game).
- **Dark Mode:** A class-based dark mode toggle (`html.dark`) dynamically shifts CSS variables (`--bg`, `--text`), storing the user's preference in `localStorage`.
- **Leveling Algorithm:** A JavaScript tiered algorithm converts total XP into User Ranks (Rookie ➡️ Legend) in real-time.

---

## 🎮 Features
*   **9 Educational Games:** Covering Math, English, and Science.
*   **Persistent Accounts:** Create your own profile with custom display names and avatars.
*   **Leaderboard:** Dynamically queries the local database to sort all registered players by XP.
*   **Settings Panel:** Customizable Dark Mode and Web Audio API-driven sound effects.

## 💻 Tech Stack
*   **Frontend:** HTML5, CSS3 (Vanilla), JavaScript (ES5/ES6)
*   **Storage:** IndexedDB, SessionStorage, LocalStorage
*   **Deployment:** GitHub Pages (CI/CD)
