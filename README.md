# CampusNav — 3D Digital Twin Campus Navigation System

A mobile-first, full-stack indoor and outdoor campus navigation web application built for **Government Engineering College (GEC) Palakkad**. CampusNav helps students, faculty, and campus visitors locate classrooms, laboratories, administrative offices, and faculty cabins in real time.

## Key Features
- **Interactive 3D Digital Twin:** Integrated the **Mappedin Web SDK / REST API** to render an interactive 3D map of the campus with floor-level switching and smooth camera controls.
- **Turn-by-Turn Routing:** Calculates optimal walking paths between campus landmarks, departments, and specific rooms.
- **Database-Synced Directory:** Connects room metadata, department schedules, and faculty cabin locations stored in **MongoDB** directly to map waypoints.
- **Mobile-First Performance:** Built with **React.js** and responsive layouts optimized for fast loading on smartphones across variable campus network conditions.

## Tech Stack
- **Frontend:** React.js, JavaScript (ES6+), HTML5, CSS3, Mappedin Web SDK
- **Backend:** Node.js, Express.js, RESTful APIs
- **Database:** MongoDB / MongoDB Atlas
- **Deployment:** Vercel / Cloud Hosting

## Architecture Overview
1. **Client Layer (React + Mappedin SDK):** Renders the 3D venue geometry, handles search/autocomplete queries, and displays turn-by-turn navigation polylines.
2. **API Layer (Node.js + Express):** Serves structured location metadata, room availability, and search indexing endpoints.
3. **Persistence Layer (MongoDB):** Stores normalized building, floor, room, and faculty directory records linked to Mappedin node IDs.

## Local Setup
```bash
# Clone the repository
git clone https://github.com/imthiyasibnuibrahim/campusnav.git
cd campusnav

# Install dependencies and start development server
npm install
npm run dev
```

## Author
**Imthiyas Ibnu Ibrahim** — B.Tech CSE, Government Engineering College Palakkad  
[GitHub](https://github.com/imthiyasibnuibrahim) • [Portfolio](https://imthiyas-portfolio.vercel.app/)
