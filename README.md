# 🏋️ MoveTrack — Workout Tracking Application

MoveTrack is a mobile-first fitness tracking application designed for planning, logging, and reviewing workouts at home or in the gym.

The project focuses on component-based architecture, state management, cloud data persistence, and an intuitive mobile user experience.

## 🔗 Live Demo

[![Live Demo](https://img.shields.io/badge/Live_Demo-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://move-track-seven.vercel.app)

## 📸 Screenshots

### Authentication & Workout Setup

<p align="center">
  <img src="./screenshots/login.png" width="30%" alt="Authentication" />
  <img src="./screenshots/dashboard.png" width="30%" alt="Dashboard" />
  <img src="./screenshots/workout-setup.png" width="30%" alt="Workout Setup" />
</p>

### Workout Tracking & Statistics

<p align="center">
  <img src="./screenshots/exercises.png" width="30%" alt="Exercise Catalog" />
  <img src="./screenshots/active-workout.png" width="30%" alt="Active Workout" />
  <img src="./screenshots/profile.png" width="30%" alt="Profile and Statistics" />
</p>

## 🛠 Tech Stack

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)
![Material UI](https://img.shields.io/badge/Material_UI-007FFF?style=for-the-badge&logo=mui&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Firestore](https://img.shields.io/badge/Firestore-FF7139?style=for-the-badge&logo=firebase&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-CA4245?style=for-the-badge&logo=reactrouter&logoColor=white)
![React Final Form](https://img.shields.io/badge/React_Final_Form-444444?style=for-the-badge)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)

## ✨ Key Features

- User registration, authentication, and logout.
- Protected application routes.
- Workout configuration and training program selection.
- Exercise catalog with search and filtering.
- Exercise filtering based on available equipment.
- Active workout tracking with a session timer.
- Logging weights, repetitions, and completed sets.
- Workout history and detailed session information.
- Personal profile and aggregated workout statistics.
- Cloud data persistence using Firestore.
- Mobile-first responsive interface.

## 🏗 Architecture

The application follows a component-based architecture with separate layers for UI components, pages, application state, configuration, data models, and utility functions.

```text
src/
├── assets/        # Application assets
├── components/    # Reusable UI components
├── config/        # Firebase configuration
├── data/          # Exercise and equipment data
├── layouts/       # Application layouts
├── pages/         # Application pages
├── store/         # Redux Toolkit state management
├── theme/         # Material UI theme
├── types/         # TypeScript data models
├── utils/         # Utility functions
├── App.tsx
└── main.tsx
```

## ⚙️ Technical Implementation

- Redux Toolkit for authentication and workout draft state.
- TanStack Query for exercise and equipment data fetching and caching.
- Firebase Authentication for user account management.
- Cloud Firestore for storing and retrieving workout data.
- React Router for navigation and protected routes.
- React Final Form for workout configuration and authentication forms.
- Material UI with custom theming and responsive styling.
- TypeScript for application data models and component interfaces.

## 📦 Getting Started

### Clone the repository

```bash
git clone https://github.com/Gawaka/MoveTrack.git
cd MoveTrack
```

### Install dependencies

```bash
npm ci
```

### Configure Firebase

Create a `.env.local` file in the project root and provide your Firebase web application configuration:

```env
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
VITE_FIREBASE_MEASUREMENT_ID=
```

Enable Email/Password authentication and configure Cloud Firestore in your Firebase project.

The application requires exercise and equipment collections, appropriate Firestore security rules, and indexes for workout queries.

Do not commit environment files containing credentials or service account keys.

### Start the development server

```bash
npm run dev
```

### Build for production

```bash
npm run build
```

### Run ESLint

```bash
npm run lint
```

## 🚀 Development Roadmap

MoveTrack is an ongoing personal project with plans to transition from Firebase to a dedicated backend architecture.

Planned improvements:

- [ ] Dedicated backend using Node.js and TypeScript.
- [ ] REST API development with Hono.
- [ ] PostgreSQL database and Drizzle ORM.
- [ ] Backend-managed authentication and authorization.
- [ ] Docker-based development environment.
- [ ] Improved application architecture and type safety.
- [ ] Automated unit and integration testing.
- [ ] Advanced workout analytics and progress visualization.

## 👨‍💻 Author

Maksym — Frontend Developer

[![GitHub](https://img.shields.io/badge/GitHub-Gawaka-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Gawaka)
