<div align="center">

# Io — architecture & tech stack

**your tasks, in orbit.**

How the Io to-do and focus app is planned to be built.
Status: **planned**. The design exists; the code does not yet.

[![Flutter](https://img.shields.io/badge/Flutter-app-02569B?logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-language-0175C2?logo=dart&logoColor=white)](https://dart.dev/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Firebase](https://img.shields.io/badge/Firebase-push-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/docs/cloud-messaging)

</div>

---

## 🏗️ Architecture

Io has three layers: clients, one backend and a few external services.

```mermaid
flowchart TB
    subgraph Clients
        M[📱 Mobile app<br/>iOS & Android]
        W[🖥️ Web dashboard<br/>browser]
    end

    C[📅 Device calendar<br/>Apple / Google]
    C <-->|EventKit| M

    subgraph Backend["Backend · REST API (Spring Boot)"]
        T[Tasks<br/>projects, lists]
        F[Focus<br/>timer sessions]
        A[Assistant<br/>text → tasks]
        I[Insights<br/>stats, milestones]
    end

    DB[(PostgreSQL<br/>users, tasks, sessions)]
    LLM[Language model API]
    P[Firebase Cloud Messaging<br/>reminders, milestones]

    M --> Backend
    W --> Backend
    T --> DB
    F --> DB
    I --> DB
    A --> LLM
    I --> P
```

### Clients

- One **Flutter** codebase covers the mobile app (iOS and Android) and the web dashboard.
- Clients render the UI and send actions to the backend. All Glow effects live here: the particle ring, horizon, lens and iris.
- The **focus timer runs on the device**, so it keeps working offline. Only the finished session is sent to the backend.
- Tasks are stored locally first (offline-first) and synced when online.

### Calendar & reminders integration

Io connects to the calendars already on the device (Apple Calendar, Google Calendar via the system account) **on the client**, not through the backend. Apple offers no server API for a user's iCloud calendar; apps access it through Apple's EventKit framework on the device.

| Feature | How |
|---|---|
| Show today's events in **Today**, between tasks | Read events from the device calendar |
| **Time-block** a task: drag it into a free slot, and Io writes it to the calendar | Write an event to a chosen calendar |
| Free-time hints for the **Assistant** ("you have 2 h free at 14:00") | The app sends only free/busy slots to the backend, never event details |
| Import **Apple Reminders** as Io tasks (optional) | EventKit reminders via a small Swift platform channel |
| Write a task in natural language ("Call Lea Friday 10:00"); the Assistant creates the task and the calendar event | Assistant → task + event |

- Flutter package: **`device_calendar`** (EventKit on iOS, CalendarContract on Android).
- iOS permission texts in `Info.plist`: `NSCalendarsFullAccessUsageDescription` (and `NSRemindersFullAccessUsageDescription` for reminders).
- Privacy: calendar data stays on the device by default. Sync to the backend only with the user's opt-in.

### Backend

The backend is a **modular monolith**: one Spring Boot application, split into four modules. Microservices would be overkill for now. Because the modules are separate, they can be split out later if needed.

| Module | Responsibility | Screens |
|---|---|---|
| **Tasks** | Create, edit and complete tasks and projects | Today, Projects, Stack |
| **Focus** | Store focus sessions and focus hours per project | Focus, Projects |
| **Assistant** | Turn free text into structured tasks (JSON) via an LLM | Assistant |
| **Insights** | Weekly stats, streaks and milestones (e.g. 100 tasks done) | Review, Milestone, Web dashboard |

### External services

- **PostgreSQL** stores users, tasks, projects and sessions. The data is relational, so a relational database fits.
- **Language model API** is used only by the Assistant module. The API key stays on the backend and never ships in the app.
- **Firebase Cloud Messaging** sends reminders and milestone notifications to iOS and Android.

---

## 🧰 Tech stack

| Area | Choice | Why |
|---|---|---|
| App (iOS, Android, web) | **Flutter** (Dart) | One codebase. Strong custom animation (`CustomPainter`, fragment shaders) for the Glow effects. |
| State management | **Riverpod** | Clean, testable, current standard. |
| Local storage | **Drift** (SQLite) | Offline-first tasks and focus sessions. |
| Calendar | **device_calendar** (+ Swift platform channel for Apple Reminders) | Read and write Apple and Google calendars on the device. |
| Navigation | **go_router** | Declarative routes for Today, Projects, Focus and Review. |
| Backend | **Spring Boot 3**, Java 21 | Familiar stack, fast to build in. |
| Persistence | Spring Data JPA, **Flyway** | Entities plus versioned database migrations. |
| Auth | Spring Security with JWT, or Firebase Auth | Firebase Auth adds Google and Apple sign-in for free. |
| Database | **PostgreSQL** | Relational data: tasks ↔ projects ↔ sessions. |
| AI | Spring AI or an official LLM SDK | Structured output (JSON) for the Assistant. |
| Push | **Firebase Cloud Messaging** | Reminders and milestones on both platforms. |
| CI/CD | **Docker**, **GitHub Actions** | Build, test and deploy on every push. |
| Hosting | Render, Railway or Fly.io; Neon or Supabase for the database | Free or cheap to start. |
| Design | **Figma** | The Glow screens are the source for the Flutter UI. |

---

## 🗺️ Roadmap

- [x] Glow design (screens, icons, particle effects, logo)
- [x] Architecture & tech stack
- [ ] Flutter app skeleton (folder structure, theme, navigation)
- [ ] Tasks and Focus, offline with Drift
- [ ] Calendar integration (show events, time-block tasks)
- [ ] Spring Boot backend with PostgreSQL, login and sync
- [ ] Glow effects in Flutter (`CustomPainter`, then shaders)
- [ ] Assistant (LLM) and Insights
- [ ] Push notifications
- [ ] Release on TestFlight and Google Play (internal testing)

The MVP is **Tasks and Focus**. The Assistant and Insights come later.
