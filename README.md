# Task Manager

A React application for organizing tasks, tracking expenses, and chatting with an AI assistant.

**Live demo:** https://task-manager-react-6uff.onrender.com

![Task Manager preview](./src/assets/image.png)

## Features

### Tasks

- Create tasks with high, medium, or low priority
- Mark tasks as complete and delete individual tasks
- Filter tasks by priority or completion status
- View task totals and priority breakdowns
- Clear all completed tasks

### Expenses

- Add expenses with an amount, category, date, and note
- Delete expense entries
- View total spending and category breakdowns
- Explore expenses through pie and bar charts

### AI Assistant

- Ask questions about tasks and spending
- Send follow-up messages in an interactive chat
- AI chat is available to registered and logged-in users

### Accounts

- Register and log in with JWT-based authentication
- Continue as a guest
- Guest task and expense changes stay in the current browser session
- Guest users cannot access the AI assistant

## Tech Stack

- React 19
- React Router
- Axios
- Recharts
- Vite
- ESLint

## Routes

| Route | Description |
| --- | --- |
| `/login` | Log in to an existing account |
| `/register` | Create an account |
| `/` | Task manager |
| `/expenses` | Expense tracker and charts |
| `/ai` | AI assistant |

The task, expense, and AI pages require an authenticated or guest session.

## Backend API

The frontend uses Axios and sends the stored JWT in the `Authorization` header.

By default, requests use:

```text
https://task-manager-backend-ctw2.onrender.com
```

To use a different backend, create a `.env` file in the project root:

```env
VITE_API_URL=http://localhost:5000
```

The application expects the backend to provide authentication, task, expense, and AI chat endpoints.

## Running Locally

### Prerequisites

- Node.js
- npm
- A running backend API, or access to the default hosted backend

### Setup

```bash
git clone https://github.com/pasanghilp-art/task-manager-react.git
cd task-manager-react
npm install
npm run dev
```

Vite will print the local development URL in the terminal.

### Available Scripts

```bash
npm run dev      # Start the development server
npm run build    # Create a production build
npm run preview  # Preview the production build
npm run lint     # Run ESLint
```
