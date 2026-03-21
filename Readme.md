# VideoHub Backend API

A production-grade REST API for a video hosting platform built with Node.js, Express.js, and MongoDB. Implements industry-standard authentication, file handling, and social features similar to YouTube.

## Features

### Authentication & Security
- JWT-based auth with **access token + refresh token rotation**
- Passwords hashed with **bcrypt**
- Protected routes via custom middleware
- Secure cookie handling for token storage

### User Management
- Register / login / logout
- Update account details, avatar, and cover image
- Change password
- Fetch user channel profile with subscriber count
- Watch history tracking

### Video
- Upload videos and thumbnails to **Cloudinary**
- Publish / unpublish toggle
- Update video details
- Delete videos
- Paginated video feed

### Social Features
- Like / unlike videos, comments, and tweets
- Subscribe / unsubscribe to channels
- Comment on videos, update and delete comments
- Tweet-style posts (create, update, delete)

### Dashboard & Analytics
- Channel stats: total views, subscribers, videos, likes
- Fetch all videos for a channel

## Tech Stack

| Layer | Technology |
|---|---|
| Runtime | Node.js |
| Framework | Express.js |
| Database | MongoDB + Mongoose |
| Auth | JWT (access + refresh tokens) |
| File Storage | Cloudinary + Multer |
| Security | bcrypt, cookie-parser, CORS |
| Code Quality | Prettier |

## Project Structure

```
src/
├── controllers/     # Route handlers (auth, video, comment, like, subscription...)
├── models/          # Mongoose schemas (User, Video, Comment, Like, Tweet...)
├── routes/          # Express routers
├── middlewares/     # Auth verification, Multer file upload
├── utils/           # ApiError, ApiResponse, asyncHandler, Cloudinary helper
└── db/              # MongoDB connection
```

## Getting Started

### Prerequisites
- Node.js 18+
- MongoDB (local or Atlas)
- Cloudinary account

### Setup

```bash
# Clone the repo
git clone https://github.com/gurpreet-singh-ji/backend
cd backend

# Install dependencies
npm install

# Configure environment
cp .env.example .env
# Fill in: MONGODB_URI, JWT_SECRET, CLOUDINARY_* credentials

# Start dev server
npm run dev
```

### Environment Variables

```env
PORT=8000
MONGODB_URI=mongodb+srv://...
CORS_ORIGIN=*

ACCESS_TOKEN_SECRET=your_secret
ACCESS_TOKEN_EXPIRY=1d
REFRESH_TOKEN_SECRET=your_secret
REFRESH_TOKEN_EXPIRY=10d

CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
```

## API Endpoints

### Auth
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/users/register` | Register with avatar upload |
| POST | `/api/v1/users/login` | Login, returns access + refresh tokens |
| POST | `/api/v1/users/logout` | Logout, clears tokens |
| POST | `/api/v1/users/refresh-token` | Rotate refresh token |
| PATCH | `/api/v1/users/change-password` | Update password |
| GET | `/api/v1/users/current-user` | Get logged-in user |
| GET | `/api/v1/users/c/:username` | Get channel profile |
| GET | `/api/v1/users/history` | Get watch history |

### Videos
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/videos` | Get all videos (paginated) |
| POST | `/api/v1/videos` | Upload video |
| GET | `/api/v1/videos/:id` | Get video by ID |
| PATCH | `/api/v1/videos/:id` | Update video |
| DELETE | `/api/v1/videos/:id` | Delete video |
| PATCH | `/api/v1/videos/toggle/:id` | Toggle publish status |

### Social
| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/likes/toggle/v/:videoId` | Like/unlike video |
| POST | `/api/v1/subscriptions/c/:channelId` | Subscribe/unsubscribe |
| GET | `/api/v1/comments/:videoId` | Get comments |
| POST | `/api/v1/comments/:videoId` | Add comment |
| GET | `/api/v1/dashboard/stats` | Channel analytics |

## Key Technical Decisions

**Refresh token rotation** — access tokens expire in 1 day; refresh tokens in 10 days and are rotated on every use, stored in the DB and invalidated on logout. This prevents token theft without forcing frequent re-logins.

**asyncHandler wrapper** — all controller functions are wrapped in a higher-order `asyncHandler` utility that catches async errors and forwards them to Express's error middleware, eliminating try/catch boilerplate across 20+ controllers.

**Cloudinary + Multer pipeline** — files are temporarily stored on disk via Multer, uploaded to Cloudinary, then the local temp file is cleaned up regardless of success or failure, preventing disk bloat.

**MongoDB aggregation pipelines** — channel profile and watch history endpoints use `$lookup`, `$addFields`, and `$project` stages instead of multiple queries, keeping response times low.

## Author

**Gurpreet Singh** — [GitHub](https://github.com/gurpreet-singh-ji) · [LinkedIn](https://linkedin.com/in/gurpreetsingh-ji)
