# Spotify Backend

A REST API for user authentication and music/album management, built with Node.js, Express, MongoDB, and ImageKit.

## Features

- Register, log in, and log out users
- Use cookie-based JWT authentication
- Restrict artist operations to users with the `artist` role
- Upload music files to ImageKit
- Create albums and associate music tracks with them
- Fetch music, albums, and album details

## Tech Stack

- Node.js
- Express
- MongoDB with Mongoose
- JSON Web Tokens
- bcrypt
- Multer
- ImageKit

## Getting Started

### Prerequisites

- Node.js 18 or newer
- MongoDB instance
- ImageKit account

### Installation

```bash
npm install
```

Create a `.env` file in the project root:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
```

Start the development server:

```bash
npm run dev
```

Start the server without nodemon:

```bash
npm start
```

The API runs at `http://localhost:3000`.

## API Routes

All endpoints are prefixed with `/api`.

### Authentication

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/auth/register` | Register a user or artist |
| `POST` | `/api/auth/login` | Log in and set the authentication cookie |
| `POST` | `/api/auth/logout` | Clear the authentication cookie |

#### Register

```json
{
  "username": "artist_name",
  "email": "artist@example.com",
  "password": "secure_password",
  "role": "artist"
}
```

`role` accepts `user` or `artist` and defaults to `user`.

#### Login

```json
{
  "email": "artist@example.com",
  "password": "secure_password"
}
```

You can also log in with `username` instead of `email`.

### Music

| Method | Endpoint | Access | Description |
| --- | --- | --- | --- |
| `POST` | `/api/music/upload` | Artist | Upload a music file |
| `POST` | `/api/music/album` | Artist | Create an album |
| `GET` | `/api/music` | User | Fetch all music |
| `GET` | `/api/music/albums` | User | Fetch all albums |
| `GET` | `/api/music/albums/:albumId` | User | Fetch an album and its music |

Upload a music file with the multipart field name `music`:

```bash
curl -X POST http://localhost:3000/api/music/upload \
  -H "Cookie: token=YOUR_JWT_TOKEN" \
  -F "title=Song Title" \
  -F "music=@/path/to/song.mp3"
```

Create an album:

```bash
curl -X POST http://localhost:3000/api/music/album \
  -H "Content-Type: application/json" \
  -H "Cookie: token=YOUR_JWT_TOKEN" \
  -d '{"title":"Album Title","musics":["MUSIC_ID_1","MUSIC_ID_2"]}'
```

## Authentication Notes

Authentication uses a JWT stored in the `token` cookie. The cookie is set on successful registration and login and removed on logout.

Use an account with the `artist` role for upload and album creation endpoints. Fetch endpoints currently require a `user` role.