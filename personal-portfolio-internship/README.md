# Personal Portfolio Website — Internship Project

A responsive full-stack portfolio built with HTML, CSS, JavaScript, Node.js, Express and MongoDB.

## 1. Requirements
- Node.js 18 or newer
- A MongoDB database (MongoDB Atlas free cluster is suitable)
- VS Code (recommended)

## 2. Run locally
1. Extract this ZIP and open the folder in VS Code.
2. Open a terminal in this folder.
3. Install packages:
   ```bash
   npm install
   ```
4. Copy `.env.example` to a new file named `.env`.
5. In `.env`, replace the example `MONGODB_URI` with your MongoDB Atlas connection string.
6. Start the app:
   ```bash
   npm start
   ```
7. Open `http://localhost:3000` in your browser.

The health check is at `http://localhost:3000/api/health`.

## 3. Set up MongoDB Atlas
1. Create a MongoDB Atlas account and a free database cluster.
2. Create a database user and password.
3. In Network Access, allow your development IP address. For a temporary deployment test, Atlas may allow access from `0.0.0.0/0`; use this carefully and use a strong database password.
4. Select Connect → Drivers and copy the Node.js connection string.
5. Put the connection string in `.env` as `MONGODB_URI=...`. Replace the username, password and database name. Do not share `.env` or upload it to GitHub.

## 4. Personalize before submission
Search `public/index.html` for these placeholders and replace them:
- `Your Name`
- `YN` (initials in the illustration)
- `Your College Name` and `Your Study Years`
- `your.email@example.com`
- About-me paragraph
- Skills: keep only technologies you can honestly discuss
- Project examples: replace with your actual work, or clearly label them as sample concepts until completed
- Salem, Tamil Nadu: change if needed

Also update the page title and description near the top of `public/index.html`.

## 5. How the project works
- `public/index.html`: page content and sections.
- `public/style.css`: responsive layout and visual design.
- `public/script.js`: mobile navigation and contact form submission.
- `server.js`: Express server, API routes and MongoDB connection.
- `Message` model: stores a contact form submission with name, email, message and date.
- `POST /api/contact`: validates and saves a contact message.
- `GET /api/health`: confirms that the API is running.

## 6. Deploy
A simple option is Render:
1. Push the project to your own GitHub repository (do not commit `.env`).
2. Create a new Web Service on Render and connect the repository.
3. Build command: `npm install`
4. Start command: `npm start`
5. Add environment variable `MONGODB_URI` in Render using your Atlas connection string.
6. Deploy and test the live site and contact form.

## 7. Demo checklist
- [ ] Home, About, Skills, Projects, Education and Contact sections display.
- [ ] Navigation works on desktop and mobile.
- [ ] Contact form rejects empty or invalid email fields.
- [ ] A valid contact form message is saved in MongoDB.
- [ ] `/api/health` returns a successful status.
- [ ] Site is deployed and the live URL opens.
- [ ] Replace every placeholder and check spelling before submitting.

## Important
This is a starter project, not a completed personal submission yet. Personalize it, connect your own database, run it, test it and understand the main files before submitting it as your internship work.
