# Task Manager – Frontend (React)

A daily task manager built with React and Material UI. Pick a date on the calendar to see that day's tasks, then add, edit, complete or delete tasks, each with a priority level. It works with the [PHP backend API](https://github.com/MajdEdlbi/Taskmanager-backend).

![Task Manager screenshot](crudweb.png)

## Features

- Full CRUD: create, read, update and delete tasks
- Calendar date picker to browse tasks by day
- Task priorities and a completion toggle
- Animated UI with Material UI and Framer Motion

## Tech stack

React 18 · Material UI · MUI Date Pickers · Day.js / date-fns · Framer Motion · Fetch API

## Run locally

Start the [backend](https://github.com/MajdEdlbi/Taskmanager-backend) first (`php -S localhost:8000`), then:

```bash
git clone https://github.com/MajdEdlbi/Taskmanager-frontend.git
cd Taskmanager-frontend
npm install
npm start
```

The app opens at http://localhost:3000.

## Scripts

| Command | Description |
|---|---|
| `npm start` | Run the development server |
| `npm test` | Run tests |
| `npm run build` | Build for production into `build/` |
