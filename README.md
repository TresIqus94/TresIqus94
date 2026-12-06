<div align="center">

# Hey, I'm TresIqus94 👋

**Game Server Infrastructure • Full-Stack Web Modernization • Retro FPS Preservation**

</div>

---

### 🚀 About Me

I focus on keeping classic multiplayer games alive by rebuilding legacy server backends and web frontends with modern, mobile-friendly stacks. Right now, my main focus is bringing **Battlefield 2** ranking and telemetry systems into the modern web era.

---

### 🎖️ Featured Battlefield 2 Projects

#### 📊 [bf2-leaderboard](https://github.com/TresIqus94/bf2-leaderboard)
> **Modernized BF2Sclone & Live Server Telemetry**

A ground-up Next.js and Tailwind CSS rewrite of the classic `bf2sclone` leaderboard from `bf2stats v2.9.4`.
- 📱 **Mobile-First Design:** Responsive soldier profiles, rank tracking, and award breakdowns that work cleanly on phones and desktops.
- 📡 **Live Server Queries:** Real-time player counts, map rotation, and server status powered by GameDig.
- 🔗 **ASP Sync:** Integrates directly with `bf2-asp-service` to reflect live weapon unlock modes.

#### ⚙️ [bf2-asp-service](https://github.com/TresIqus94/bf2-asp-service)
> **Next.js Battlefield 2 ASP Stats Backend**

A lightweight, modernized Next.js replacement for the legacy PHP BF2Statistics (`v2.9.4`) ASP backend.
- 🔒 **Streamlined & Secure:** Eliminates legacy PHP admin login surfaces in favor of clean `.env` configuration and IP-based server whitelisting (`config/whitelist.json`).
- ⚡ **Production Ready:** Built for Node.js and PM2 with seamless reverse-proxy support for Caddy, Nginx, and Apache.
- 🗄️ **Drop-In Compatibility:** Connects directly to existing `bf2stats 2.9.4` MySQL/MariaDB databases.

---

### 🏗️ How the BF2 Stack Connects

```text
┌──────────────────────┐       Stats Snapshots        ┌──────────────────────┐
│   BF2 Game Server    │ ───────────────────────────► │   bf2-asp-service    │
│  (Whitelisted IPs)   │                              │  (Next.js • :3001)   │
└──────────┬───────────┘                              └──────▲─────────┬─────┘
           │                                                 │         │
           │ Live Query                        Unlock Config │         │ Write Stats
           │ (GameDig)                                 (API) │         │
           ▼                                                 │         ▼
┌──────────────────────┐         Player Stats         ┌──────────────────────┐
│   bf2-leaderboard    │ ◄─────────────────────────── │   MySQL / MariaDB    │
│  (Next.js • :3000)   │                              │   (bf2stats 2.9.4)   │
└──────────────────────┘                              └──────────────────────┘
```

---

### 🛠️ Tech Stack & Tools

| Category | Technologies |
| :--- | :--- |
| **Frontend** | Next.js, React, Tailwind CSS, HTML5, CSS3 |
| **Backend & Data** | Node.js, MySQL / MariaDB (`mysql2`), GameDig |
| **Deployment & Ops** | Linux, PM2, Nginx, Caddy, Apache |
