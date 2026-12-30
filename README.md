# 🚀 LifeVault AI Pro

### Your Personal Knowledge Management Workspace

LifeVault AI Pro is a modern personal knowledge management application designed to help users organize, manage, and access their information in one place.

It provides a clean and responsive dashboard where users can create notes, organize collections, search information, and pin important notes for quick access.

## ✨ Features

- 📝 **Create Notes** – Create and manage personal notes.
- 📚 **Collections** – Organize notes into collections.
- 🔍 **Search** – Quickly find notes using search.
- 📌 **Pin Notes** – Keep important notes easily accessible.
- 📊 **Dashboard** – Manage your knowledge from one place.
- 📱 **Responsive Design** – Works across different screen sizes.
- 💾 **Database Support** – Supports MongoDB for persistent data storage.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML | Structure |
| CSS | Styling and responsive UI |
| JavaScript | Frontend functionality |
| Node.js | Backend runtime |
| Express.js | Backend framework |
| MongoDB | Database |
| Mongoose | Database management |

## 📂 Project Structure

```text
LifeVault-AI-Pro/
│
├── backend/
│   ├── node_modules/
│   ├── .env.example
│   ├── package.json
│   └── server files
│
├── .gitignore
├── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Open Project Folder

```bash
cd LifeVault-AI-Pro
```

### 3. Navigate to Backend

```bash
cd backend
```

### 4. Install Dependencies

```bash
npm install
```

### 5. Configure Environment Variables

Create a `.env` file using the provided example:

```bash
cp .env.example .env
```

Optionally configure your MongoDB connection using `MONGODB_URI`.

### 6. Start the Development Server

```bash
npm run dev
```

### 7. Open in Browser

```text
http://localhost:5000
```

**Note:** If MongoDB is not configured, the application uses temporary in-memory storage. Data will reset when the server restarts.

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/health` | Check server health |
| GET | `/api/notes` | Fetch notes |
| POST | `/api/notes` | Create a note |
| PATCH | `/api/notes/:id/pin` | Pin a note |
| DELETE | `/api/notes/:id` | Delete a note |

Search notes using:

```text
GET /api/notes?q=keyword
```

## 🚧 Future Improvements

- User authentication and authorization.
- AI-powered note summaries.
- File and image attachments.
- Automated testing.
- Cloud deployment.
- Improved AI-based knowledge search.

## 🎯 Project Goal

The main goal of LifeVault AI Pro is to build a smart and organized digital workspace that makes personal knowledge management easier, faster, and more efficient.

## 👨‍💻 Developer

**Dilip Kumar**

B.Tech – Computer Science and Engineering

Interested in Backend Development, Artificial Intelligence, Machine Learning, and Data Structures & Algorithms.

---

⭐ If you find this project useful, consider giving it a star on GitHub!

