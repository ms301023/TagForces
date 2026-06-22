# 🚀 TagForce — Codeforces Problem Finder

TagForce is a full-stack web application designed to simplify Codeforces problem discovery using intelligent tag-based filtering and dynamic search capabilities.

Built using **React**, **FastAPI**, and the **Codeforces API**, the platform helps competitive programmers efficiently search and filter problems based on rating, difficulty, tags, and problem count.

---

## ✨ Features

- 🔍 Search Codeforces problems using tags
- 🎯 Dynamic filtering by:
  - Rating
  - Difficulty
  - Problem count
- ⚡ FastAPI backend with optimized API responses
- 💻 Responsive and modern React frontend
- 🔄 Real-time data fetching using Codeforces public APIs
- 📱 Clean and user-friendly UI

---

## 🛠️ Tech Stack

### Frontend
- React.js
- JavaScript
- HTML/CSS
- Tailwind CSS

### Backend
- FastAPI
- Python
- REST APIs

### APIs
- Codeforces Public API

---

## 📂 Project Structure

```bash
TagForces/
│
├── backend/
│   ├── main.py
│   ├── routes/
│   ├── services/
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   ├── components/
│   ├── pages/
│   └── package.json
│
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/ms301023/TagForces.git
cd TagForces
```

---

## 🔧 Backend Setup (FastAPI)

### Navigate to backend directory

```bash
cd backend
```

### Create virtual environment

```bash
python -m venv venv
```

### Activate virtual environment

#### Windows
```bash
venv\Scripts\activate
```

#### Mac/Linux
```bash
source venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run FastAPI server

```bash
uvicorn main:app --reload
```

Backend runs on:

```bash
http://127.0.0.1:8000
```

---

## 💻 Frontend Setup (React)

### Navigate to frontend directory

```bash
cd frontend
```

### Install dependencies

```bash
npm install
```

### Start development server

```bash
npm run dev
```

Frontend runs on:

```bash
http://localhost:5173
```

---

## 📸 Screenshots

### Home Page
<img width="100%" alt="TagForce Home" src="YOUR_SCREENSHOT_LINK_HERE"/>

### Problem Filtering
<img width="100%" alt="Filtering UI" src="YOUR_SCREENSHOT_LINK_HERE"/>

---

## 🔍 API Endpoints

### Get Problems

```http
GET /problems
```

### Filter Problems

```http
GET /problems?rating=1200&tag=dp
```

---

## 🎯 Future Improvements

- ✅ User authentication
- ✅ Bookmark favorite problems
- ✅ Contest recommendation system
- ✅ AI-powered problem suggestions
- ✅ Personalized learning roadmap

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Add feature"
```

4. Push to GitHub

```bash
git push origin feature-name
```

5. Open a Pull Request

---

## 📜 License

This project is licensed under the MIT License.

---

## 👩‍💻 Author

### Meethi Saxena

- GitHub: https://github.com/ms301023
- LinkedIn: https://www.linkedin.com/in/meethi-saxena-9828122bb/
- LeetCode: https://leetcode.com/u/solver_1111/

---

## ⭐ Support

If you liked the project, consider giving it a ⭐ on GitHub!
