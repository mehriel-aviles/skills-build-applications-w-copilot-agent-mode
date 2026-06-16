# OctoFit Tracker

A modern multi-tier fitness tracking application built with GitHub Copilot Agent Mode.

## Architecture

### Frontend (React 19 + Vite)
- **Port:** 5173
- **Framework:** React 19
- **Build Tool:** Vite
- **Location:** `./frontend`

### Backend (Node.js + Express + TypeScript)
- **Port:** 8000
- **Runtime:** Node.js
- **Framework:** Express
- **Language:** TypeScript
- **Database ORM:** Mongoose
- **Location:** `./backend`

### Database (MongoDB)
- **Port:** 27017
- **Type:** MongoDB
- **Connection String:** `mongodb://localhost:27017/octofit-tracker`

## Getting Started

### Prerequisites
- Node.js (v18+)
- npm or yarn
- MongoDB running locally or remote connection

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

The frontend will be available at `http://localhost:5173`

### Backend Setup

```bash
cd backend
npm install
npm run dev
```

The backend will be available at `http://localhost:8000`

### Environment Configuration

Create a `.env` file in the backend directory:

```bash
cp backend/.env.example backend/.env
```

## API Endpoints

- `GET /api/health` - Health check endpoint

## Development

### Frontend Commands
- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run lint` - Run ESLint

### Backend Commands
- `npm run dev` - Start development server with hot reload
- `npm run build` - Build TypeScript to JavaScript
- `npm start` - Start production server
- `npm run lint` - Run ESLint

## Project Structure

```
octofit-tracker/
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   ├── vite.config.js
│   └── index.html
├── backend/
│   ├── src/
│   ├── package.json
│   ├── tsconfig.json
│   └── .env.example
└── README.md
```

## Technologies Used

- **Frontend:** React 19, Vite, JavaScript/JSX, CSS
- **Backend:** Express, TypeScript, Mongoose
- **Database:** MongoDB
- **Tools:** npm, ESLint

## License

MIT
