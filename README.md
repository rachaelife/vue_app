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

## Deployment

### Deploy to Vercel (Recommended)

This project is configured for easy deployment on Vercel.

#### Option 1: Deploy via Vercel Dashboard

1. **Connect your repository to Vercel:**
   - Go to [Vercel](https://vercel.com/)
   - Click "New Project"
   - Import your Git repository
   - Vercel will automatically detect the configuration from `vercel.json`
   - Click "Deploy"

2. **Vercel will automatically:**
   - Install dependencies from the `vue-app` directory
   - Build the production bundle
   - Deploy the static files from `vue-app/dist`
   - Set up automatic deployments for future commits

#### Option 2: Deploy via Vercel CLI

```bash
# Install Vercel CLI globally
npm install -g vercel

# Deploy from the project root
vercel

# For production deployment
vercel --prod
```

3. **Custom Domain (Optional):**
   - Go to your project settings in Vercel
   - Navigate to the "Domains" tab
   - Add your custom domain

The deployment is configured via `vercel.json` which handles:
- Build commands for the nested `vue-app` directory
- Output directory configuration
- SPA routing (redirects all routes to index.html)

### Deploy to Railway

This project is also configured for deployment on Railway.

1. **Connect your repository to Railway:**
   - Go to [Railway](https://railway.app/)
   - Click "New Project"
   - Select "Deploy from GitHub repo"
   - Choose this repository

2. **Railway will automatically:**
   - Detect the Node.js application using the configuration files
   - Install dependencies from the `vue-app` directory
   - Build the production bundle
   - Start the preview server

The Railway deployment is configured via:
- `railway.toml` - Railway-specific configuration
- `nixpacks.toml` - Build and runtime configuration

## Configuration Files

- `vite.config.ts` - Vite configuration (includes preview server settings)
- `tsconfig.json` - TypeScript configuration
- `tsconfig.app.json` - TypeScript configuration for app
- `tsconfig.node.json` - TypeScript configuration for Node.js
- `vercel.json` - Vercel deployment configuration
- `railway.toml` - Railway deployment configuration
- `nixpacks.toml` - Nixpacks build configuration

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is private and not licensed for public use.

