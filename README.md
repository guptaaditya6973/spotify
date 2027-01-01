# Spotify Backend

A REST API for a music streaming-style application built with Node.js, Express, and MongoDB. It supports user and artist authentication, music uploads, and album management.

## Features

- User registration, login, and logout with JWT cookies
- Role-based access for `user` and `artist` accounts
- Password hashing with bcrypt
- Music file uploads through ImageKit
- Music and album listing
- MongoDB models for users, music, and albums

## Tech Stack

- Node.js
- Express 5
- MongoDB and Mongoose
- JSON Web Tokens
- bcryptjs
- Multer
- ImageKit

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm
- A MongoDB database
- An ImageKit account and private key

### Installation

```bash
git clone https://github.com/guptaaditya6973/spotify.git
cd spotify
npm install
```

### Environment Variables

Create a `.env` file in the project root:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
```

| Variable | Description |
| --- | --- |
| `MONGO_URI` | MongoDB connection string used by Mongoose |
| `JWT_SECRET` | Secret used to sign and verify JWTs |
| `IMAGEKIT_PRIVATE_KEY` | Private key used to upload music files to ImageKit |

### Run the Server

Development mode with Nodemon:

```bash
npm run dev
```

Production mode:

```bash
npm start
```

The server runs on `http://localhost:3000`.

## API Overview

Authentication uses an HTTP cookie named `token`.

### Authentication

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/auth/register` | Public | Register a user or artist |
| `POST` | `/api/auth/login` | Public | Log in and set the authentication cookie |
| `POST` | `/api/auth/logout` | Public | Clear the authentication cookie |

Example registration request:

```json
{
  "username": "example_artist",
  "email": "artist@example.com",
  "password": "secure-password",
  "role": "artist"
}
```

Supported roles are `user` and `artist`. Login can use either `username` or `email` with `password`.

### Music

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/music/upload` | Artist | Upload and create a music record |
| `POST` | `/api/music/album` | Artist | Create an album |
| `GET` | `/api/music/` | User | List all music |
| `GET` | `/api/music/albums` | User | List all albums |
| `GET` | `/api/music/albums/:albumId` | User | Get an album and its music |

Artist upload example:

```bash
curl -X POST http://localhost:3000/api/music/upload \
  -H "Cookie: token=<jwt-token>" \
  -F "title=Example Song" \
  -F "music=@./example.mp3"
```

Album creation example:

```bash
curl -X POST http://localhost:3000/api/music/album \
  -H "Cookie: token=<jwt-token>" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Example Album",
    "musics": ["<music-object-id>", "<music-object-id>"]
  }'
```

## Project Structure

```text
spotify/
├── server.js
├── src/
│   ├── app.js
│   ├── controllers/
│   ├── db/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   └── services/
└── package.json
```

## Notes

- API authentication is cookie-based; send the `token` cookie on protected requests.
- Artist operations require a registered account with the `artist` role.
- User listing operations require a registered account with the `user` role.
- Uploaded music is stored in the `yt-complete-backend/music` ImageKit folder.