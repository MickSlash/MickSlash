# MickSlash

Junior full stack developer from Italy, with a diploma in computer science. I have been building software on my own
since 2020: web back ends and front ends, a mobile app, real-time multiplayer systems, and the tests, CI and servers
around them.

**Open to remote work**, full-time or part-time.

## Featured projects

### [Filasette](https://github.com/MickSlash/filasette)

A film, TV and anime catalogue. One **Rust** API (axum, sqlx, PostgreSQL, Redis) serves a server-rendered **Remix**
web app and an **Expo** mobile app. Premium subscriptions use PayPal in sandbox mode, with verified, idempotent
webhooks. It starts locally with Docker Compose, and CI runs the API tests, clippy, a web typecheck and build, and a
secret scan of the whole history.

<a href="https://github.com/MickSlash/filasette"><img src="https://raw.githubusercontent.com/MickSlash/filasette/main/docs/media/home.jpg" alt="Filasette home page" width="560"></a>

### [Laser Rush](https://github.com/MickSlash/laser-rush) · [play it in the browser](https://laser-rush.onrender.com)

A platform racer for up to eight players and bots. An authoritative **Node.js** server simulates the game at 60 Hz
and streams its state over WebSocket at 20 Hz; the browser predicts the local runner and interpolates the others.
38 tests, including 1,500 simulated bot races and real WebSocket clients.

<a href="https://github.com/MickSlash/laser-rush"><img src="https://raw.githubusercontent.com/MickSlash/laser-rush/main/docs/media/gameplay.gif" alt="A Laser Rush round with bots" width="560"></a>

### [Amnesia & Penumbra Online Co-op](https://github.com/MickSlash/amnesia-penumbra-online-coop)

Two-player online co-op for *Amnesia: The Dark Descent* and *Penumbra: Overture*, built on the open-source HPL
engines. A **C++** network layer over ENet handles host-authoritative replication, client prediction, reconnection
and host migration. CI builds the Windows and Linux targets, runs 797 protocol checks and publishes the
[releases](https://github.com/MickSlash/amnesia-penumbra-online-coop/releases), ten so far.

### [Supreme Commander map generator](https://github.com/MickSlash/SupremeCommanderMapsGenerator)

Generates random maps for *Supreme Commander: Forged Alliance* and shares them in a live gallery. A **Flask** service
runs the open-source Neroxis generator, packages each map for the game and stores it in PocketBase; the **Next.js**
page shows new maps as soon as they are created. The 2026 version is hand-written; CI runs its tests and the
front-end build.

<a href="https://github.com/MickSlash/SupremeCommanderMapsGenerator"><img src="https://raw.githubusercontent.com/MickSlash/SupremeCommanderMapsGenerator/main/docs/media/gallery.jpg" alt="Gallery of generated maps" width="560"></a>

## What I do

- Design and build REST APIs: authentication, rate limits, caching, versioned database migrations.
- Integrate payments: PayPal subscriptions with verified, idempotent webhooks.
- Build a server-rendered React web app and a React Native app on top of the same API.
- Write real-time multiplayer code: authoritative servers, client prediction, interpolation, reconnection.
- Test and ship: unit and integration tests, CI pipelines, Docker Compose setups, Linux deployment.

## Technologies

| Area | Tools |
|---|---|
| Back end | Python, Django, Django REST Framework, Flask, Celery, Rust (axum, sqlx), Node.js |
| Front end | TypeScript, React, Remix, Tailwind CSS |
| Mobile | Expo, React Native |
| Data | PostgreSQL, Redis |
| Infrastructure | Linux (Debian), nginx, systemd, Docker Compose, GitHub Actions |
| Also | WebSocket and UDP netcode (ENet), C++, C#, FFmpeg and HLS |

## Practical experience

- **2021–2024 · Personal web platform in Django.** I built and ran it on my own: a Django REST Framework API on
  PostgreSQL, Celery jobs, PayPal subscriptions with webhook signature verification and an Expo mobile app, deployed
  on a Linux server with nginx, gunicorn and systemd behind Cloudflare. I wrote this code by hand; it is private, and
  Filasette is its public edition.
- **2026 · Rewrite and multiplayer projects.** I rewrote the platform as a Rust API and a Remix app, and built the
  real-time projects above.
- **Ongoing · Self-hosting.** I run my own Gitea server on Debian for code hosting and backups.

All of this is independent, personal work.

## How I use AI

Since 2026 most of my new code has been written with AI coding agents (Claude, Codex). I set the requirements and
the architecture, review the changes, and check the results with tests and on real hardware.

## Availability

Looking for a **remote** role as a junior full stack, back-end or front-end developer, full-time or part-time.

Languages: Italian (native), English (B2).

<details>
<summary>In italiano</summary>

Sviluppatore full stack junior, diplomato in informatica. Dal 2020 sviluppo software in autonomia: back end e front
end web, un'app mobile, sistemi multiplayer in tempo reale, con i test, la CI e i server che li fanno funzionare.
Dal 2021 al 2024 ho costruito e gestito da solo una piattaforma web in Django; nel 2026 l'ho riscritta in Rust e
Remix lavorando con agenti di programmazione IA. Cerco un ruolo da remoto, full-time o part-time.

</details>
