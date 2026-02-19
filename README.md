# 💬 Real-Time Chat Application

A modern real-time chat application built with:

- Next.js 16 (App Router)
- TypeScript
- Tailwind CSS
- Elysia (Bun runtime)
- Redis (Pub/Sub)
- WebSockets

This project demonstrates scalable real-time communication using Redis as a message broker and WebSockets for instant client updates.

---

## 🚀 Tech Stack

### Frontend
- Next.js 16
- React 19
- TypeScript
- Tailwind CSS
- WebSockets (native)

### Backend
- Elysia (Bun framework)
- Redis (Pub/Sub)
- TypeScript

### Infrastructure
- Docker
- Docker Compose

---

## 🏗️ Architecture Overview

```
Client (Next.js)
       │
       │ WebSocket
       ▼
Elysia WebSocket Server
       │
       │ Redis Pub/Sub
       ▼
Redis
```

- Clients connect via WebSocket
- Messages are published to Redis
- Redis broadcasts messages to all connected instances
- Enables horizontal scalability

---

## 📂 Project Structure

```
real-time-chat
├── apps
│   ├── web (Next.js 16 frontend)
│   └── server (Elysia backend)
├── docker-compose.yml
└── README.md
```

### Frontend (Next.js)

```
app/
components/
hooks/
lib/
types/
```

### Backend (Elysia)

```
src/
├── server.ts
├── redis.ts
└── websocket.ts
```

---

## ⚙️ Getting Started

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/real-time-chat.git
cd real-time-chat
```

---

## 🐳 Run with Docker (Recommended)

### docker-compose.yml

```yaml
version: '3.8'

services:
  redis:
    image: redis:7-alpine
    container_name: chat_redis
    ports:
      - "6379:6379"

  server:
    build: ./apps/server
    container_name: chat_server
    ports:
      - "3001:3001"
    depends_on:
      - redis

  web:
    build: ./apps/web
    container_name: chat_web
    ports:
      - "3000:3000"
    depends_on:
      - server
```

Start everything:

```bash
docker-compose up --build
```

Frontend:
```
http://localhost:3000
```

Backend:
```
http://localhost:3001
```

---

## 🔌 Real-Time Flow

1. User sends a message
2. Frontend emits message via WebSocket
3. Elysia server publishes message to Redis
4. Redis broadcasts via Pub/Sub
5. All connected clients receive the message instantly

---

## 🧠 Key Features

- Real-time messaging
- WebSocket-based communication
- Redis Pub/Sub for scalability
- Fully typed with TypeScript
- Modern App Router architecture
- Responsive UI with Tailwind
- Horizontal scaling ready

---

## 💬 WebSocket Example

### Client (Next.js)

```ts
const socket = new WebSocket("ws://localhost:3001/ws")

socket.onmessage = (event) => {
  const message = JSON.parse(event.data)
  console.log(message)
}
```

---

### Server (Elysia)

```ts
app.ws('/ws', {
  message(ws, message) {
    redis.publish('chat', message)
  }
})
```

---

## 🛡️ Future Improvements

- Authentication (JWT / Clerk / Auth.js)
- Persistent message storage (PostgreSQL)
- Message history
- Typing indicators
- Online presence tracking
- Rate limiting
- Deployment with Fly.io / Railway
- Load-balanced WebSocket instances

---

## 📈 Scalability Strategy

- Stateless WebSocket server
- Redis as message broker
- Multiple server instances supported
- Ready for container orchestration (Docker / Kubernetes)

---

## 🧪 Development Scripts

### Frontend

```bash
cd apps/web
npm install
npm run dev
```

### Backend (Bun)

```bash
cd apps/server
bun install
bun run dev
```

---

## 👨‍💻 Author

**Vitor Alexandre Vieira**  
Full Stack Developer  
React | Next.js | TypeScript | Java | Redis  

---

## 📄 License

MIT

