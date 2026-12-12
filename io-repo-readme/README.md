<p align="center">
  <img src="assets/io/banner.svg" alt="Io — your tasks, in orbit" width="100%">
</p>

<p align="center">
  <a href="#-features">
    <img src="https://readme-typing-svg.demolab.com?font=Space+Grotesk&weight=500&size=22&duration=2800&pause=900&color=D59BFF&center=true&vCenter=true&width=640&lines=Plan+your+day+in+one+sentence.;Focus+that+glows.;Your+calendar+and+tasks%2C+in+one+orbit.;Watch+your+tasks+orbit+their+way+to+done." alt="Plan your day in one sentence. Focus that glows. Your calendar and tasks, in one orbit.">
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-design%20%26%20planning-B9A8FF?style=for-the-badge&labelColor=0B0C10" alt="Status: design & planning">
  <img src="https://img.shields.io/badge/Flutter-iOS%20·%20Android%20·%20Web-7FA7FF?style=for-the-badge&logo=flutter&logoColor=white&labelColor=0B0C10" alt="Flutter: iOS, Android, Web">
  <img src="https://img.shields.io/badge/style-Glow-FF7A9A?style=for-the-badge&labelColor=0B0C10" alt="Style: Glow">
</p>

<p align="center">
  <b>Io</b> is a to-do and focus app that feels less like a list and more like a night sky.<br>
  Tell it what's on your plate in <i>one sentence</i>, and it plans your tasks around your calendar.
</p>

<p align="center">
  <a href="#-features">Features</a> ·
  <a href="#-screens">Screens</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-tech-stack">Tech stack</a> ·
  <a href="#-roadmap">Roadmap</a>
</p>

<img src="assets/io/divider.svg" width="100%" alt="">

## ✨ Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🔮 Plan in one sentence</h3>
      <p>The AI assistant turns plain text like <i>"exam on the 12th, run twice, call Lea Friday 10:00"</i> into tasks with dates, projects and focus time.</p>
    </td>
    <td width="50%" valign="top">
      <h3>📅 Calendar in sync</h3>
      <p>See your Apple or Google calendar events next to your tasks. Drag a task into a free slot to time-block it.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>⏳ Focus that glows</h3>
      <p>A dot-ring timer counts down while a particle horizon slowly rises with your session. Works offline.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🪐 Projects in orbit</h3>
      <p>Stacked, glowing project cards with focus hours per project and what's next.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📊 Weekly review</h3>
      <p>A heatmap of your productive days, plus when you focus best.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🏆 Milestones</h3>
      <p>Streaks and collectible lens cards for every 100 tasks done.</p>
    </td>
  </tr>
</table>

## 📱 Screens

<p align="center">
  <img src="assets/io/screens.gif" alt="Io screens: Today, Assistant, Focus, Projects, Stack, Review, Milestone" width="100%">
</p>

<details>
<summary><b>🖼️ All screens</b> (click to expand)</summary>
<br>

| Today | Assistant | Focus | Projects |
|:---:|:---:|:---:|:---:|
| <img src="assets/io/screens/today.jpg" width="180" alt="Today"> | <img src="assets/io/screens/assistant.jpg" width="180" alt="Assistant"> | <img src="assets/io/screens/focus.jpg" width="180" alt="Focus"> | <img src="assets/io/screens/projects.jpg" width="180" alt="Projects"> |
| **Stack** | **Review** | **Milestone** | |
| <img src="assets/io/screens/stack.jpg" width="180" alt="Project stack"> | <img src="assets/io/screens/review.jpg" width="180" alt="Review"> | <img src="assets/io/screens/milestone.jpg" width="180" alt="Milestone"> | |

**Web dashboard**

<img src="assets/io/screens/dashboard.jpg" width="100%" alt="Web dashboard">

</details>

<img src="assets/io/divider.svg" width="100%" alt="">

## 🏗️ Architecture

```mermaid
flowchart TB
    C[📅 Device calendar<br/>Apple / Google]

    subgraph Clients["Flutter clients"]
        M[📱 Mobile app<br/>iOS & Android]
        W[🖥️ Web dashboard]
    end

    subgraph Backend["Backend · Spring Boot REST API"]
        T[Tasks]
        F[Focus]
        A[Assistant]
        I[Insights]
    end

    DB[(PostgreSQL)]
    LLM[Language model API]
    P[Firebase Cloud Messaging]

    C <-->|EventKit| M
    M --> Backend
    W --> Backend
    T --> DB
    F --> DB
    I --> DB
    A --> LLM
    I --> P
```

The full write-up is in **[docs/io/ARCHITECTURE.md](docs/io/ARCHITECTURE.md)**.

## 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=flutter,dart,java,spring,postgres,firebase,docker,githubactions,figma&theme=dark" alt="Flutter, Dart, Java, Spring, PostgreSQL, Firebase, Docker, GitHub Actions, Figma">
</p>

| Layer | Choice |
|---|---|
| App (iOS, Android, web) | Flutter · Riverpod · Drift · go_router · device_calendar |
| Backend | Spring Boot 3 · Java 21 · Spring Data JPA · Flyway |
| Data & services | PostgreSQL · Firebase Cloud Messaging · LLM API |
| DevOps | Docker · GitHub Actions |
| Design | Figma |

## 🗺️ Roadmap

- [x] Concept & Glow design (iPhone, iPad, web)
- [x] Brand: name, logo, motion
- [x] Architecture & tech stack
- [ ] Flutter app skeleton
- [ ] Tasks and Focus, offline-first
- [ ] Calendar integration
- [ ] Spring Boot backend, login and sync
- [ ] Glow effects in Flutter
- [ ] AI assistant and insights
- [ ] Push notifications

<img src="assets/io/divider.svg" width="100%" alt="">

> **Also in this repo:** my CDS212 DevOps project (expense-tracker API, CI, Docker, Kubernetes, Terraform). See **[DEVOPS.md](DEVOPS.md)**.

<p align="center">
  <sub>Made with ✦ by <a href="https://github.com/thuvarakayogarajah">Thuki</a> · your tasks, in orbit.</sub>
</p>
