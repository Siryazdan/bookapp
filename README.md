# 📚 BookApp

A full-stack web app for keeping your personal book collection. Users create an account, log in, and add, edit or delete their own books.

Built with **Spring Boot** (backend) and **Vue 3** (frontend).

## Features

- Register and log in (JWT authentication)
- Add, edit and delete books (each user sees only their own books)
- Book covers via image URL
- Filter books by genre
- Light and dark mode
- Works on mobile and desktop

## Tech Stack

| Part | Technologies |
|---|---|
| Backend | Java 17, Spring Boot 3, Spring Security, JWT, Spring Data JPA |
| Frontend | Vue 3, Vite, Pinia, Vue Router, Axios, Tailwind CSS |
| Database | MySQL |

## Project Structure

```
bookapp/
├── backend/    Spring Boot REST API (port 8081)
└── frontend/   Vue 3 app (port 5175)
```

## Getting Started

**You need:** Java 17, Node.js and MySQL.

**1. Create the database**

```sql
CREATE DATABASE bookapp;
```

**2. Start the backend**

```bash
cd backend
export DB_PASSWORD=your_mysql_password   # Windows: $env:DB_PASSWORD="..."
./mvnw spring-boot:run
```

**3. Start the frontend**

```bash
cd frontend
npm install
npm run dev
```

Then open http://localhost:5175

### Settings (environment variables)

| Variable | Default | Description |
|---|---|---|
| `DB_URL` | `jdbc:mysql://localhost:3306/bookapp` | Database URL |
| `DB_USERNAME` | `root` | Database user |
| `DB_PASSWORD` | *(empty)* | Database password |
| `JWT_SECRET` | demo key | Key for signing logins. Use your own in production |
| `CORS_ORIGINS` | `http://localhost:5173,http://localhost:5175` | Allowed frontend URLs |

## API

| Method | Endpoint | Login needed | Description |
|---|---|---|---|
| POST | `/api/auth/register` | No | Create an account |
| POST | `/api/auth/login` | No | Log in and get a token |
| GET | `/api/books` | Yes | List your books |
| GET | `/api/books/{id}` | Yes | Get one book |
| POST | `/api/books` | Yes | Add a book |
| PUT | `/api/books/{id}` | Yes | Update a book |
| DELETE | `/api/books/{id}` | Yes | Delete a book |

## Author

**Armin Jazdanpanahi** · [GitHub](https://github.com/Siryazdan) · arminyazdanpanahi3@gmail.com
