# DAYS 1–2 · WEBSOCKETS + REAL-TIME 

# 1. What is Real-Time Communication?

Real-time communication means data is sent and received almost instantly between users and servers.

Examples:
- WhatsApp messages
- Online multiplayer games
- Live stock prices
- Google Docs collaboration
- Food delivery tracking

Traditional web applications often use HTTP requests where the browser asks for updates repeatedly. Real-time systems allow updates to arrive immediately.

---

# 2. WebSocket Protocol vs HTTP

## What is HTTP?

HTTP (HyperText Transfer Protocol) is the standard protocol used by browsers and servers.

### How HTTP Works

1. Client sends request.
2. Server sends response.
3. Connection closes.

Example:

Client → "Give me my profile"

Server → "Here is your profile"

Connection ends.

### Characteristics

- Request → Response model
- Client always starts communication
- Connection is usually short-lived
- Not ideal for live updates

---

## Problems with HTTP for Real-Time Apps

Imagine a chat application.

User A sends a message.

How does User B receive it?

With HTTP:

- Browser asks every few seconds:
  "Any new messages?"
- Server checks and responds.

This is called polling.

Problems:
- Many unnecessary requests
- Wastes bandwidth
- Delays updates

---

## What is WebSocket?

WebSocket is a protocol that creates a persistent connection between client and server.

Instead of opening and closing repeatedly, the connection stays open.

### WebSocket Flow

Step 1:
HTTP request is made.

Step 2:
Server upgrades connection to WebSocket.

Step 3:
Connection remains open.

Step 4:
Both sides can send data anytime.

---

## HTTP vs WebSocket

| Feature | HTTP | WebSocket |
|----------|----------|----------|
| Connection | Short-lived | Persistent |
| Communication | One-way request-response | Bidirectional |
| Real-time support | Poor | Excellent |
| Latency | Higher | Lower |
| Repeated requests | Required | Not required |

---

## Persistent Connection

Persistent means:

The connection remains active until one side closes it.

Think of:

HTTP = Sending letters

WebSocket = Staying on a phone call

---

## Bidirectional Communication

Both sides can talk anytime.

Client → Server

Server → Client

Neither side must wait for a request first.

Example:

User sends message.
Server instantly sends message to all recipients.

---

## WebSocket Frame Structure

Data is transferred using frames.

A frame is a small packet of data.

Basic structure:

- FIN bit
- Opcode
- Payload Length
- Payload Data

### Important Parts

FIN
- Indicates if message is complete

Opcode
- Defines data type
- Text
- Binary
- Ping
- Pong

Payload
- Actual message data

Example:

Payload:
Hello World

Frame carries:
- Metadata
- Message

---

# 3. Socket.io

## What is Socket.io?

Socket.io is a JavaScript library that makes real-time communication easier.

It uses WebSockets internally and provides additional features.

Benefits:

- Auto reconnection
- Rooms
- Namespaces
- Event-based communication
- Fallback transports

---

## Server Setup

Install:

```bash
npm install socket.io
```

Example:

```javascript
const { Server } = require("socket.io");

const io = new Server(3000);

io.on("connection", (socket) => {
    console.log("User connected");
});
```

Explanation:

- Server created
- Waits for connections
- Fires connection event

---

## Client Setup

Install:

```bash
npm install socket.io-client
```

```javascript
import { io } from "socket.io-client";

const socket = io("http://localhost:3000");
```

Now client connects automatically.

---

## Events

Socket.io is event-driven.

Think:

Event = Notification

Examples:

- message
- typing
- join-room
- leave-room

---

## Emitting Events

Emit means sending an event.

Client:

```javascript
socket.emit("message", "Hello");
```

Server:

```javascript
socket.on("message", (data) => {
    console.log(data);
});
```

---

## Listening to Events

Listening means waiting for events.

```javascript
socket.on("message", (data) => {
    console.log(data);
});
```

---

## Two-Way Communication

Client:

```javascript
socket.emit("message", "Hello");
```

Server:

```javascript
socket.on("message", (msg) => {
    io.emit("message", msg);
});
```

All connected users receive message.

---

# 4. Rooms and Namespaces

When many users connect, organization becomes important.

Socket.io provides:

1. Rooms
2. Namespaces

---

## Rooms

Room = Group of sockets

Examples:

- Chat room
- Game room
- Team room

---

### Joining a Room

```javascript
socket.join("room1");
```

---

### Sending to a Room

```javascript
io.to("room1").emit(
    "message",
    "Hello Room"
);
```

Only room members receive it.

---

## Real Example

Room IDs:

room-101
room-202

Users in room-101 should not receive messages from room-202.

Rooms solve this.

---

## Namespaces

Namespace = Separate communication channel.

Default namespace:

```javascript
/
```

Custom namespace:

```javascript
const admin =
io.of("/admin");
```

Connection:

```javascript
const socket =
io("/admin");
```

---

## Why Use Namespaces?

Example:

/chat
/admin
/support

Each can have different logic.

---

## Rooms vs Namespaces

| Rooms | Namespaces |
|---------|---------|
| Group users | Separate application sections |
| Inside namespace | Top-level channel |
| Many rooms possible | Few namespaces usually |

---

# 5. Presence System

Presence means tracking who is online.

Examples:

- Green online dot
- Last seen
- Active users count

---

## Basic Presence Tracking

When user connects:

```javascript
users.add(userId);
```

When disconnects:

```javascript
users.delete(userId);
```

---

## Example Structure

```javascript
const onlineUsers =
new Set();
```

Connect:

```javascript
onlineUsers.add(userId);
```

Disconnect:

```javascript
onlineUsers.delete(userId);
```

---

## Broadcast Online Status

```javascript
io.emit(
  "online-users",
  [...onlineUsers]
);
```

All clients receive updates.

---

## Disconnect Handling

Disconnections happen because:

- Internet loss
- Browser closed
- Server restart
- Device sleep

Socket.io fires:

```javascript
socket.on("disconnect", () => {
});
```

---

## Reconnection

Socket.io automatically reconnects.

Benefits:

- Better user experience
- Temporary network issues handled

Event:

```javascript
socket.on("reconnect", () => {
});
```

---

## Last Seen Feature

Store timestamp:

```javascript
lastSeen[userId] =
Date.now();
```

Display:

"Last seen 5 minutes ago"

---

# 6. Race Conditions in Real-Time Systems

## What is a Race Condition?

A race condition occurs when multiple events happen nearly simultaneously and the outcome depends on which event arrives first.

---

## Example

User sends:

Message A
Message B

Network delays occur.

Server receives:

Message B
Message A

Messages appear in wrong order.

This is a race condition.

---

## Problems Caused

- Wrong message order
- Duplicate actions
- Incorrect balances
- Inconsistent UI

---

# Event Ordering

To preserve order:

Add sequence numbers.

Example:

Message 1
Message 2
Message 3

Client sorts by sequence.

---

Example:

```javascript
{
  sequence: 1,
  text: "Hello"
}
```

---

# Event Acknowledgements (ACK)

ACK means confirmation.

Client:

```javascript
socket.emit(
  "message",
  data,
  () => {
    console.log("Delivered");
  }
);
```

Server:

```javascript
socket.on(
  "message",
  (data, callback) => {
      callback();
  }
);
```

Benefits:

- Delivery confirmation
- Retry support

---

# Idempotency

Important real-world concept.

Definition:

Performing the same operation multiple times produces the same final result.

---

## Example Without Idempotency

User clicks Pay twice.

Two payments occur.

Bad.

---

## Example With Idempotency

Request:

```javascript
{
  paymentId: "123"
}
```

Server stores processed IDs.

Duplicate request ignored.

Result:

Only one payment.

---

## Real-Time Best Practices

1. Use ACKs
2. Add sequence numbers
3. Use timestamps
4. Handle reconnects
5. Make operations idempotent
6. Track online presence carefully
7. Use rooms for scalability
8. Use namespaces for separation

---

# Quick Revision

WebSocket
- Persistent connection
- Bidirectional communication

Socket.io
- Simplifies real-time development

Rooms
- Group users together

Namespaces
- Separate communication channels

Presence
- Track online/offline users

Race Conditions
- Events arrive in unexpected order

ACK
- Delivery confirmation

Idempotency
- Same action executed once even if repeated

These concepts form the foundation of chat applications, collaboration tools, multiplayer games, notifications, and other real-time systems.
