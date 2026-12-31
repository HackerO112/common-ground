<img src=".github/readme-cover.svg" width="100%" alt="Common Ground — Help starts next door." />

[Visual tour](#tour)　·　[**Visit the demo ↗**](https://visionary-fresh-plate-link.base44.app/)　·　[Six Modules](#guide-1)　·　[Getting Started](#guide-2)　·　[Contributing](#guide-3)

# Common Ground

A shop has food left at closing time. Someone nearby can reserve it and collect it. Common Ground applies that same local coordination to tuition, care, street repairs, blood requests and water supply.

> **Try a handoff**  
> Start with a surplus food listing. Follow its status from availability to reservation and collection.

<sub>I built this project with substantial help from AI tools, from early design through code and revisions.</sub>

---

<a name="tour"></a>

## From a neighbourhood to a board

<a href=".github/walkthrough.jpg"><img src=".github/walkthrough.jpg" width="100%" alt="The landing page introduces six ways to coordinate with neighbours." /></a>

<sub>Local renders of the landing page with a signed-out test state.</sub>

1. Choose **Get started** or sign in to an existing account.
2. Find the board matching the task, such as **Surplus Food**.
3. Post the availability window or reserve a listing and coordinate pickup.

### The six boards

<a href=".github/after.jpg"><img src=".github/after.jpg" width="100%" alt="Scroll down to compare food sharing, care coordination and street reporting." /></a>

Scroll down to compare food sharing, care coordination and street reporting.

<a name="guide-1"></a>

## Six Modules

| Module | Icon | What it solves |
|--------|------|----------------|
| **Surplus Food** | 🍞 | Shops post leftover food; neighbours reserve and collect before it goes to waste |
| **Elder Care** | 💊 | Shared medicine schedule, daily dose tracking, and appointments in one place |
| **Street Fixes** | 🛠️ | Report broken lights and potholes with photos; neighbours upvote; status stays public until fixed |
| **Blood Donors** | 🩸 | One board for blood requests and donors — searchable by blood group and area |
| **Water Supply** | 🚰 | Share tanker timings, dry taps, leaks, and restored supply — posted by whoever sees it first |
| **Free Tuition** | 📚 | Neighbours offer an hour a week of free teaching; families ask for what they need. No money changes hands |

## Key Features

- **One account, six boards** — Sign in once, everything stays in one place
- **Status that moves** — Available → Reserved → Collected; Reported → In Progress → Resolved; Open → Matched
- **Neighbour-powered** — No authority required. A person, not a council inbox, closes the loop
- **No money in the app** — Tuition is free by design; food rescue is about sharing, not selling
- **Real-time boards** — Post, reserve, upvote, collect, resolve — all visible to your street
- **Mobile-first** — Works on any phone. No app store. Just open the link

## Live Demo

Visit the reference design: **[Common Ground on Base44](https://visionary-fresh-plate-link.base44.app/)**

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| **Frontend** | React 19, TanStack Start, TanStack Router, Tailwind CSS |
| **Backend** | Node.js, Express |
| **Database** | SQLite (file-based, zero config) |
| **Authentication** | JWT (JSON Web Tokens), bcrypt password hashing |
| **Styling** | Tailwind CSS, shadcn/ui components, Lucide icons |
| **HTTP Client** | Native Fetch API |
| **Build Tool** | Vite |

---

<a name="guide-2"></a>

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm (comes with Node.js)

### 1. Clone the repository

```bash
git clone https://github.com/HackerO112/common-ground.git
cd common-ground
```

### 2. Start the backend

```bash
cd server
npm install
node server.js
```

The API will run at **http://localhost:5000**

### 3. Start the frontend

Open a new terminal:

```bash
# From the root of the repository
npm install
npm run dev
```

The app will run at **http://localhost:5173**

### 4. Open the app

Go to **http://localhost:5173** in your browser.

---

## Demo access

Use a separate test account with sample data for local development. Keep sign-in details out of version control.

## API Endpoints

All endpoints require authentication (JWT Bearer token) unless noted.

### Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/auth/register` | Create account |
| `POST` | `/api/auth/login` | Sign in |
| `GET` | `/api/auth/me` | Get current user |

### Surplus Food

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/surplus-listings` | List food listings |
| `POST` | `/api/surplus-listings` | Post surplus food |
| `POST` | `/api/surplus-listings/:id/reserve` | Reserve a listing |
| `POST` | `/api/surplus-listings/:id/collect` | Mark as collected |
| `POST` | `/api/surplus-listings/:id/release` | Release reservation |
| `DELETE` | `/api/surplus-listings/:id` | Delete own listing |

### Elder Care

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/medicines` | List medicines |
| `POST` | `/api/medicines` | Add medicine |
| `PUT` | `/api/medicines/:id` | Update medicine |
| `DELETE` | `/api/medicines/:id` | Delete medicine |
| `GET` | `/api/dose-logs` | List dose logs |
| `POST` | `/api/dose-logs` | Log a dose |
| `DELETE` | `/api/dose-logs/:id` | Delete dose log |
| `GET` | `/api/appointments` | List appointments |
| `POST` | `/api/appointments` | Add appointment |
| `PUT` | `/api/appointments/:id` | Update appointment |
| `DELETE` | `/api/appointments/:id` | Delete appointment |

### Street Fixes

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/neighborhood-issues` | List issues |
| `POST` | `/api/neighborhood-issues` | Report an issue |
| `POST` | `/api/neighborhood-issues/:id/upvote` | Upvote an issue |
| `PUT` | `/api/neighborhood-issues/:id` | Update status |
| `DELETE` | `/api/neighborhood-issues/:id` | Delete own issue |

### Blood Donors

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/blood-requests` | List blood requests |
| `POST` | `/api/blood-requests` | Post blood request |
| `PUT` | `/api/blood-requests/:id` | Update request status |
| `DELETE` | `/api/blood-requests/:id` | Delete own request |
| `GET` | `/api/blood-donors` | List available donors |
| `POST` | `/api/blood-donors` | Register as donor |
| `GET` | `/api/blood-donors/me` | My donor status |
| `PUT` | `/api/blood-donors/toggle` | Pause/resume listing |

### Water Supply

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/water-updates` | List water updates |
| `POST` | `/api/water-updates` | Post water update |
| `PUT` | `/api/water-updates/:id` | Update status |
| `DELETE` | `/api/water-updates/:id` | Delete own update |

### Free Tuition

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/tuition-posts` | List tuition posts |
| `POST` | `/api/tuition-posts` | Create offer or request |
| `PUT` | `/api/tuition-posts/:id` | Update status |
| `DELETE` | `/api/tuition-posts/:id` | Delete own post |

### Dashboard

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/api/dashboard/stats` | Dashboard statistics |

### File Upload

| Method | Endpoint | Description |
|--------|----------|-------------|
| `POST` | `/api/uploads` | Upload a photo (multipart/form-data) |

---

## Project Structure

```
common-ground/
├── server/                  # Express + SQLite backend
│   ├── server.js            # Main server file with all API routes
│   ├── models/db.js         # SQLite database connection
│   ├── database.sqlite      # Auto-created SQLite database
│   ├── uploads/             # Uploaded photos
│   └── package.json
├── src/                     # React frontend (TanStack Start)
│   ├── api/api.js           # API client (fetch wrapper)
│   ├── lib/AuthContext.jsx  # Authentication context
│   ├── routes/              # File-based routes
│   │   ├── index.jsx        # Landing page (6 modules)
│   │   ├── login.jsx        # Sign in
│   │   ├── register.jsx     # Sign up
│   │   ├── _authed/         # Authenticated routes
│   │   │   ├── dashboard.jsx
│   │   │   ├── food.jsx
│   │   │   ├── care.jsx
│   │   │   ├── fixes.jsx
│   │   │   ├── blood.jsx
│   │   │   ├── water.jsx
│   │   │   └── tuition.jsx
│   │   └── __root.jsx       # Root layout
│   ├── components/          # Reusable UI components
│   └── lib/                 # Utilities
├── package.json
├── vite.config.js
├── tailwind.config.js
└── README.md
```

---

## Design Reference

The UI is inspired by the Base44 reference implementation:
- **[Live Reference](https://visionary-fresh-plate-link.base44.app/)**
- Dark theme with green accent color
- Gradient module cards with numbered sections
- Clean, neighbourhood-first typography

---

## What Makes This Different

Most community apps try to do everything. Common Ground does six things well:

1. **No middleman** — Neighbours connect directly. No agency fees, no commissions.
2. **No money in the loop** — Tuition is free. Food is rescued, not sold. Blood is donated, not bought.
3. **Status that matters** — Every post has a lifecycle. Nothing disappears into an inbox.
4. **Built for streets, not cities** — Small scale, high trust, immediate impact.

---

<a name="guide-3"></a>

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

---

## 🆓 Free alternative to paid tools

Common Ground is free to self-host. It replaces paid neighbourhood and community-management subscriptions with six shared boards:

| Paid tool | What people pay for | Free alternative in Common Ground |
| :--- | :--- | :--- |
| **Nextdoor ads / business plans** | Paid promotion and business tools for neighbourhood reach | Free neighbourhood boards for six local needs with no ads |
| **Meetup Pro** | Subscription for running community groups | Free community coordination with open sign-up and six purpose-built modules |
| **SignUpGenius paid plans** | Paid plans for advanced sign-up forms | Free blood-donor, tuition, water and food-rescue boards with live status |
| **Local HOA / community portals** | Paid society-management software | Free self-hosted React + Express app with SQLite and demo login |

## License

MIT License — feel free to use this in your own neighbourhood.

---

<p align="center">
  <b>Common Ground</b> — Rescue tonight's bread, log this morning's tablets, report the light that's been out for three winters.<br>
  Six everyday problems. One place to solve them.
</p>
