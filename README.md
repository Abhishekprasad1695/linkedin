

A full-stack LinkedIn-style social networking application built with the MERN stack.  
Users can create accounts, update their profiles, create posts, like and comment on posts, and explore a simple professional feed.

---

## ✨ Features

- *User Authentication*
  - Register / Login with email and password
  - Passwords stored securely (hashed)
  - JWT-based authentication (or session-based, depending on your implementation)

- *User Profiles*
  - View and edit basic profile information (name, headline, about, etc.)
  - Profile photo / avatar support (if implemented)
  - Basic “LinkedIn-like” layout for the user section

- *Posts / Feed*
  - Create text posts (optionally with image)
  - View global feed of posts
  - Like / unlike posts
  - (Optional) Comment on posts

- *Responsive UI*
  - Frontend built with React (and Vite)
  - Works on desktop resolutions (basic mobile responsiveness can be added)

---

## 🧰 Tech Stack

*Frontend*
- React
- Vite
- Axios / Fetch for API calls
- CSS / Tailwind / other styling (depending on your setup)

*Backend*
- Node.js
- Express.js
- MongoDB with Mongoose
- JSON Web Tokens (JWT) for auth (if used)

*Other*
- Nodemon for backend development
- dotenv for environment variables

---

## ✅ Prerequisites

Make sure you have installed:

- *Node.js* (recommended: latest LTS version, e.g. 18+)
- *npm* (comes with Node)
- *MongoDB*
  - Local MongoDB instance *or*
  - MongoDB Atlas connection string

---

## 📁 Project Structure

```bash
LinkedIn/
 ├── backend/
 │    ├── index.js              # Entry point for Express server
 │    ├── package.json
 │    ├── src/                  # (controllers, models, routes, middleware, config, etc.)
 │    └── ...
 ├── frontend/
 │    ├── index.html
 │    ├── package.json
 │    ├── vite.config.js
 │    └── src/                  # React components, pages, hooks, services, etc.
 └── README.md
