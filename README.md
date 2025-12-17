# React Template

A modern React template powered by Vite with routing, styling, and best practices pre-configured.

## ✨ Features

- ⚡ **Vite** - Lightning fast build tool with HMR
- ⚛️ **React 19** - Latest React with modern features
- 🛣️ **React Router DOM** - Client-side routing
- 📡 **Axios** - HTTP client for API requests
- 🎨 **CSS** - Global styles ready to customize
- 📏 **ESLint + Prettier** - Code linting and formatting
- 📁 **Organized Structure** - Clean folder architecture

## 📁 Project Structure

```
src/
├── assets/          # Static assets (images, fonts, etc.)
├── pages/           # Page components
│   ├── home/        # Home page
│   └── not-found/   # 404 page
├── routes/          # Route configuration
├── styles/          # Global styles
├── App.jsx          # Root component
└── main.jsx         # Entry point
```

## 🚀 Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd react-template

# Install dependencies
npm install

# Copy environment variables
cp .env.example .env
```

### Development

```bash
# Start development server
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) to view it in the browser.

### Build

```bash
# Build for production
npm run build

# Preview production build
npm run preview
```

### Linting

```bash
# Run ESLint
npm run lint
```

## ⚙️ Environment Variables

Create a `.env` file in the root directory. See `.env.example` for available variables.

| Variable            | Description               | Default                   |
| ------------------- | ------------------------- | ------------------------- |
| `VITE_APP_NAME`     | Application name          | React Template            |
| `VITE_APP_VERSION`  | Application version       | 0.0.0                     |
| `VITE_API_BASE_URL` | Base URL for API requests | http://localhost:3000/api |
| `VITE_NODE_ENV`     | Environment mode          | development               |

### Usage in Code

```javascript
const appName = import.meta.env.VITE_APP_NAME
const apiUrl = import.meta.env.VITE_API_BASE_URL
```

## 📦 Scripts

| Script            | Description              |
| ----------------- | ------------------------ |
| `npm run dev`     | Start development server |
| `npm run build`   | Build for production     |
| `npm run preview` | Preview production build |
| `npm run lint`    | Run ESLint               |

## 🛠️ Tech Stack

- [React](https://react.dev/) - UI Library
- [Vite](https://vite.dev/) - Build Tool
- [React Router](https://reactrouter.com/) - Routing
- [Axios](https://axios-http.com/) - HTTP Client
- [ESLint](https://eslint.org/) - Linting
- [Prettier](https://prettier.io/) - Code Formatting

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
