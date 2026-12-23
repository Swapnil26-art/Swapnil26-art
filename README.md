# Hi, I'm Swapnil Panda 👋

**Software Engineer | Java & Backend Development | Applied AI**

MCA graduate specializing in Generative AI from SRM Institute of Science & Technology (CGPA: 9.20/10). I enjoy building backend systems, REST APIs, full-stack applications, and AI-powered products.

I have five months of professional software development internship experience, with hands-on work in Java, Spring Boot, Python, React, database integration, and LLM-powered workflow automation.

- 🔭 Interested in Software Engineering, Backend Development, and Applied AI.
- 💻 Building scalable APIs, intelligent applications, and data-driven systems.
- 🧠 Exploring RAG, AI agents, backend architecture, and distributed workflows.
- 📍 Based in India | Open to relocation and software engineering opportunities.

---

## 🚀 Featured Projects

### 1. 🧠 MedBot – AI Medical Chatbot & Doctor Recommendation System
**Applied AI | Retrieval-Augmented Generation | NLP**

An AI-powered medical assistant that answers questions using a curated medical reference book and helps users discover nearby doctors and hospitals.

- Implemented a RAG pipeline using Pinecone integrated text search and Gemini.
- Processed medical PDF content into searchable chunks with page-level citations.
- Added relevance filtering to avoid generating answers when retrieved evidence is insufficient.
- Integrated Google Places API to find nearby clinics and hospitals using geolocation.
- Implemented symptom-to-specialty routing for doctor recommendations.
- Added application tests, Docker support, and CI configuration.

**Tech Stack:** Python, Flask, Google Gemini, LangChain concepts, Pinecone, Google Places API, geopy, RAG, Docker

**Testing:** 115 tests documented in the repository.

[GitHub Repository](https://github.com/Swapnil26-art/Doctor-Recommendation-System-RAG-chat-bot)

### 2. 🏢 Synq – Procurement Intelligence Platform
**Backend Engineering | Event Processing | Multi-Tenant Systems**

A procurement document ingestion and question-answering service that maintains a consistent document state across companies and provides evidence-backed answers about supplier payment terms.

- Built REST APIs using FastAPI and PostgreSQL.
- Implemented idempotent event ingestion and duplicate detection.
- Handled out-of-order document revisions, conflicts, and withdrawals.
- Designed tenant isolation and role-based document visibility.
- Implemented transaction-based concurrency handling using PostgreSQL locks.
- Built cited answers with source document revisions and exact supporting excerpts.
- Added safe abstention when evidence is missing, ambiguous, or conflicting.

**Tech Stack:** Python, FastAPI, PostgreSQL, psycopg 3, SQL, Docker, Neon

**Testing:** 33 tests documented, alongside concurrency, migration, and API verification scripts.

[GitHub Repository](https://github.com/Swapnil26-art/synq-procurement-intelligence)

### 3. 🤖 Cadence – AI Social Content & Publishing Automation
**Full Stack | AI Orchestration | Workflow Automation**

A social media operations platform that generates marketing content, validates it against business rules, manages human approvals, and coordinates publishing workflows.

- Built an AI content-generation pipeline with validation and a bounded repair step.
- Implemented deterministic compliance checks for unsupported claims, prohibited phrases, and platform limits.
- Developed human approval, rejection, editing, and audit workflows.
- Designed scheduled publishing with background jobs, retries, and idempotency.
- Added selectable queue drivers using inline processing, QStash, and BullMQ.
- Integrated a mock publishing provider by default, with an optional Meta Graph API adapter.

**Tech Stack:** Next.js, React, TypeScript, PostgreSQL, Prisma, AI APIs, Redis, BullMQ, QStash, Docker

**Note:** Social publishing uses a clearly labelled simulation by default. Real Meta publishing requires credentials and permissions.

[GitHub Repository](https://github.com/Swapnil26-art/ai-powered-social-media-content-publishing-automation-platform)

### 4. 🔎 Autonomous AI Research Agent
**Agentic AI | Async Python | Information Retrieval**

An autonomous research tool that gathers information from multiple search engines, extracts relevant content, removes duplicates, and produces structured research summaries.

- Integrated DuckDuckGo, Google, Bing, and Serper search providers.
- Implemented automatic source selection based on query type.
- Used asynchronous parallel search and content extraction.
- Built exact and near-duplicate detection with relevance filtering.
- Generated structured summaries with findings, insights, and references.
- Added persistent research history using SQLite.
- Supported Markdown, PDF, JSON, and HTML exports.
- Included CLI and Python API interfaces.

**Tech Stack:** Python, asyncio, LLM APIs, BeautifulSoup, Trafilatura, SQLite, Pydantic, pytest, Docker

**Testing:** 20 passing tests documented in the repository.

[GitHub Repository](https://github.com/Swapnil26-art/autonomous-research-agent)

### 5. 📍 MapUp – Geofence & Real-Time Alert System
**Backend Engineering | Real-Time Systems | Full Stack**

A vehicle tracking platform that allows users to define geofenced areas, register vehicles, track their locations, and receive real-time alerts when vehicles enter or leave a zone.

- Implemented geospatial boundary detection using PostgreSQL and PostGIS.
- Used indexed spatial queries for point-in-polygon detection.
- Built real-time alert delivery using WebSockets.
- Implemented vehicle tracking, geofence management, and event history.
- Added reconnection handling and non-blocking alert delivery.
- Containerized the application using Docker and Docker Compose.

**Tech Stack:** Go, React, PostgreSQL, PostGIS, WebSockets, Docker, Leaflet

[GitHub Repository](https://github.com/Swapnil26-art/MapUp-Full-Stack-Assessment) | [Live Dashboard](https://map-up-full-stack-assessment.vercel.app) | [Backend API](https://mapup-full-stack-assessment.onrender.com)

### 6. ⚡ Teamflow – Team & Task Management Platform
**Full Stack Development | AI Integration**

A team collaboration and task management application with workflow organization, AI-assisted task generation, and subscription-based features.

- Built a modern application using Next.js and React.
- Implemented Kanban-style task workflows, labels, and scheduling.
- Integrated AI-assisted task generation and voice-driven task input.
- Used Prisma and PostgreSQL for data management.
- Integrated authentication and Stripe subscription functionality.

**Tech Stack:** Next.js, React, JavaScript, Prisma, PostgreSQL, NextAuth, Stripe, Tailwind CSS

[GitHub Repository](https://github.com/Swapnil26-art/Teamflow) | [Live Demo](https://teamflow-mocha.vercel.app/)

### 7. 💰 PayGenius – Expense Tracker REST API
**Java Backend Development | Spring Boot | MySQL**

A backend application for managing personal expenses through structured REST APIs.

- Developed REST endpoints using Java 17 and Spring Boot.
- Implemented controller-service-repository architecture.
- Integrated MySQL using Spring Data JPA and Hibernate.
- Added server-side request validation and expense CRUD operations.
- Designed expense analytics functionality.
- Explored API security configuration using Spring Security.

**Tech Stack:** Java 17, Spring Boot, Spring Security, Spring Data JPA, Hibernate, MySQL, Maven, Postman

[GitHub Repository](https://github.com/Swapnil26-art/paygenius-expense-tracker-api)

### 8. 🗂️ JSON Dataset API – Dynamic Grouping & Sorting
**Java Backend | PostgreSQL JSONB | REST API**

A flexible REST API that stores JSON records in named datasets and allows dynamic grouping and sorting without requiring a fixed schema for every dataset.

- Built APIs to insert arbitrary JSON records.
- Used PostgreSQL JSONB for flexible data storage.
- Implemented dynamic group-by and sort-by operations.
- Added validation and consistent error responses.
- Organized the backend using controller, service, repository, and entity layers.
- Deployed the API using Docker and Render.

**Tech Stack:** Java 21, Spring Boot 3.3, PostgreSQL, JSONB, Spring Data JPA, JUnit 5, Mockito, Docker

[GitHub Repository](https://github.com/Swapnil26-art/Backend-Assignment---JSON-group-by-and-Sort-By-Operators) | [Live API](https://json-dataset-api.onrender.com)

---

## 🌐 More Projects & Live Applications

| Project | Description | Links |
|---|---|---|
| SWE Challenge | Electricity generation forecast vs actual analysis using Python and React | [GitHub](https://github.com/Swapnil26-art/SWE-challenge) · [Live Demo](https://swe-challenge-dexp-git-main-swapnil26-arts-projects.vercel.app/) · [Walkthrough](https://www.loom.com/share/bd00802e643b46edb809b85be80722d3) |
| Attendance Management System | Employee management, attendance tracking, dashboards, and CSV export | [GitHub](https://github.com/Swapnil26-art/Attendance-Management-System) · [Live Demo](https://attendance-management-system-xi-ten.vercel.app/login) |
| Flight Seat Selection | Interactive seat selection, passenger management, and pricing | [GitHub](https://github.com/Swapnil26-art/flight-seat-selection-passenger-management) · [Live Demo](https://flight-seat-selection-passenger-man.vercel.app/) |
| Weather Info API | Spring Boot API for pincode-based weather lookup with caching | [GitHub](https://github.com/Swapnil26-art/Backend-Assignment---Weather-Info-for-Pincode) · [Live API](https://weather-info-api-bt78.onrender.com) |
| MNIST Digit Recognizer | Handwritten digit classification using a CNN | [GitHub](https://github.com/Swapnil26-art/MNIST_Digit_Recognizer) |

---

## 💼 Professional Experience

**Software Development Intern | Plant Green Inertia Pvt. Ltd.**  
*December 2025 – April 2026 | Chennai, India*

- Developed internal reporting endpoints using Spring Boot and React.
- Built a Python Flask service integrated with an external LLM API to automate report preparation across five categories.
- Reduced weekly report preparation time from approximately 25 minutes to under 5 minutes.
- Reduced individual report preparation time from approximately 20 minutes to under 3 minutes.
- Collaborated in a four-member Agile team using Git feature branches, pull requests, and code reviews.
- Worked with Hibernate, query optimization, Postman, and Docker-based deployments.

---

## 🛠️ Technical Skills

**Programming Languages**
- Java, Python, JavaScript, SQL

**Backend Development**
- Spring Boot, Spring Security, Hibernate, Spring Data JPA, REST APIs, Flask, FastAPI

**Frontend Development**
- React.js, Next.js, HTML5, CSS3

**Databases**
- MySQL, PostgreSQL, SQLite, Pinecone

**AI & Generative AI**
- Retrieval-Augmented Generation (RAG), LangChain, Google Gemini, Azure OpenAI, Groq API, Prompt Engineering, NLP, AI Agents

**Tools & Technologies**
- Git, GitHub, Docker, Maven, Postman, Linux, GitHub Actions

**Additional Project Technologies**
- Go, PostGIS, WebSockets, Redis, BullMQ, QStash, Prisma

**Core Concepts**
- Data Structures and Algorithms, Object-Oriented Programming, DBMS, API Design, Event Processing, Concurrency

---

## 🎓 Education

**Master of Computer Applications – Generative AI**  
SRM Institute of Science & Technology | 2024 – 2026  
CGPA: 9.20/10

**Bachelor of Science (Honours) – Computer Science**  
Kalahandi University | 2021 – 2024  
CGPA: 7.04/10

---

## 📜 Certifications

- Oracle Cloud Infrastructure 2025 Certified Data Science Professional
- Microsoft & LinkedIn – Generative AI Essentials
- AICTE Machine Learning & Artificial Intelligence Internship
- SRM Cybersecurity Level 1 / Capture The Flag
- BCG X – Generative AI Virtual Experience

---

## 🤝 Connect With Me

- **LinkedIn:** [Swapnil Panda](https://www.linkedin.com/in/swapnil-panda-1207992ba/)
- **Portfolio:** [Visit My Portfolio](https://portfolio-sde-five.vercel.app/)
- **GitHub:** [Swapnil26-art](https://github.com/Swapnil26-art)
- **Email:** [swapnilpanda26@gmail.com](mailto:swapnilpanda26@gmail.com)

---

⭐ Thanks for visiting my profile! Feel free to explore my repositories and connect with me.
