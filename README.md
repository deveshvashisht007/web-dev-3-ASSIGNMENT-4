# Secure Connect

A secure Express, MongoDB, JWT, bcrypt, and Socket.IO communication platform.

## Features

- User signup and login
- Password hashing with bcrypt
- JWT authentication through bearer tokens and HTTP-only cookies
- Protected personal notes
- Admin-only user and note endpoints
- Real-time chat rooms with message history
- Server-side role-based access control

## Requirements

- Node.js 18 or newer
- MongoDB running locally or a MongoDB Atlas connection

## Setup

```bash
npm install
cp .env.example .env
npm start
```

For Windows PowerShell:

```powershell
Copy-Item .env.example .env
npm start
```

Set the following values in `.env`:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/secure_connect
JWT_SECRET=replace_with_a_long_random_secret
JWT_EXPIRES_IN=1h
ADMIN_EMAIL=admin@example.com
```

The server runs at `http://localhost:5000`.

## Authentication

Send the login token as a bearer token:

```http
Authorization: Bearer <token>
```

You can also authenticate using the HTTP-only `token` cookie set during login.

## API Endpoints

### Auth

#### Signup

```http
POST http://localhost:5000/api/auth/signup
Content-Type: application/json
```

```json
{
  "username": "devesh",
  "email": "devesh@example.com",
  "password": "123456"
}
```

Response:

```json
{
  "message": "User registered",
  "id": "<user-id>",
  "username": "devesh",
  "email": "devesh@example.com"
}
```

#### Login

```http
POST http://localhost:5000/api/auth/login
Content-Type: application/json
```

```json
{
  "email": "devesh@example.com",
  "password": "123456"
}
```

Response:

```json
{
  "message": "Login successful",
  "token": "<jwt-token>"
}
```

#### Get current user

```http
GET http://localhost:5000/api/auth/me
Authorization: Bearer <token>
```

#### Logout

```http
POST http://localhost:5000/api/auth/logout
```

### Notes

All note endpoints require authentication.

#### Create a note

```http
POST http://localhost:5000/api/notes
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "title": "My first note",
  "content": "This is a private note."
}
```

#### Get personal notes

```http
GET http://localhost:5000/api/notes
Authorization: Bearer <token>
```

#### Get one note

```http
GET http://localhost:5000/api/notes/<note-id>
Authorization: Bearer <token>
```

#### Update a note

```http
PUT http://localhost:5000/api/notes/<note-id>
Authorization: Bearer <token>
Content-Type: application/json
```

```json
{
  "title": "Updated title",
  "content": "Updated content"
}
```

#### Delete a note

```http
DELETE http://localhost:5000/api/notes/<note-id>
Authorization: Bearer <token>
```

### Admin

The account matching `ADMIN_EMAIL` receives the `admin` role during signup.

#### Get all users

```http
GET http://localhost:5000/api/admin/users
Authorization: Bearer <admin-token>
```

#### Get all notes

```http
GET http://localhost:5000/api/admin/notes
Authorization: Bearer <admin-token>
```

## Real-Time Chat

The chat interface is available at `http://localhost:5000/` after login.

Socket.IO events:

- `joinRoom(room)` — join a chat room and receive the latest 20 messages
- `leaveRoom(room)` — leave a chat room
- `chatMessage({ room, text })` — send a message
- `typing(room)` — notify other users that a user is typing
- `history` — receive recent room messages
- `message` — receive a new room message
- `notification` — receive join or leave notifications

## Development

```bash
npm run dev
```
########33

