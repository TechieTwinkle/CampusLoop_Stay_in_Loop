# CampusLoop_Stay_in_Loop
CampusLoop 🎓🔄

A campus-exclusive social network, events hub, and community platform built for verified @chitkara.edu.in students.

Overview

CampusLoop brings students, clubs, departments, and campus events together in a single verified digital space. By enforcing @chitkara.edu.in email registration with HMAC-SHA256 6-digit OTP verification, CampusLoop ensures every profile, post, event RSVP, and community member belongs to a real student on campus.

Key Features

Campus-Exclusive Authentication & Security

Domain-restricted registration (@chitkara.edu.in) with bcryptjs password hashing (cost factor 12).

Cryptographically secure 6-digit email OTP verification via Nodemailer + Gmail SMTP, hashed with HMAC-SHA256 and verified using timing-safe comparison (crypto.timingSafeEqual).

7-day stateless JWT session authentication (Bearer tokens) and route-level protection middleware.

Real-Time Campus Feed

Publish posts with automatic #hashtag extraction, category tagging (general, events, clubs, academics, placements), and photo attachments.

Atomic post interactions ($addToSet / $pull / $inc) for likes, bookmarks, and threaded comments with optimistic UI updates.

Student Profiles & Cloudinary Media Pipeline

Edit student bio, department, graduation year, privacy mode, and profile avatar.

Direct memory-buffer image streaming to Cloudinary v2 via Multer (5 MB limit, MIME-type validated, zero local disk storage).

Social Graph & Campus Directory

Discover classmates across departments, follow/unfollow peers, and maintain synchronized followerCount and followingCount metrics.

Communities & Clubs

Browse and join campus clubs and academic departments with idempotent database seeding (ensureSeeded) and persisted membership counts.

Campus Events & RSVPs

Chronological event schedule (HackLoop 2026, Placement Talk, Open Mic Night, etc.) with generative poster art and one-click Register / Interested RSVP persistence.

Live Activity Notifications

Event-driven notifications triggered on post likes, comments, and new follows, complete with unread badge counts, 15-second background polling, and individual/bulk mark-as-read actions.

System Architecture

flowchart TB
    subgraph Client["Frontend (React 19 + Vite + Tailwind CSS 4)"]
        Pages["Pages: Home, Explore, Events, Communities, Notifications, Profile"]
        AuthCtx["AuthContext.jsx (JWT & Session Hydration)"]
        DataCtx["DataContext.jsx (Parallel Fetch + Optimistic UI + 15s Polling)"]
        ApiClient["services/api.js (JSON & FormData Fetch Wrapper)"]
        Pages --> AuthCtx
        Pages --> DataCtx
        AuthCtx --> ApiClient
        DataCtx --> ApiClient
    end

    subgraph Server["Backend (Node.js + Express REST API)"]
        AuthMW["authMiddleware.js (JWT Verification)"]
        UploadMW["uploadMiddleware.js (Multer Memory Storage)"]
        Controllers["Controllers: Auth, User, Post, Upload, Follow, Community, Event, Notification"]
        ApiClient -- "HTTPS + Bearer JWT" --> AuthMW
        AuthMW --> UploadMW --> Controllers
    end

    subgraph Cloud["Cloud & External Infrastructure"]
        Mongo[("MongoDB Atlas (7 Collections)")]
        Cloudinary["Cloudinary v2 CDN"]
        SMTP["Gmail SMTP (Nodemailer)"]
        Controllers <--> Mongo
        Controllers <--> Cloudinary
        Controllers --> SMTP
    end



Tech Stack

Layer

Technologies

Frontend

React 19, Vite, Tailwind CSS 4, Custom SVG Graphics & Poster Art

Backend

Node.js, Express.js, Helmet, CORS, Cookie-Parser

Database

MongoDB Atlas, Mongoose ODM (Compound Indexes & TTL Expiry)

Authentication

JSON Web Tokens (jsonwebtoken), bcryptjs, Node crypto (HMAC-SHA256)

Media & Email

Cloudinary v2 SDK, Multer (Memory Storage), Nodemailer (Gmail SMTP)

Project Structure

CampusLoop/
├── backend/
│   ├── src/
│   │   ├── config/
│   │   │   ├── db.js                     # MongoDB Atlas connection handler
│   │   │   └── cloudinary.js             # Cloudinary v2 SDK configuration
│   │   ├── controllers/
│   │   │   ├── authController.js         # Register, Verify OTP, Resend OTP, Login, GetMe
│   │   │   ├── userController.js         # Profile read & update (name, dept, year, bio, avatar)
│   │   │   ├── uploadController.js       # Stream image buffer to Cloudinary
│   │   │   ├── postController.js         # Feed, Create, Like, Save, Comment, Delete
│   │   │   ├── followController.js       # Campus directory & Follow/Unfollow graph
│   │   │   ├── communityController.js    # Auto-seeded Clubs & Departments
│   │   │   ├── eventController.js        # Auto-seeded Campus Events & RSVPs
│   │   │   └── notificationController.js # Activity inbox & mark-as-read handlers
│   │   ├── middleware/
│   │   │   ├── authMiddleware.js         # Bearer JWT verification & req.user attachment
│   │   │   └── uploadMiddleware.js       # Multer 5MB image validation
│   │   ├── models/
│   │   │   ├── User.js                   # Student identity & denormalized counters
│   │   │   ├── VerificationCode.js       # Hashed OTPs with 10-minute TTL index
│   │   │   ├── Post.js                   # Feed posts, likes, saves & embedded comments
│   │   │   ├── Follow.js                 # Directed follower -> following edges
│   │   │   ├── Community.js              # Clubs & departments
│   │   │   ├── Event.js                  # Campus events & poster art metadata
│   │   │   └── Notification.js           # Persistent activity alerts
│   │   ├── routes/                       # Express routers (/api/*)
│   │   ├── utils/                        # OTP generation, HMAC hashing & email templates
│   │   └── server.js                     # Express application entry point
│   └── package.json
│
├── frontend/
│   ├── src/
│   │   ├── components/                   # Reusable UI, Avatar, Composer, PostCard, PosterArt
│   │   ├── context/                      # AuthContext.jsx & DataContext.jsx
│   │   ├── pages/                        # Landing, Home, Explore, Events, Communities, Notifications, Profile
│   │   ├── services/                     # api.js HTTP client
│   │   └── utils/                        # Time formatting & helpers
│   └── package.json
│
└── README.md



Getting Started

Prerequisites

Node.js v18+ and npm

MongoDB Atlas cluster URI

Cloudinary account (Cloud Name, API Key, API Secret)

Gmail App Password (for Nodemailer OTP emails)

1. Clone the Repository

git clone https://github.com/<your-username>/CampusLoop.git
cd CampusLoop



2. Backend Setup

cd backend
npm install



Create a .env file inside backend/ with the following variables:

PORT=5000
CLIENT_URL=http://localhost:5173

# MongoDB Atlas
MONGO_URI=mongodb+srv://<username>:<password>@cluster0.xxxxx.mongodb.net/campusloop?retryWrites=true&w=majority

# Security & OTP
JWT_SECRET=your_super_secret_jwt_key_here
OTP_SECRET=your_super_secret_hmac_otp_key_here

# Gmail SMTP (Nodemailer)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_16_char_gmail_app_password
EMAIL_FROM="CampusLoop <your_email@gmail.com>"

# Cloudinary Media Storage
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret



Start the backend server:

npm run dev



3. Frontend Setup

Open a second terminal:

cd frontend
npm install



(Optional) Create a .env file inside frontend/ if your backend runs on a custom URL:

VITE_API_URL=http://localhost:5000/api



Start the Vite development server:

npm run dev



Open http://localhost:5173 in your browser.

REST API Reference

Module

Method

Endpoint

Auth

Description

Health

GET

/api/health

No

Verify backend server status

Auth

POST

/api/auth/register

No

Register @chitkara.edu.in account & send 6-digit OTP

Auth

POST

/api/auth/verify-otp

No

Verify email OTP & activate student account

Auth

POST

/api/auth/resend-otp

No

Issue a fresh OTP & invalidate previous code

Auth

POST

/api/auth/login

No

Authenticate student & return 7-day JWT

Auth

GET

/api/auth/me

Yes

Fetch authenticated student profile

Users

PATCH

/api/users/me

Yes

Update name, department, year, bio, avatar, isPrivate

Uploads

POST

/api/uploads/image

Yes

Upload avatar or post photo to Cloudinary

Posts

GET

/api/posts

Yes

Fetch newest-first campus feed with liked/saved flags

Posts

POST

/api/posts

Yes

Publish post, extract #hashtags, increment postCount

Posts

POST

/api/posts/:id/like

Yes

Toggle like & trigger 'like' notification

Posts

POST

/api/posts/:id/save

Yes

Toggle post bookmark

Posts

POST

/api/posts/:id/comments

Yes

Add comment & trigger 'comment' notification

Posts

DELETE

/api/posts/:id

Yes

Delete own post & decrement postCount

Follows

GET

/api/follows/people

Yes

List verified campus students with following status

Follows

POST

/api/follows/:userId

Yes

Toggle follow, sync counts & trigger 'follow' notification

Communities

GET

/api/communities

Yes

List campus clubs & departments (auto-seeds on first load)

Communities

POST

/api/communities/:id/join

Yes

Toggle community membership

Events

GET

/api/events

Yes

List chronological campus events (auto-seeds on first load)

Events

POST

/api/events/:id/rsvp

Yes

Toggle event RSVP (going)

Notifications

GET

/api/notifications

Yes

Fetch latest 50 activity notifications

Notifications

PATCH

/api/notifications/:id/read

Yes

Mark a single notification as read

Notifications

PATCH

/api/notifications/read-all

Yes

Mark all unread notifications as read

License

Developed as a full-stack academic project for Chitkara University students.
