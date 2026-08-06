# 🎥 Zoom - Video Conferencing Web Application

A full-stack video conferencing web application built using the **MERN Stack**, **WebRTC**, and **Socket.IO**. The application enables users to securely register, log in, create or join video meetings using a unique meeting code, and view their meeting history. It provides a fast, secure, and seamless peer-to-peer video communication experience.

---

## 📸 Project Preview

## ✨ Features

- 🔐 User Authentication (Register & Login)
- 🎥 Real-Time Video Calling
- 📞 Join Meeting using Meeting Code
- 🔄 WebRTC Peer-to-Peer Connection
- 🌐 Socket.IO Signalling
- 📜 Meeting History
- 🔒 JWT Authentication
- 💾 MongoDB Database
- 📱 Responsive User Interface

---

## 🛠️ Tech Stack

### Frontend

- React.js
- Material UI
- React Router DOM
- Axios
- CSS

### Backend

- Node.js
- Express.js
- MongoDB
- Mongoose

### Authentication

- JWT
- Bcrypt.js

### Real-Time Communication

- WebRTC
- Socket.IO

---

## ⚙️ How It Works

### Step 1 - User Authentication

Users can register with their name, email, and password. Passwords are securely hashed using **Bcrypt**, and after successful login, a **JWT Token** is generated for authentication.

### Step 2 - Join Video Meeting

A user enters a unique meeting code. If another user joins using the same code, both users enter the same virtual meeting room.

### Step 3 - Socket.IO Signalling

Before a WebRTC connection can be established, **Socket.IO** is used as the signalling server to exchange:

- SDP Offer
- SDP Answer
- ICE Candidates

This process helps both users discover each other and establish a connection.

### Step 4 - WebRTC Connection

After signalling is completed, **WebRTC** creates a direct peer-to-peer connection between users.

WebRTC is responsible for:

- 🎥 Video Streaming
- 🎤 Audio Streaming
- 🔒 Secure Communication

Once connected, media streams travel directly between users instead of passing through the backend server.

### Step 5 - Meeting History

Whenever a user joins a meeting, the meeting code is stored in MongoDB. Users can later view all previously joined meetings in the History page.

---

## 📂 Project Structure

```text
Zoom
│
├── backend
│   ├── src
│   │   ├── controllers
│   │   ├── models
│   │   ├── routes
│   │   └── app.js
│
├── frontend
│   ├── public
│   ├── src
│   │   ├── contexts
│   │   ├── pages
│   │   ├── styles
│   │   ├── utils
│   │   ├── App.js
│   │   └── index.js
│
├── screenshots
│   └── home.png
│
└── README.md
```

---

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/your-username/zoom.git
```

### Install Backend

```bash
cd backend
npm install
npm run dev
```

### Install Frontend

```bash
cd frontend
npm install
npm start
```

---

## 🔑 Environment Variables

Create a `.env` file inside the backend folder.

```env
PORT=8000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
```

---

## 🎯 Skills Demonstrated

- MERN Stack Development
- REST API Development
- React Context API
- JWT Authentication
- MongoDB Integration
- Express.js Backend
- WebRTC
- Socket.IO
- Real-Time Communication
- Responsive UI Design

---

## 🚀 Future Improvements

- Screen Sharing
- Group Video Calls
- Real-Time Chat
- File Sharing
- Meeting Recording
- Meeting Scheduling
- User Profile

---

## 👨‍💻 Author

**Md Jasim Ansari**

- GitHub: https://github.com/md-jasim123?tab=repositories
- LinkedIn: https://www.linkedin.com/in/mdjasimansari/

⭐ If you like this project, please give it a Star on GitHub.