# 💬 Full Stack Real-Time Chat Application

\<p align="center">   \<img width="100%" alt="Chat App Preview" src="[https://github.com/user-attachments/assets/e4455cea-eeed-4c50-b067-2ccb45c219ac](https://github.com/user-attachments/assets/e4455cea-eeed-4c50-b067-2ccb45c219ac)" /> \</p>

\<h1 align="center">Full Stack Real-Time Chat Application\</h1>

\<p align="center"> A modern real-time messaging platform designed to make communication seamless through instant messaging, group conversations, media sharing, and live user interactions. \</p>

\<p align="center"> React · Vite · Node.js · Express · MongoDB · Socket.IO · Cloudinary · Zustand \</p>

\<p align="center"> Features · Real-Time Messaging · Group Chats · Authentication · Run Locally \</p>

---

## 🧭 About

Communication should be simple, fast, and accessible. This application provides a modern messaging experience where users can connect, exchange messages, share media, and stay updated through real-time interactions.

Users can send and receive messages instantly, create group conversations, share images and voice notes, publish status updates, and see other users' online or offline presence.

The platform also includes live typing indicators and instant notifications to make conversations more interactive.

Built using the MERN stack and Socket.IO, the application combines a React frontend, Node.js and Express backend, MongoDB database, and Cloudinary for cloud-based media storage.

---

## ✨ Features

### 🔐 Authentication & User Management

- Secure user authentication using JWT.
- User profile management.
- Profile picture support.
- Protected application functionality.

### 💬 Real-Time Messaging

- Instant message delivery using Socket.IO.
- Real-time conversations between users.
- Live typing indicators.
- Instant message notifications.
- Online and offline user presence.

### 👥 Group Chats

- Group conversation management.
- Communication between multiple users.
- Message and media sharing within group conversations.

### 📸 Status Updates

- Publish status updates similar to stories.
- Share updates with other users.
- View status updates within the application.

### 🖼️ Media Sharing

- Image sharing in conversations.
- Cloud-based image storage using Cloudinary.
- Voice notes support.
- Media upload and management.

### 🔔 Notifications & Presence

- Instant notifications for new messages.
- Real-time online and offline status.
- Live typing feedback during conversations.

### 📱 User Experience

- Responsive user interface.
- Modern design using Tailwind CSS and DaisyUI.
- Interactive components.
- State management using Zustand.
- Client-side navigation using React Router DOM.

---

## ⚡ Real-Time Communication

Socket.IO powers the application's real-time communication, allowing users to exchange messages and receive live updates without manually refreshing the application.

| Functionality     | Implementation                |
| ----------------- | ----------------------------- |
| Messaging         | Instant message delivery      |
| Typing Indicators | Live typing feedback          |
| User Presence     | Online / Offline status       |
| Notifications     | Instant message notifications |
| Group Chats       | Real-time group communication |

---

## 🛠️ Tech Stack

| Layer                   | Technologies          |
| ----------------------- | --------------------- |
| Frontend                | React, Vite           |
| State Management        | Zustand               |
| Styling                 | Tailwind CSS, DaisyUI |
| Routing                 | React Router DOM      |
| HTTP Client             | Axios                 |
| Icons                   | Lucide Icons          |
| Backend                 | Node.js, Express.js   |
| Database                | MongoDB, Mongoose     |
| Real-Time Communication | Socket.IO             |
| Authentication          | JSON Web Tokens (JWT) |
| Media Storage           | Cloudinary            |

---

## 🏗️ Architecture

The application follows a client-server architecture.

The React frontend communicates with the Express backend through API requests, while Socket.IO handles real-time communication between connected users.

MongoDB stores application data, and Cloudinary provides cloud-based media storage.

```text
              React Frontend
                    |
             Axios / Socket.IO
                    |
             Node.js + Express
                    |
          -----------------------
          |          |          |
       MongoDB    Socket.IO  Cloudinary
       Database   Real-Time   Media
                  Events      Storage
```

---

## 🔄 How Real-Time Messaging Works

1. Users authenticate and access the chat application.
2. The frontend establishes communication with the backend.
3. Socket.IO manages real-time communication between connected users.
4. When a user sends a message, the backend processes the message.
5. The message is delivered to the appropriate conversation.
6. Connected users receive updates without refreshing the application.
7. Typing indicators and online/offline presence provide additional real-time feedback.

---

## 💡 Engineering Highlights

- **Real-Time Communication:** Integrated Socket.IO for instant messaging and live interactions.
- **Secure Authentication:** Implemented JWT-based authentication.
- **State Management:** Used Zustand to manage frontend application state.
- **Media Management:** Integrated Cloudinary for cloud-based media storage.
- **Database Integration:** Used MongoDB and Mongoose for data persistence.
- **Full-Stack Development:** Connected a React frontend with a Node.js and Express backend.
- **Responsive UI:** Built an interactive interface using Tailwind CSS and DaisyUI.
- **Live User Presence:** Implemented online/offline presence and typing indicators.

---

## 📁 Project Structure

```text
fullstack-chat-app/
│
├── frontend/
│   └── src/
│       ├── components/
│       ├── pages/
│       ├── store/
│       ├── lib/
│       └── ...
│
├── backend/
│   └── src/
│       ├── controllers/
│       ├── models/
│       ├── routes/
│       ├── middleware/
│       ├── lib/
│       └── ...
│
└── README.md
```

---

## 🚀 Run It Locally

### Requirements

- Node.js
- MongoDB or MongoDB Atlas
- Cloudinary account
- npm

### 1. Clone Repository

```bash
git clone https://github.com/Obaidkorai-678/fullstack-chat-app.git
cd fullstack-chat-app
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the `backend/` directory:

```env
PORT=your_port
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret

CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

CLIENT_URL=http://localhost:5173
NODE_ENV=development
```

Start the backend:

```bash
npm run dev
```

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
```

Start the frontend:

```bash
npm run dev
```

Open the local development URL provided by Vite.

⚠️ Never upload `.env` files or private API credentials to GitHub.

---

## 🗺️ Roadmap

- ❤️ Message Reactions
- 📌 Pinned Messages
- 🔍 Advanced Message Search
- 📞 Voice and Video Calls
- 🌙 Dark Mode Enhancements

---

## 👨‍💻 Author

**Obaid Korai**

[GitHub](https://github.com/Obaidkorai-678) · [LinkedIn](https://www.linkedin.com/in/obaid-korai-17380b3b8)

---

## ⭐ Support

If you find this project useful:

- ⭐ Star the repository.
- 🔗 Share it with others.
- 💻 Explore the source code.
- 🚀 Use it as inspiration for your own projects.
