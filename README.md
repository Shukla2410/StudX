<div align="center">

# 🤝 StudX (Mitra) — AI-Powered Student Community Platform

**An all-in-one full-stack campus ecosystem combining academic resource sharing, PG & shop discovery, real-time peer chat, a student marketplace, and AI-powered study & roadmap tools.**

[![React](https://img.shields.io/badge/Frontend-React%2019-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Styling-Tailwind%20CSS%20%2B%20DaisyUI-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Node.js](https://img.shields.io/badge/Backend-Express%205%20%2F%20Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Socket.IO](https://img.shields.io/badge/Realtime-Socket.IO-010101?style=for-the-badge&logo=socketdotio&logoColor=white)](https://socket.io/)
[![FastAPI](https://img.shields.io/badge/AI%20Service-FastAPI%20%2B%20LangChain-009688?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)

[Overview](#-overview) • [Key Features](#-key-features) • [Architecture](#%EF%B8%8F-system-architecture) • [Project Structure](#-project-structure) • [Getting Started](#-getting-started) • [API Overview](#-api--service-endpoints)

</div>

---

## 🌟 Overview

College students typically juggle separate WhatsApp groups, Google Drive folders, Telegram channels, and ad-hoc listings to find PGs, notes, project teammates, and study help. **StudX (Mitra)** unifies these workflows into a single platform:

| Without StudX | With StudX (Mitra) |
| --- | --- |
| Scattered WhatsApp & Drive links for notes | Centralized subject-wise notes upload, preview & download |
| Unverified word-of-mouth PG & shop hunting | Dedicated PG & nearby campus shop directory with details |
| Static PDFs or generic search for learning paths | Interactive **AI-generated skill roadmap graphs** with topic breakdowns |
| Fragmented peer messaging | Built-in **real-time room chat** powered by Socket.IO |
| Separate platforms for campus buying/selling | Integrated **student marketplace** & **project showcase** |

---

## ✨ Key Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🗺️ AI Skills Roadmap Generator</h3>
      <ul>
        <li>Generates structured, multi-level learning graphs (<code>Beginner</code> → <code>Intermediate</code> → <code>Advanced</code>) with estimated study hours.</li>
        <li>Interactive node-and-edge visualization via <strong>React Flow</strong> &amp; <strong>Dagre</strong>.</li>
        <li>Click any topic node to generate deep-dive study guides via the Python RAG/LLM pipeline.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🤖 AI Study Assistant Chatbot</h3>
      <ul>
        <li>In-app AI chat offcanvas for instant academic Q&amp;A, concept explanations, and study help.</li>
        <li>Powered by <strong>Groq</strong> (<code>llama-3.1-8b-instant</code>) through the Express backend.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📚 Academic Notes Repository</h3>
      <ul>
        <li>Upload and share subject-wise notes, PDFs, and study materials via <strong>Multer</strong>.</li>
        <li>Built-in browser preview headers for PDF documents and static file serving.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>💬 Real-Time Peer Chat</h3>
      <ul>
        <li>Instant messaging and room-based discussions powered by <strong>Socket.IO</strong>.</li>
        <li>Live online-user tracking and persistent message storage in <strong>MongoDB</strong>.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🏠 PG &amp; Campus Shop Discovery</h3>
      <ul>
        <li>Browse verified PG accommodations with dedicated detail pages (<code>/pg/:id</code>).</li>
        <li>Explore nearby campus shops and essential local services (<code>/shops</code>).</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🛒 Marketplace, Projects &amp; Auth</h3>
      <ul>
        <li>Student buy-sell marketplace for books, electronics, and campus essentials.</li>
        <li>Project showcase &amp; user profile management with <strong>JWT</strong> + <strong>bcrypt</strong> authentication.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🏗️ System Architecture

StudX runs as three coordinated services: a **React** client (`:3000`), an **Express + Socket.IO** API server (`:8000`), and a **FastAPI** AI microservice (`:8001`) backed by **FAISS**, **SentenceTransformers**, and **LangChain + Groq**.

```mermaid
flowchart LR
    User(["🎓 Student Browser<br/>React 19 + Tailwind + React Flow<br/>localhost:3000"])

    subgraph Backend["Node.js Backend (:8000)"]
        API["Express 5 REST API<br/>JWT Auth • Multer Uploads • Chatbot"]
        WS["Socket.IO Server<br/>Rooms & Live Messaging"]
    end

    subgraph AIService["Python AI Microservice (:8001)"]
        FastAPI["FastAPI Server<br/>/generate_roadmap & /generate_topic"]
        RAG["FAISS VectorDB + SentenceTransformers<br/>+ Cache Manager"]
        LLM["LangChain + Groq<br/>Llama 4 Scout 17B"]
    end

    DB[("🍃 MongoDB<br/>Users • Notes • Projects<br/>Marketplace • Messages")]

    User <-->|"HTTP / REST"| API
    User <-->|"WebSockets"| WS
    API <-->|"Mongoose ODM"| DB
    WS <-->|"Persist Messages"| DB
    API -->|"HTTP Proxy (/api/roadmap, /api/topic)"| FastAPI
    FastAPI --> RAG --> LLM
```

---

## 🛠️ Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, React Router v7, Tailwind CSS, DaisyUI, React Flow, Dagre, Axios, Lucide & FontAwesome Icons, Swiper, Emoji Picker |
| **Backend** | Node.js, Express 5, Socket.IO, Mongoose, Multer, JWT (`jsonwebtoken`), `bcryptjs`, OpenAI/Groq SDK |
| **Database** | MongoDB |
| **AI & ML Service** | Python, FastAPI, Uvicorn, LangChain (`langchain_groq`), Groq API, SentenceTransformers, `faiss-cpu`, PyTorch, Pydantic |

---

## 📂 Project Structure

```text
StudX/
├── backend/                     # Express 5 + Socket.IO API server (port 8000)
│   ├── index.js                 # Main server, REST routes, Multer uploads, Socket.IO
│   ├── form.model.js            # Mongoose schemas (Note, Project, SellItem, SignupUser, Message)
│   └── package.json
│
├── frontend/                    # React 19 + Tailwind SPA (port 3000)
│   ├── public/
│   ├── src/
│   │   ├── data/                # Static & seed datasets (notes, pg_data, shop_data, skill)
│   │   ├── image/               # UI media assets
│   │   ├── notes/               # Sample academic resources
│   │   ├── AIChatOffcanvas.jsx  # AI study assistant drawer
│   │   ├── AuthContext.jsx      # Authentication context & token state
│   │   ├── ChatSystem.jsx       # Real-time Socket.IO chat interface
│   │   ├── RoadmapGraph.jsx     # Interactive React Flow + Dagre skill graph
│   │   ├── home.jsx             # Landing dashboard
│   │   ├── pg_card.jsx          # PG listings & detail views
│   │   ├── shops.jsx            # Nearby campus shops
│   │   ├── notex.jsx            # Notes repository
│   │   ├── skills.jsx           # Skills & roadmap explorer
│   │   ├── skills_details.jsx   # Topic-level AI roadmap breakdown
│   │   ├── accounts.jsx         # User dashboard, marketplace & projects
│   │   ├── login_signup.jsx     # Auth screens
│   │   └── index.js             # Router configuration
│   ├── tailwind.config.js
│   └── package.json
│
├── full_roadmap/                # FastAPI AI Roadmap & Topic Generator (port 8001)
│   ├── main.py                  # FastAPI endpoints (/generate_roadmap, /generate_topic)
│   ├── roadmap_generator.py     # End-to-end roadmap pipeline
│   ├── topic_generator.py       # Deep-dive topic detail generator
│   ├── llm_client.py            # LangChain + Groq structured JSON generation
│   ├── retriever.py             # Context retrieval logic
│   ├── vectordb.py              # FAISS index management
│   ├── embedding.py             # SentenceTransformers embeddings
│   ├── cache_manager.py         # Disk/memory response caching
│   ├── schema.py                # Pydantic schema for Roadmap nodes & edges
│   ├── topic_schema.py          # Pydantic schema for Topic details
│   └── requirements.txt
│
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **Node.js** (v18+ recommended) and **npm**
- **Python** (3.10+ recommended) and **pip**
- **MongoDB** connection string (local or MongoDB Atlas)
- **Groq API Key** (for the AI chatbot & roadmap microservice)

### 1. Clone the Repository

```bash
git clone https://github.com/Shukla2410/StudX.git
cd StudX
```

### 2. Start the AI Roadmap Microservice (`port 8001`)

```bash
cd full_roadmap
python -m venv venv

# Windows:
venv\Scripts\activate
# macOS / Linux:
# source venv/bin/activate

pip install -r requirements.txt
```

Create a `.env` file inside `full_roadmap/`:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Run the FastAPI server:

```bash
uvicorn main:app --reload --port 8001
```

### 3. Start the Backend Server (`port 8000`)

Open a new terminal from the project root:

```bash
cd backend
npm install
```

Create a `.env` file inside `backend/` (recommended):

```env
PORT=8000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_super_secret_jwt_key
```

Start the Express + Socket.IO server:

```bash
npm start
```

### 4. Start the Frontend App (`port 3000`)

Open a third terminal from the project root:

```bash
cd frontend
npm install
npm start
```

Visit **`http://localhost:3000`** in your browser.

---

## 🔌 API & Service Endpoints

### Backend (`http://localhost:8000`)

| Area | Endpoint / Event | Purpose |
| --- | --- | --- |
| **AI Chatbot** | `POST /chatbot` | Academic Q&A powered by Groq (`llama-3.1-8b-instant`) |
| **AI Roadmaps** | `GET /api/roadmap/:skill` | Proxies skill roadmap generation from FastAPI (`:8001`) |
| **AI Topics** | `GET /api/topic/:topic` | Proxies topic detail generation from FastAPI (`:8001`) |
| **Static Media** | `GET /uploads/*` | Serves uploaded notes, PDFs, and images |
| **Real-Time Chat** | `addUser`, `joinRoom`, `sendMessage`, `receiveMessage` | Socket.IO events for live room messaging |

### AI Roadmap Service (`http://localhost:8001`)

| Method | Endpoint | Query Param | Description |
| --- | --- | --- | --- |
| `GET` | `/` | — | Health check (`AI Roadmap Generator Running`) |
| `GET` | `/generate_roadmap` | `skill` | Returns JSON graph (`nodes` + `edges`) for a skill |
| `GET` | `/generate_topic` | `topic` | Returns structured explanation & resources for a topic |

---

## 🗺️ Future Enhancements

- [ ] Personalized AI study-material recommendations
- [ ] Campus ride-sharing & carpool module
- [ ] AI career guidance & interview prep assistant
- [ ] Dedicated mobile companion app
- [ ] Containerized cloud deployment (Docker + CI/CD)

---

## 🙌 Credits

- Originally inspired by / built upon [Aaryan-kumar-24/mitra](https://github.com/Aaryan-kumar-24/mitra) by **Aaryan Kumar**.
- Maintained in **StudX** by **Abhishek Shukla** ([Shukla2410](https://github.com/Shukla2410)).

<div align="center">

⭐ **If you find this project useful, consider giving it a star!** ⭐

</div>
