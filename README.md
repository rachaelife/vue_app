# HNG Vue App

A Vue.js application built with TypeScript, Vite, and Vue Router featuring user authentication and ticket management functionality.

## Features

- 🔐 User Authentication (Login/Signup)
- 🎫 Ticket Management System
- 🏠 Landing Page
- 📊 Dashboard
- 🎨 Modern UI with Toast Notifications
- 🔄 Vue Router for Navigation

## Tech Stack

- **Framework:** Vue 3.5.22
- **Language:** TypeScript
- **Build Tool:** Vite 7.1.11
- **Routing:** Vue Router 4.6.3
- **Node Version:** ^20.19.0 || >=22.12.0

## Project Structure

```
vue-app/
├── src/
│   ├── components/       # Reusable components
│   │   ├── Footer.vue
│   │   └── Toast.vue
│   ├── views/           # Page components
│   │   ├── Landing.vue
│   │   ├── Login.vue
│   │   ├── Signup.vue
│   │   ├── Dashboard.vue
│   │   └── TicketManagement.vue
│   ├── router/          # Vue Router configuration
│   │   └── index.ts
│   ├── utils/           # Utility functions
│   │   ├── auth.js
│   │   ├── tickets.js
│   │   └── initDemoData.js
│   ├── stores/          # State management
│   ├── assets/          # Static assets
│   ├── App.vue          # Root component
│   └── main.ts          # Application entry point
├── public/              # Public static files
├── index.html           # HTML template
└── package.json         # Project dependencies
```

## Prerequisites

Make sure you have one of the following Node.js versions installed:
- Node.js ^20.19.0 or
- Node.js >=22.12.0

## Getting Started

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd HNG_vue_app
```

2. Navigate to the vue-app directory:
```bash
cd vue-app
```

3. Install dependencies:
```bash
npm install
```

### Development

Run the development server:
```bash
npm run dev
```

The application will be available at `http://localhost:5173` (or another port if 5173 is in use).

### Build

Build the application for production:
```bash
npm run build
```

The built files will be in the `dist` directory.

### Preview

Preview the production build locally:
```bash
npm run preview
```

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

## Configuration Files

- `vite.config.ts` - Vite configuration
- `tsconfig.json` - TypeScript configuration
- `tsconfig.app.json` - TypeScript configuration for app
- `tsconfig.node.json` - TypeScript configuration for Node.js

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is private and not licensed for public use.

