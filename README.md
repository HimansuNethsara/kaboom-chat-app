<h1 align="center">💥 Kaboom - Real-Time Chat App</h1>

<p align="center">
  <img src="https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React Native" />
  <img src="https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white" alt="Expo" />
  <img src="https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Java_8-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white" alt="Java 8" />
  <img src="https://img.shields.io/badge/WebSockets-010101?style=for-the-badge&logo=socket.io&logoColor=white" alt="WebSockets" />
</p>

<p align="center">
  <strong>Kaboom</strong> is a mobile-first, real-time chat application built with React Native and a Java EE WebSocket backend. It supports account management, live presence tracking, and instant messaging.
</p>

> *Note: This is one of my early foundational projects, built to explore cross-platform mobile development, WebSockets, and REST API integration. It served as a stepping stone to my later enterprise-grade applications.*

---

## 📖 Overview

**Kaboom** is a full-stack chat application designed for seamless mobile communication. It features a React Native/Expo frontend that communicates with a Java EE backend via REST servlets for account/profile operations and WebSockets for live, bidirectional chat and contact updates. 

Data is persisted in a MySQL database using Hibernate ORM, while profile images are handled via static file URLs.

## ✨ Key Features

### 📱 Accounts & Profiles
- **Phone-number-based user registration and identification** (does not currently verify via OTP or password).
- Duplicate phone-number prevention.
- Persistent local user ID via `AsyncStorage`.
- Profile image/avatar selection.
- Light, dark, and system theme modes.

### 💬 Real-Time Chat
- One-to-one WebSocket messaging.
- Persistent chat history and recent chat lists.
- Unread message counts and message statuses.
- Live online/offline presence tracking.
- Contact management with custom local display names.

### 📨 Message Status Definitions
- **`SENT`**: The message is persisted to the database upon sending.
- **`DELIVERED`**: The message is persisted and dispatched to the recipient’s active WebSocket connection.
- **`READ`**: The recipient's client updates the status to `READ` when the chat history is opened.
*(Note: There is a known limitation where the frontend's standard send action does not always trigger the `DELIVERED` transition, leaving some messages at `SENT`.)*

## 🛠️ Technology Stack

| Category | Technologies |
| :--- | :--- |
| **Frontend** | React Native, Expo, TypeScript, React Navigation, NativeWind (Tailwind) |
| **Backend** | Java 8 (Java EE 8), Servlets, Java WebSocket API |
| **Database** | MySQL 8.0, Hibernate 4.3, C3P0 |
| **Server** | GlassFish 5, NetBeans Ant |
| **Networking** | ngrok (for HTTPS/WSS external exposure) |

## 📸 System Showcase

| Home Screen | Chat Interface | Contacts | Sign In |
| :---: | :---: | :---: | :---: |
| <img src="assets/home-screen.png" alt="Home"> | <img src="assets/chat-send-message.png" alt="Chat"> | <img src="assets/contacts-screen.png" alt="Contacts"> | <img src="assets/sign-in-login.png" alt="Sign In"> |

## 🗄️ Database Schema

The application uses a MySQL database named `kaboom` with the following core Hibernate entities:

- **`User`**: Identity, phone number, bio, and user account status.
- **`Chat`**: Individual messages (sender/recipient, text, timestamps) with delivery status.
- **`FriendList`**: Contact mappings (Owner user, friend user, display name).

**Status Enums:**
- `UserStatus`: `ACTIVE`, `BLOCKED`, and **`ONLINE`/`OFFLINE`** (Persisted in DB).
- `MessageStatus`: `SENT`, `DELIVERED`, `READ` (Persisted in DB).

**Entity-Relationship Diagram:**
<p align="center">
  <img src="assets/er-diagram.png" width="800" alt="ER Diagram">
</p>

## 🏗️ System Architecture & Real-Time Flow

The project is a client-server monolith divided into two main directories:
1. **Frontend (`/Frontend`):** Expo/React Native application.
2. **Backend (`/Backend`):** Java EE WebSocket server and servlet API.

**Architecture Flow:**
<p align="center">
  <img src="assets/architecture-flow.png" width="700" alt="Architecture Flow">
</p>

### WebSocket Connection Lifecycle
1. **Connection & Identity:** After the user is identified via phone number, the React Native client opens a WebSocket connection to `ws://<server>/Kaboom/chat?userId=<id>`. The backend associates the connection with that `userId` for message routing. *This mechanism is intended for development and does not securely authenticate the user.*
2. **Presence Tracking:** The backend maps the WebSocket session to the `userId` in memory AND updates the `User.status` column in the MySQL database to `ONLINE` or `OFFLINE`.
3. **Message Routing:** The backend intercepts JSON payloads, persists the message via Hibernate, and pushes it to the recipient's active socket.
4. **Persistence:** All chat history and status updates are stored in MySQL.

*Note on Security:* Use `wss://` when connecting through HTTPS or when exposing the application over an untrusted network. The current implementation uses the client-provided `userId` for identity and does not securely authenticate the WebSocket connection.

## ⚙️ Setup & Local Development

Because this is a full-stack application, you must run the Java backend and React Native frontend separately. 

### Prerequisites
- Java 8 JDK
- GlassFish 5 (or Payara)
- MySQL Server
- Node.js and npm
- Expo Go app (on your mobile device) or an Android/iOS emulator

### Part 1: Running the Backend
1. **Database Setup:** Create a MySQL database named `kaboom` before deploying the application. You will need to manually create the required tables, as `hbm2ddl.auto` is currently commented out in the configuration. 
2. **Configuration:** Open `Backend/Kaboom/src/java/hibernate.cfg.xml` and update the `<property name="hibernate.connection.username">` and `<property name="hibernate.connection.password">` with your local MySQL credentials.
3. **Build & Deploy:** Open the `Backend` folder in NetBeans. Clean and Build the project, then deploy it to GlassFish.
4. **Network Exposure:** For a physical device, expose the backend with ngrok or use a reachable LAN address. Start ngrok on the port GlassFish is running on (usually port 8080) by running `ngrok http 8080` in your terminal.
   - Copy the generated `https://` URL for REST API calls.
   - Find and use the specific WebSocket-compatible `wss://` address provided by ngrok.

### Part 2: Running the Frontend
1. **Install Dependencies:** Open a terminal in the `Frontend/Kaboom` folder and run `npm install`.
2. **Configure API URLs:** Create a `.env` file in the `Frontend/Kaboom` directory (or update your existing one) with the following variables:
   - `EXPO_PUBLIC_APP_URL=your_ngrok_https_url`
   - `EXPO_PUBLIC_WS_URL=your_ngrok_wss_url`
   *(Note: There is one hardcoded profile image URL in `ProfileScreen.tsx` that may need manual updating for testing).*
3. **Start the App:** Run `npx expo start` to start the Expo bundler.
4. **Open the App:** Scan the QR code with the Expo Go app on your phone, or press `a` in the terminal to open it on an Android emulator.

## 🚀 Known Limitations & Future Enhancements

*(Note: As an early foundational project, the following production-level improvements were identified for future iterations).*
- [ ] **Security:** Implement password hashing, OTP verification, and secure session management (current auth is phone-number identification only).
- [ ] **Security:** Secure WebSocket connections with JWTs to prevent `userId` spoofing.
- [ ] **Security:** Remove hardcoded database credentials from `hibernate.cfg.xml`. *(Note: If credentials have been committed to public git history in the past, they must be rotated at the database level).*
- [ ] **Features:** Implement the placeholder screens (Calls, Status, Settings).
- [ ] **Architecture:** Fix the frontend message flow so that `saveNewChat()` correctly triggers the `DELIVERED` status transition.
- [ ] **Infrastructure:** Replace hardcoded ngrok URLs and profile image paths with dynamic environment variables.
- [ ] **Resilience:** Implement automatic WebSocket reconnection logic and message queuing for temporary network drops.

## 👨‍💻 Author

**Himansu Nethsara Ranasinghe**
- 🎓 BSc (Hons) Software Engineering Undergraduate (JIAT / BCU)
- 🔗 [LinkedIn](https://www.linkedin.com/in/himansu-nethsara/)
- 🐙 [GitHub](https://github.com/HimansuNethsara)