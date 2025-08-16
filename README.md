# 🗂️ Task Management Application

A full-stack task management system built with Spring Boot (backend) and React + TypeScript + Tailwind + Vite (frontend).
The app lets you create and manage task lists, add tasks with priorities & statuses, and update or delete them — all with a clean, responsive UI.

# 🚀 Features

📋 Task Lists – Create, view, edit, and delete task lists.

✅ Tasks Management – Add tasks with descriptions, due dates, priorities, and statuses.

🔄 Real-time Updates – Instant changes in the frontend without page reloads.

🎨 Responsive Design – Tailwind CSS for a modern, mobile-friendly UI.

🛠 Clean Architecture – DTOs, services, repositories, and mappers for maintainable code.

🐳 Docker Support – Easily run both frontend & backend in containers.

# 🏗 Tech Stack

Backend

Java 17

Spring Boot

Spring Data JPA

MySQL (or other JDBC-compatible DB)

Maven

Frontend

React (TypeScript)

Vite

Tailwind CSS

Axios (for API calls)

DevOps

Docker & Docker Compose

# 📂 Project Structure
- **demo/** – Spring Boot backend  
  - `controller/` (REST endpoints) · `services/` (business) · `repositories/` (JPA)  
  - `domain/` (entities, DTOs, enums) · `mappers/` (entity ↔ DTO)  
  - `resources/application.properties` (config)

- **task-fe/** – React + TS frontend  
  - `components/` (screens) · `domain/` (TS models)  
  - `src/App.tsx`, `src/main.tsx` · `public/` (static)


  

