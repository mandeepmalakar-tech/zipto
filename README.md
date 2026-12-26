# Zipto

> Zip long links into short ones.

Zipto is a full-stack URL shortener. Paste a long link, get a short one, and see how many times it was clicked.

## Why

Long links are hard to share, hard to remember and easy to break. Zipto turns any web address into a short link and keeps count of every visit.

## Features

- **Shorten links**: turn any `http` or `https` URL into a short code
- **Fast redirects**: visiting a short link sends you to the original page
- **Click counting**: every redirect increases the link’s click count
- **Input validation**: only valid URLs are accepted
- **Collision handling**: a unique constraint plus retry guarantees no two links share a code

### Planned

- [ ] Click analytics dashboard
- [ ] Custom short names
- [ ] Link expiry
- [ ] Redis caching for popular links
- [ ] Rate limiting
- [ ] Deployment

## Tech stack

| Layer    | Tech             |
| -------- | ---------------- |
| Frontend | React (Vite)     |
| Backend  | Node.js, Express |
| Database | MySQL            |
| Codes    | nanoid           |
| Testing  | Jest, Supertest  |

## System design (RADIO)

**Requirements:** shorten a link, redirect quickly, count clicks.

**Architecture:** the React client calls an Express API, which reads and writes a MySQL database. A Redis cache can sit between the API and the database later for popular links.

![URL shortener system design](screenshots/url_shortener_system_design.png)

**Data model:** a single `links` table.

```sql
CREATE TABLE links (
  id INT AUTO_INCREMENT PRIMARY KEY,
  short_code VARCHAR(10) CHARACTER SET ascii COLLATE ascii_bin NOT NULL UNIQUE,
  long_url TEXT NOT NULL,
  clicks INT NOT NULL DEFAULT 0,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Interface:**

| Method | Endpoint   | Description                               |
| ------ | ---------- | ----------------------------------------- |
| POST   | `/shorten` | Create a short link from a long URL       |
| GET    | `/:code`   | Redirect to the original URL, count click |

**Optimizations:** caching, rate limiting, input validation.

### Design decisions

- **nanoid for codes:** short, random and URL-safe. Collisions are rare, and the `UNIQUE` constraint plus a retry loop handles them.
- **MySQL over MongoDB:** the data is structured and fixed, and users, links and clicks can be related later with joins.
- **Redirect lookups by indexed code:** the unique index on `short_code` keeps lookups fast.

## Getting started

### Prerequisites

- Node.js 18+
- MySQL 8+

### Setup

```bash
git clone https://github.com/mandeepmalakar-tech/zipto.git
cd zipto

# backend
cd server
npm install

# frontend (new terminal)
cd client
npm install
npm run dev
```

### Environment variables

Create `server/.env`:

```
PORT=3000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_password
DB_NAME=zipto
```

Never commit your `.env` file.

## Running tests

```bash
cd server
npm test
```

## Project structure

```
zipto/
├── server/
│   ├── routes/
│   ├── controllers/
│   ├── db/
│   └── server.js
└── client/
    └── src/
        ├── pages/
        ├── components/
        └── api/
```

## What I learned

- Designing a system with the RADIO approach before writing code
- Handling random-code collisions with a unique constraint and retries
- Choosing a SQL database for structured data

## Author

Built by Mandeep.

## License

MIT
