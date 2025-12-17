# English Games Platform

Team Project | Experis Academy, 2025  
A full-stack platform for English learning games. Built with **C#/.NET 8** for the backend and **React/Next.js 18** for the frontend.

---

## Project Overview

English Games Platform provides a **modular and extensible system** to host multiple English learning games with:

- A **unified API** serving multiple games through a single backend endpoint  
- A **generic frontend framework** for rendering different games dynamically  
- **Flexible data models** combining shared and game-specific data  
- Layered architecture and clean separation of concerns  

The platform supports adding new games without rewriting existing code.

---

## Backend (C#/.NET)

**Responsibilities:**

- Designed and implemented **generic backend infrastructure**  
- Layered architecture: **Controller → Service → Repository**  
- **Dynamic repository routing** using `Dictionary` + **Dependency Injection**  
- Created **flexible game data models** (`InitialData` + game-specific data)  
- Implemented **Letter Chaos** end-to-end with database integration (EF + MySQL)  
- Ensured clean, extensible, and testable architecture  
- Added **accessibility features** for users  

**Key Components:**

- **Controller** – Single endpoint to fetch game data by name  
- **Service** – Generic router selecting the correct repository for each game  
- **Repository Pattern** – Each game has its own repository providing unique game data  
- **Database** – MySQL with EF Core, migrations, and extensible entities  

---

## Frontend (React / Next.js)

**Responsibilities:**

- Built a **reusable framework** for all games using **React 18 + Next.js App Router**  
- Implemented **GameLayout** to manage flows: Welcome → Help → Game → Results  
- Created a **contract for game components** (`GameComponentProps`) ensuring uniform behavior  
- Integrated **API calls** for fetching game data, saving progress, and leaderboard  
- Implemented **Letter Chaos frontend** with full interaction logic, HUD, timer, and scoring  
- Ensured **UI consistency** using Tailwind v4 + CSS tokens  
- Improved **user experience and accessibility**, including keyboard navigation  

---

## Key Features

- Unified API for all games  
- Flexible data models per game  
- Dynamic repository routing (backend)  
- Reusable frontend components for HUD, Timer, Score, and Dialogs  
- Leaderboard integration  
- Easy addition of new games without rewriting infrastructure  
- Accessibility support  

---

## My Contribution

- **Backend:** Generic infrastructure, dynamic routing, EF models, Letter Chaos game  
- **Frontend:** Game framework, Letter Chaos UI, API integration  
- **Full-stack integration:** End-to-end connection between backend and frontend  
- **UX & Accessibility:** Improved usability and ensured keyboard & screen reader support  
