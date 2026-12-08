# LiveKit Video Calling Application

A simple video calling application built to practice **WebRTC concepts using LiveKit**. This project allows users to join a video room as a Host or Student and communicate with each other through real-time audio and video.

I built this project to understand how real-time video communication works and how a media server manages multiple participants in a room.

## Features

- Join a video room using your name and room name.
- Join as a Host or Student.
- Real-time audio and video communication.
- Camera and microphone access.
- Multiple participants in the same room.
- Generate access tokens using Node.js and Express.
- Run the LiveKit server locally using Docker Compose.
- Video conferencing UI using LiveKit React Components.

## Tech Stack

**Frontend**
- React.js
- Vite
- LiveKit Components React
- LiveKit Client SDK

**Backend**
- Node.js
- Express.js
- LiveKit Server SDK
- CORS

**Server & Tools**
- LiveKit Server
- WebRTC
- Docker
- Docker Compose

## Project Structure

```text
UsingLiveKit/
│
├── docker-compose.yml
│
├── backend/
│   ├── package.json
│   └── server.js
│
└── frontend/
    ├── package.json
    ├── index.html
    ├── vite.config.js
    │
    └── src/
        ├── main.jsx
        └── App.jsx
```

## How It Works

This project uses LiveKit as a WebRTC media server.

1. A user enters their name, room name, and selects a role (Host or Student).
2. The React frontend sends this information to the Express backend.
3. The backend generates a JWT access token using the LiveKit Server SDK.
4. The frontend receives the token and connects to the LiveKit server.
5. LiveKit manages the audio and video streams between participants in the same room.

### Why LiveKit?

In traditional peer-to-peer WebRTC communication, participants establish connections directly with each other.

LiveKit uses an **SFU (Selective Forwarding Unit)** architecture. Each participant publishes their audio and video streams to the LiveKit server, which forwards those streams to other participants in the room.

This makes group video communication easier to manage.

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/anuragksingh/LiveKit-Video-Calling.git

cd LiveKit-Video-Calling
```

### 2. Start LiveKit Server

Make sure Docker Desktop is running.

```bash
docker compose up -d
```

Check the container:

```bash
docker compose ps
```

### 3. Setup Backend

```bash
cd backend

npm install

npm start
```

Backend runs at:

`http://localhost:5000`

### 4. Setup Frontend

Open another terminal:

```bash
cd frontend

npm install

npm run dev
```

Frontend runs at:

`http://localhost:5173`

## Testing the Application

1. Open the frontend in your browser.
2. Enter your name and room name.
3. Select Host or Student.
4. Click Join Room.
5. Open another browser tab and join using the same room name but a different participant name.
6. Allow camera and microphone permissions.

Both participants should now be able to see and hear each other.

## What I Learned

While building this project, I practiced:

- Understanding WebRTC fundamentals.
- Understanding the role of an SFU media server.
- Working with LiveKit.
- Generating JWT access tokens.
- Connecting React with a real-time communication server.
- Using Docker Compose to run a local media server.
- Managing participants in video rooms.

## Note

This is a practice project built for learning and understanding WebRTC and LiveKit integration. It is currently configured for local development, not production deployment.

## Author

**Anurag Kumar Singh**

GitHub: https://github.com/anuragksingh
