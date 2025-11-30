# Employees Management System

Fullstack application for managing employees, built with React (Vite + TypeScript) on the frontend and Node.js + Express + MongoDB on the backend.

## Project Structure

```
employees_management_system/
├── server/              # Backend (Node.js + Express + MongoDB)
│   ├── src/
│   │   ├── config/      # Configuration files
│   │   ├── models/      # Database schemas
│   │   ├── controllers/ # Business logic handlers
│   │   ├── services/    # Reusable business logic
│   │   ├── routes/      # API endpoints
│   │   ├── middleware/  # Auth, validation, error handling
│   │   ├── utils/       # Utility functions
│   │   └── types/       # TypeScript types
│   └── package.json
│
└── client/              # Frontend (React + Vite + TypeScript)
    ├── src/
    │   ├── components/  # React components
    │   ├── pages/       # Page components
    │   ├── services/    # API service functions
    │   ├── hooks/       # Custom React hooks
    │   ├── context/     # React context providers
    │   ├── router/      # Routing configuration
    │   ├── middleware/  # Route guards
    │   ├── utils/       # Utility functions
    │   ├── types/       # TypeScript types
    │   └── config/      # Configuration files
    └── package.json
```

## Getting Started

### Backend Setup

1. Navigate to the server directory:
```bash
cd server
```

2. Install dependencies:
```bash
npm install
```

3. Copy `.env.example` to `.env` and configure your environment variables.

4. Run the development server:
```bash
npm run dev
```

### Frontend Setup

1. Navigate to the client directory:
```bash
cd client
```

2. Install dependencies:
```bash
npm install
```

3. Copy `.env.example` to `.env` and configure your API URL.

4. Run the development server:
```bash
npm run dev
```

## Architecture

### Backend Architecture

- **Models**: MongoDB schemas using Mongoose
- **Controllers**: Handle HTTP requests and responses
- **Services**: Business logic and data manipulation
- **Routes**: API endpoint definitions
- **Middleware**: Authentication, validation, and error handling
- **Config**: Environment and database configuration

### Frontend Architecture

- **Components**: Reusable UI components organized by feature
- **Pages**: Route-level page components
- **Services**: API communication layer
- **Hooks**: Custom React hooks for state management
- **Context**: Global state management
- **Router**: React Router configuration
- **Middleware**: Route protection and guards

## Technologies

- **Backend**: Node.js, Express, MongoDB, Mongoose, JWT, bcrypt
- **Frontend**: React, Vite, TypeScript, React Router
- **Authentication**: JWT tokens
- **Password Hashing**: bcrypt

