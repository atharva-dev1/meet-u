# MeetU - Language Exchange Platform

A full-stack real-time communication platform designed for language learners to connect, chat, and practice languages through video calls.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Architecture](#architecture)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [Running the Application](#running-the-application)
- [Project Structure](#project-structure)
- [API Documentation](#api-documentation)
- [Deployment](#deployment)
- [Security](#security)
- [Contributing](#contributing)
- [License](#license)

## Overview

MeetU is a language exchange application that connects language learners worldwide. Users can find compatible language partners based on their native and learning languages, communicate through real-time messaging, and practice speaking via video calls.

### Problem Statement

Language learners often struggle to find suitable conversation partners for practice. Traditional language learning applications focus on solo learning without providing direct human interaction. MeetU solves this by creating a platform that combines language-based matchmaking with integrated text and video communication.

### Target Audience

- Students preparing for language proficiency exams (IELTS, TOEFL)
- Working professionals requiring multilingual skills
- Travel enthusiasts learning new languages
- Immigrants adapting to new countries
- Anyone interested in cultural exchange

## Features

### Authentication & User Management
- User registration with email and password validation
- JWT-based authentication with httpOnly cookies
- Profile onboarding system (bio, languages, location, profile picture)
- Automatic avatar generation
- Protected route implementation

### Social Features
- Language-based user recommendations
- Friend request system (send, accept, view)
- Real-time notifications for friend requests
- Friends list management
- Incoming and outgoing request tracking

### Real-Time Communication
- One-on-one messaging using Stream Chat API
- WebSocket-based real-time message delivery
- Typing indicators
- Message reactions
- Persistent message history

### Video Calling
- One-on-one and group video calls via Stream Video SDK
- WebRTC peer-to-peer connections
- Screen sharing capability
- In-call controls (mute, camera toggle, end call)
- Speaker layout view

### User Interface
- 32 customizable theme options (DaisyUI)
- Responsive design (mobile, tablet, desktop)
- Loading states and error handling
- Toast notifications for user feedback
- Empty state components

## Technology Stack

### Frontend
- **React 19.0.0** - UI library
- **Vite 6.3.1** - Build tool and development server
- **React Router 7.5.1** - Client-side routing
- **Tailwind CSS 3.4.17** - Utility-first CSS framework
- **DaisyUI 4.12.24** - Component library
- **TanStack Query 5.74.4** - Server state management
- **Zustand 5.0.3** - Client state management
- **Axios 1.8.4** - HTTP client
- **Stream Chat React 12.14.0** - Real-time chat components
- **Stream Video React SDK 1.14.4** - Video calling components
- **Lucide React 0.503.0** - Icon library
- **React Hot Toast 2.5.2** - Toast notifications

### Backend
- **Node.js** - JavaScript runtime
- **Express.js 4.21.0** - Web application framework
- **MongoDB** - NoSQL database
- **Mongoose 8.13.2** - MongoDB ODM
- **JSON Web Token 9.0.3** - Authentication tokens
- **bcryptjs 3.0.2** - Password hashing
- **Stream Chat Node SDK 8.60.0** - Chat server integration
- **cookie-parser 1.4.7** - Cookie parsing middleware
- **cors 2.8.5** - Cross-origin resource sharing
- **dotenv 16.5.0** - Environment variable management

### External Services
- **Stream API** - Real-time chat and video infrastructure
- **MongoDB Atlas** - Cloud database hosting
- **UI Avatars API** - Profile picture generation

## Architecture

### System Architecture

```
┌─────────────────────────────────────────────────────┐
│                   Client (Browser)                   │
│  ┌────────────────────────────────────────────┐    │
│  │   React Application (Port 5173 - Dev)      │    │
│  │   - Components, Pages, Hooks               │    │
│  │   - Zustand (Theme State)                  │    │
│  │   - TanStack Query (Server State Cache)    │    │
│  └────────────────────────────────────────────┘    │
└──────────────────────┬──────────────────────────────┘
                       │ HTTP + Cookies (JWT)
┌──────────────────────┴──────────────────────────────┐
│            Express Backend (Port 5001)               │
│  ┌────────────────────────────────────────────┐    │
│  │   API Routes + Controllers + Middleware    │    │
│  │   - JWT Authentication                     │    │
│  │   - Business Logic                         │    │
│  │   - Stream Token Generation                │    │
│  └────────────────────────────────────────────┘    │
└──────────────┬─────────────────┬────────────────────┘
               │                 │
       ┌───────┴─────┐   ┌───────┴──────────┐
       │   MongoDB    │   │  Stream Services │
       │   Database   │   │  (Chat + Video)  │
       └──────────────┘   └──────────────────┘
```

### Authentication Flow

1. User submits credentials (email, password)
2. Backend validates and hashes password using bcryptjs
3. JWT token generated with 7-day expiry
4. Token stored in httpOnly, sameSite strict cookie
5. Token sent with subsequent requests for authentication
6. Protected routes verify token via middleware

### Data Flow

**User Registration:**
1. Frontend validation
2. Backend validation (email format, password length)
3. Password hashing (bcrypt, 10 salt rounds)
4. User creation in MongoDB
5. User creation in Stream Chat
6. JWT generation and cookie setting
7. Response with user data

**Real-Time Messaging:**
1. User authenticated via JWT cookie
2. Backend generates Stream token
3. Frontend initializes Stream Chat client
4. Channel created (unique ID from sorted user IDs)
5. Messages sent via WebSocket through Stream
6. Real-time delivery to recipients

**Video Calling:**
1. Same Stream token used for authentication
2. Frontend initializes Stream Video client
3. Call created with unique call ID
4. WebRTC peer connection established
5. Audio/video streams transmitted peer-to-peer

## Prerequisites

Before running this application, ensure you have:

- Node.js (version 14 or higher)
- npm or yarn package manager
- MongoDB database (local or MongoDB Atlas)
- Stream account with API credentials

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd meet-u
```

### 2. Install Dependencies

#### Backend Dependencies
```bash
cd backend
npm install
```

#### Frontend Dependencies
```bash
cd frontend
npm install
```

## Environment Variables

### Backend Environment Variables

Create a `.env` file in the `backend` directory:

```env
# Server Configuration
PORT=5001
NODE_ENV=development

# Database
MONGO_URI=your_mongodb_connection_string

# Stream API Credentials
STEAM_API_KEY=your_stream_api_key
STEAM_API_SECRET=your_stream_api_secret

# JWT Secret
JWT_SECRET_KEY=your_jwt_secret_key_minimum_32_characters
```

**Security Notes:**
- Never commit `.env` file to version control
- Use strong, random values for JWT_SECRET_KEY
- Keep Stream API credentials confidential

### Frontend Environment Variables

Create a `.env` file in the `frontend` directory:

```env
# Stream API (Public Key)
VITE_STREAM_API_KEY=your_stream_api_key
```

### Obtaining Stream API Credentials

1. Visit [getstream.io](https://getstream.io)
2. Create a free account
3. Create a new application
4. Navigate to Dashboard to get API Key and Secret
5. Copy credentials to environment files

## Running the Application

### Development Mode

#### Start Backend Server
```bash
cd backend
npm run dev
```
The backend server will start on `http://localhost:5001`

#### Start Frontend Development Server
```bash
cd frontend
npm run dev
```
The frontend application will start on `http://localhost:5173`

### Production Build

#### Build Frontend
```bash
cd frontend
npm run build
```
This creates an optimized production build in `frontend/dist`

#### Start Production Server
```bash
# From project root
npm run build  # Installs dependencies and builds frontend
npm start      # Starts production server
```

The production server serves both frontend and backend from port 5001.

## Project Structure

```
meet-u/
├── backend/
│   ├── src/
│   │   ├── controllers/      # Request handlers
│   │   │   ├── auth.controller.js
│   │   │   ├── user.controller.js
│   │   │   └── chat.controller.js
│   │   ├── routes/           # API route definitions
│   │   │   ├── auth.route.js
│   │   │   ├── user.route.js
│   │   │   └── chat.route.js
│   │   ├── models/           # Database schemas
│   │   │   ├── User.js
│   │   │   └── FriendRequest.js
│   │   ├── middleware/       # Custom middleware
│   │   │   └── auth.middleware.js
│   │   ├── lib/              # Utility functions
│   │   │   ├── db.js
│   │   │   └── stream.js
│   │   └── server.js         # Application entry point
│   ├── .env                  # Environment variables (not in git)
│   └── package.json          # Backend dependencies
├── frontend/
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   ├── pages/            # Route components
│   │   ├── hooks/            # Custom React hooks
│   │   ├── lib/              # Utilities and configurations
│   │   ├── store/            # State management
│   │   ├── constants/        # Static data
│   │   ├── App.jsx           # Root component
│   │   └── main.jsx          # Application entry
│   ├── public/               # Static assets
│   ├── .env                  # Environment variables (not in git)
│   └── package.json          # Frontend dependencies
└── README.md
```

## API Documentation

### Authentication Endpoints

#### POST /api/auth/signup
Register a new user account.

**Request Body:**
```json
{
  "fullName": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Response:** `201 Created`
```json
{
  "success": true,
  "user": {
    "_id": "...",
    "fullName": "John Doe",
    "email": "john@example.com",
    "profilePic": "...",
    "isOnboarded": false
  }
}
```

#### POST /api/auth/login
Authenticate an existing user.

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Response:** `200 OK`
```json
{
  "success": true,
  "user": { ... }
}
```

#### POST /api/auth/logout
Log out the current user.

**Response:** `200 OK`
```json
{
  "success": true,
  "message": "Logout successful"
}
```

#### POST /api/auth/onboarding
Complete user profile (requires authentication).

**Request Body:**
```json
{
  "fullName": "John Doe",
  "bio": "Language enthusiast",
  "nativeLanguage": "english",
  "learningLanguage": "spanish",
  "location": "New York, USA"
}
```

**Response:** `200 OK`

#### GET /api/auth/me
Get current authenticated user (requires authentication).

**Response:** `200 OK`

### User Endpoints

All user endpoints require authentication (JWT cookie).

#### GET /api/users
Get recommended users for friend requests.

**Response:** `200 OK`
```json
[
  {
    "_id": "...",
    "fullName": "Jane Smith",
    "profilePic": "...",
    "nativeLanguage": "spanish",
    "learningLanguage": "english",
    "location": "Madrid, Spain"
  }
]
```

#### GET /api/users/friends
Get current user's friends list.

**Response:** `200 OK`

#### POST /api/users/friend-request/:id
Send a friend request to user with specified ID.

**Response:** `201 Created`

#### PUT /api/users/friend-request/:id/accept
Accept a friend request by request ID.

**Response:** `200 OK`

#### GET /api/users/friend-requests
Get incoming and accepted friend requests.

**Response:** `200 OK`
```json
{
  "incomingReqs": [...],
  "acceptedReqs": [...]
}
```

#### GET /api/users/outgoing-friend-requests
Get outgoing pending friend requests.

**Response:** `200 OK`

### Chat Endpoints

#### GET /api/chat/token
Get Stream authentication token (requires authentication).

**Response:** `200 OK`
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

## Deployment

### Prerequisites for Production

- MongoDB Atlas account (or hosted MongoDB instance)
- Stream API account
- Node.js hosting platform (Render, Railway, Heroku, etc.)

### Production Configuration

1. Set `NODE_ENV=production` in backend environment
2. Configure CORS origin to production domain
3. Enable HTTPS for secure cookie transmission
4. Use MongoDB Atlas for database hosting
5. Configure environment variables on hosting platform

### Deployment Steps

1. Build frontend: `npm run build` from project root
2. Set all environment variables on hosting platform
3. Deploy backend server
4. Backend automatically serves frontend static files
5. Configure domain and SSL certificate

### Environment Variables for Production

Ensure all environment variables are set:
- `PORT`
- `NODE_ENV=production`
- `MONGO_URI` (MongoDB Atlas connection string)
- `STEAM_API_KEY`
- `STEAM_API_SECRET`
- `JWT_SECRET_KEY`

## Security

### Implemented Security Measures

1. **Password Security**
   - bcryptjs hashing with 10 salt rounds
   - Passwords never stored in plain text
   - One-way encryption

2. **JWT Authentication**
   - Tokens expire after 7 days
   - Stored in httpOnly cookies (not accessible via JavaScript)
   - Signed with secret key

3. **Cookie Security**
   - `httpOnly` flag prevents XSS attacks
   - `sameSite: strict` prevents CSRF attacks
   - `secure` flag in production (HTTPS only)

4. **Input Validation**
   - Email format validation
   - Password length requirements (minimum 6 characters)
   - Required field checking
   - Duplicate email prevention

5. **API Protection**
   - Protected routes require valid JWT
   - Authorization checks (users can only modify their own resources)
   - CORS configuration limits allowed origins

6. **Database Security**
   - MongoDB connection string in environment variables
   - Mongoose schema validation
   - Password field excluded from query responses

### Security Best Practices

- Never commit `.env` files to version control
- Use strong, unique JWT secret keys (minimum 32 characters)
- Keep dependencies updated
- Use HTTPS in production
- Implement rate limiting for API endpoints (recommended)
- Add input sanitization for user-generated content (recommended)

## Database Schema

### Users Collection

```javascript
{
  _id: ObjectId,
  fullName: String (required),
  email: String (required, unique),
  password: String (required, hashed, minlength: 6),
  bio: String (default: ""),
  profilePic: String (default: ""),
  nativeLanguage: String (default: ""),
  learningLanguage: String (default: ""),
  location: String (default: ""),
  isOnboarded: Boolean (default: false),
  friends: [ObjectId] (references User),
  createdAt: Date (auto-generated),
  updatedAt: Date (auto-generated)
}
```

### FriendRequests Collection

```javascript
{
  _id: ObjectId,
  sender: ObjectId (required, references User),
  recipient: ObjectId (required, references User),
  status: String (enum: ["pending", "accepted"], default: "pending"),
  createdAt: Date (auto-generated),
  updatedAt: Date (auto-generated)
}
```

## Known Limitations

The following features are not currently implemented:

- Group chat functionality (only one-on-one)
- File and image sharing in messages
- Voice messages
- Message search functionality
- User blocking and reporting system
- Email verification
- Password reset/forgot password
- Advanced recommendation algorithm
- Language proficiency levels
- Scheduled calls
- Call recording UI controls

## Contributing

Contributions are welcome. Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m 'Add YourFeature'`)
4. Push to the branch (`git push origin feature/YourFeature`)
5. Open a Pull Request

## License

This project is licensed under the ISC License.

---

**Developed as a full-stack language exchange platform demonstrating real-time communication, authentication, and modern web development practices.**
