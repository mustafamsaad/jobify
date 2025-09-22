# Jobify Client - Frontend

A modern React application for job tracking and management with a clean, responsive UI and comprehensive state management.

## 🚀 Key Features

- **React Router v6** - Modern routing with nested routes and protected routes
- **Context API + useReducer** - Centralized state management without Redux
- **Responsive Design** - Mobile-first approach with styled-components
- **Interactive Charts** - Data visualization with Recharts (Area & Bar charts)
- **Advanced Search** - Real-time job filtering and pagination
- **User Authentication** - Login/register with persistent sessions
- **Dashboard Analytics** - Statistics overview with monthly application tracking

## 🛠️ Tech Stack

- **React 18** - Modern React with hooks
- **Vite** - Fast build tool and dev server
- **React Router v6** - Client-side routing
- **Styled Components** - CSS-in-JS styling
- **Axios** - HTTP client with interceptors
- **Recharts** - Data visualization library
- **React Icons** - Icon library

## 🎨 UI Components

### Core Components

- **Responsive Navbar** - User menu and navigation
- **Sidebar Navigation** - Desktop/mobile adaptive sidebar
- **Form Components** - Reusable FormRow and FormRowSelect
- **Job Cards** - Individual job display with actions
- **Search Container** - Advanced filtering interface
- **Charts Container** - Toggle between Area/Bar charts

### Pages

- **Landing Page** - Hero section with call-to-action
- **Register/Login** - Dual-purpose authentication
- **Dashboard Stats** - Analytics overview
- **Add Job** - Job creation form
- **All Jobs** - Job list with search/filter
- **Profile** - User settings and updates

## 🔄 State Management

### Context Architecture

- **Global State** - useReducer with Context API
- **Persistent Storage** - LocalStorage integration
- **Action Dispatching** - Centralized state updates
- **Axios Interceptors** - Automatic token management

### Key State Features

- User authentication state
- Job CRUD operations
- Search and filter state
- Pagination management
- Loading and error states

## 📊 Data Visualization

- **Monthly Applications** - Area chart showing application trends
- **Job Status Breakdown** - Bar chart with pending/declined/interview stats
- **Interactive Charts** - Hover effects and responsive design

## 🚦 Routing Structure

```
/                    # Dashboard (Protected)
├── /profile         # User profile
├── /add-job         # Create new job
└── /all-jobs        # Job listings
/register            # Authentication
/landing             # Public landing page
```

## 🔧 Setup & Installation

```bash
npm install
npm run dev
```

## 📁 Project Structure

```
client/
├── src/
│   ├── components/    # Reusable UI components
│   ├── pages/         # Route components
│   ├── context/       # State management
│   ├── assets/        # Images and styles
│   └── main.jsx       # App entry point
└── dist/             # Production build
```

## 🎯 Key Learning Outcomes

- Modern React patterns with hooks
- Advanced routing with nested routes
- State management without Redux
- Responsive design principles
- API integration with error handling
- Chart implementation and data visualization
