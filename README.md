# ✅ ToDo App with Flask

A clean and responsive task management web application built with **Flask** and **SQLite**, styled with **Semantic UI**.

---

## 📸 Preview

> A simple yet functional to-do list where you can add, complete, and delete tasks — all persisted in a local database.

---

## 🚀 Features

- Add new tasks with a title
- Mark tasks as complete / incomplete (toggle)
- Delete tasks
- Persistent storage using SQLite
- Responsive UI with Semantic UI

---

## 🛠️ Tech Stack

| Layer      | Technology        |
|------------|-------------------|
| Backend    | Python / Flask    |
| Database   | SQLite + SQLAlchemy |
| Frontend   | HTML + Semantic UI |
| Templating | Jinja2            |

---

## 📁 Project Structure

```
ToDo-APP-with-Flask/
│
├── app.py              # Main Flask application & routes
├── templates/
│   └── index.html      # Frontend template (Jinja2)
├── instance/
│   └── db.sqlite       # Auto-generated SQLite database
└── README.md
```

---

## ⚙️ Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/AmiraAbdEl-Rahman/ToDo-APP-with-Flask.git
cd ToDo-APP-with-Flask
```

### 2. Create a Virtual Environment

```bash
python -m venv venv

# Activate on Windows
venv\Scripts\activate

# Activate on macOS/Linux
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install flask flask-sqlalchemy
```

### 4. Run the App

```bash
python app.py
```

Then open your browser and go to: [http://127.0.0.1:5000](http://127.0.0.1:5000)

---

## 🗄️ Database

The app uses **SQLite** via **Flask-SQLAlchemy**. The database is automatically created on first run at `instance/db.sqlite`.

**Todo Model:**

| Column    | Type      | Description              |
|-----------|-----------|--------------------------|
| `id`      | Integer   | Primary key              |
| `title`   | String    | Task title (required)    |
| `complete`| Boolean   | Completion status        |

---

## 🔗 API Routes

| Method | Route               | Description          |
|--------|---------------------|----------------------|
| GET    | `/`                 | Display all todos    |
| POST   | `/add`              | Add a new todo       |
| GET    | `/update/<id>`      | Toggle complete status |
| GET    | `/delete/<id>`      | Delete a todo        |

---


**Amira Abd El-Rahman**  
GitHub: [@AmiraAbdEl-Rahman](https://github.com/AmiraAbdEl-Rahman)
