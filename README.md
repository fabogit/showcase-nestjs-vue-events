# showcase-nestjs-vue-events

> A full-stack event management and attendee registration platform featuring NestJS 10, TypeORM with PostgreSQL, and a reactive Vue 3 SPA styled with Tailwind CSS.

**Inception (First Commit):** `2023-06-16` • **Batch / Horizon:** `batch-2023` • **Architecture Domain:** `Event-Driven Full-Stack / NestJS & Vue`

---

## 📌 Architecture & Overview

`nestjs-events` is a decoupled full-stack platform designed to manage community events, schedules, venue details, and attendee registrations. It couples a robust NestJS 10 backend API with a Vue 3 single-page application.

The backend leverages TypeORM to model complex relational interactions between events, organizers, attendees, and user credentials on PostgreSQL. The Vue 3 frontend coordinates view rendering via Vue Router 4, Axios HTTP abstraction, and Tailwind CSS component styling.

```
+-------------------------------------------------------------------------+
|                              nestjs-events                              |
|                                                                         |
|  [ User Browser ]                                                       |
|         |                                                               |
|         | HTTP (Vue 3 Single Page Application)                          |
|         v                                                               |
|  +--------------------+                                                 |
|  | Vue Router 4 (SPA) |                                                 |
|  | (/events, /login)  |                                                 |
|  +---------+----------+                                                 |
|            |                                                            |
|            | HTTP REST (Axios api.js)                                   |
|            v                                                            |
|  +-------------------------------------------------------------------+  |
|  |                   NestJS 10 Backend API (Server)                  |  |
|  |                                                                   |  |
|  |  +--------------------+  +--------------------+                   |  |
|  |  | ValidationPipe     |  | EventController    |                   |  |
|  |  | (class-validator)  |  | (CRUD & Attendees) |                   |  |
|  |  +---------+----------+  +---------+----------+                   |  |
|  |            |                       |                              |  |
|  |            +-----------------------+                              |  |
|  |                                    |                              |  |
|  |                                    v                              |  |
|  |                          +--------------------+                   |  |
|  |                          | EventService       |                   |  |
|  |                          +---------+----------+                   |  |
|  |                                    |                              |  |
|  |                                    v                              |  |
|  |                          +--------------------+                   |  |
|  |                          | TypeORM Repository |                   |  |
|  |                          +---------+----------+                   |  |
|  +------------------------------------|------------------------------+  |
|                                       v                                 |
|                             +--------------------+                      |
|                             | PostgreSQL DB (pg) |                      |
|                             +--------------------+                      |
+-------------------------------------------------------------------------+
```

* **Context:** Full-stack architectural prototype evaluating multi-tier application design, NestJS TypeORM repository abstractions, and Vue 3 frontend integration.
* **Key Patterns:**
  * **Decoupled Client-Server Topology:** Separate deployment artifacts for backend API (`server/`) and client application (`client/`).
  * **Active Record / Data Mapper with TypeORM:** Granular relational queries modeling one-to-many associations between users, events, and attendee RSVPs.
  * **Reactive Client-Side Architecture:** Vue 3 component state orchestration managing event lists, dynamic filters, and registration forms.

---

## 🛠 Tech Stack

* **Backend Framework:** NestJS 10.0 (`@nestjs/core`, `@nestjs/common`, `@nestjs/platform-express`)
* **Database & ORM:** PostgreSQL 15, TypeORM 0.3.16, `@nestjs/typeorm` 10.0.0, `pg` 8.11.0
* **Frontend Framework:** Vue 3.0, Vue Router 4.0.1, Axios 0.21.0
* **Styling & Design:** Tailwind CSS 2.2 (`@tailwindcss/postcss7-compat`), `@tailwindcss/forms`
* **Validation & Tooling:** `class-validator` 0.14.0, `class-transformer` 0.5.1, Docker, Jest 29.5

---

## ✨ Features & Endpoints

* **Event Catalog & Filtering:** Chronological event discovery with category and date filtering.
* **Attendee Registration:** RSVP tracking and attendance tallying per event.
* **Event Creation & Moderation:** Form interface for scheduling new events and editing venue logistics.
* **User Authentication:** Registration and login interfaces in Vue coordinating with backend user endpoints.

### Key API Routes / Interfaces

| Method | Route | Description |
|---|---|---|
| `GET` | `/events` | Retrieve paginated list of scheduled community events. |
| `GET` | `/events/:id` | Fetch specific event details including attendees. |
| `POST` | `/events` | Create a new community event record. |
| `PATCH` | `/events/:id` | Update existing event details and schedule. |
| `DELETE` | `/events/:id` | Cancel and delete an event listing. |
| `POST` | `/events/:id/attendees` | Register user attendance for a specified event. |

---

## 🚀 Getting Started

### Prerequisites

* Node.js `>= 18.0.0`
* PostgreSQL running locally or via Docker (`localhost:5432`)
* npm or yarn

### Installation

```bash
# Clone the repository
git clone https://github.com/fabogit/showcase-nestjs-vue-events.git
cd showcase-nestjs-vue-events

# Install backend dependencies
cd server
npm install

# Install frontend dependencies
cd ../client
npm install
cd ..
```

### Environment Configuration

Configure `server/.env` for database connectivity:

```env
DB_HOST=localhost
DB_PORT=5432
DB_USER=postgres
DB_PASSWORD=postgres
DB_NAME=nest_events
PORT=3000
```

### Running the Application

```bash
# Terminal 1: Launch NestJS Backend API (Port 3000)
cd server
npm run start:dev

# Terminal 2: Launch Vue 3 Frontend Client (Port 8080)
cd client
npm run serve
```

Visit [http://localhost:8080](http://localhost:8080) to interact with the Event platform.

---

## 📄 License & Author

Developed by [@fabogit](https://github.com/fabogit).
