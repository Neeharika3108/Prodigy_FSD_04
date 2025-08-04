# Prodigy_FSD_04
Prodigy Infotech real time chat app 
# Real-Time Chat Application

This is a full-stack web application for real-time chat using WebSocket technology (Socket.IO), built with Node.js (Express) on the backend and React on the frontend.

## Features
- User registration and login
- Create/join chat rooms
- Private conversations
- Real-time messaging
- (Optional) Chat history, notifications, presence indicators, multimedia sharing

## Getting Started

### 1. Backend Setup

```javascript name=server.js
const express = require('express');
const http = require('http');
const socketIo = require('socket.io');
const cors = require('cors');

const app = express();
app.use(cors());
app.use(express.json());

const server = http.createServer(app);
const io = socketIo(server, {
  cors: {
    origin: '*',
  }
});

let users = {};
let rooms = {};

io.on('connection', (socket) => {
  // User joins with username
  socket.on('join', ({ username, room }) => {
    users[socket.id] = { username, room };
    socket.join(room);
    io.to(room).emit('message', { user: 'system', text: `${username} joined ${room}` });
  });

  // Message sent
  socket.on('sendMessage', ({ room, message }) => {
    const user = users[socket.id];
    io.to(room).emit('message', { user: user.username, text: message });
  });

  // Private message
  socket.on('privateMessage', ({ toSocketId, message }) => {
    const user = users[socket.id];
    io.to(toSocketId).emit('message', { user: user.username, text: message, private: true });
  });

  socket.on('disconnect', () => {
    const user = users[socket.id];
    if (user) {
      io.to(user.room).emit('message', { user: 'system', text: `${user.username} left ${user.room}` });
      delete users[socket.id];
    }
  });
});

server.listen(5000, () => {
  console.log('Server is running on port 5000');
});
```

### 2. Frontend Setup (React)

```javascript name=App.js
import React, { useState, useEffect } from 'react';
import io from 'socket.io-client';

const socket = io('http://localhost:5000');

function App() {
  const [username, setUsername] = useState('');
  const [room, setRoom] = useState('');
  const [joined, setJoined] = useState(false);
  const [message, setMessage] = useState('');
  const [chat, setChat] = useState([]);

  useEffect(() => {
    socket.on('message', (msg) => {
      setChat((prev) => [...prev, msg]);
    });
    return () => socket.off('message');
  }, []);

  const joinRoom = () => {
    socket.emit('join', { username, room });
    setJoined(true);
  };

  const sendMessage = () => {
    socket.emit('sendMessage', { room, message });
    setMessage('');
  };

  return (
    <div>
      {!joined ? (
        <div>
          <input placeholder="Username" value={username} onChange={e => setUsername(e.target.value)} />
          <input placeholder="Room" value={room} onChange={e => setRoom(e.target.value)} />
          <button onClick={joinRoom}>Join Room</button>
        </div>
      ) : (
        <div>
          <h2>Room: {room}</h2>
          <div>
            {chat.map((msg, idx) => (
              <div key={idx}>
                <strong>{msg.user}:</strong> {msg.text} {msg.private && <span>(private)</span>}
              </div>
            ))}
          </div>
          <input
            placeholder="Message"
            value={message}
            onChange={e => setMessage(e.target.value)}
            onKeyPress={e => e.key === 'Enter' && sendMessage()}
          />
          <button onClick={sendMessage}>Send</button>
        </div>
      )}
    </div>
  );
}

export default App;
```

### 3. Running the Project

- Backend:  
  ```bash
  npm install express socket.io cors
  node server.js
  ```
- Frontend:  
  ```bash
  npm install socket.io-client
  npm start
  ```

---

## Next Steps / Extensions

- Add user authentication (use JWT, bcrypt)
- Store chat history in a database (MongoDB)
- Add notifications and presence indicators
- Implement multimedia sharing (images, files)
