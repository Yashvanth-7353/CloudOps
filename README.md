# CloudOps 🚀

A modern cloud deployment platform with real-time analytics, cost tracking, and GitHub integration. Deploy, monitor, and manage your applications all in one place.

## 📋 Features

### Core Platform
- **GitHub OAuth Authentication** – Seamless sign-in via GitHub
- **Repository Management** – Connect and manage multiple GitHub repositories
- **Deployment Dashboard** – Visual overview of all deployments with real-time status
- **Environment Variables** – Secure configuration management for deployments
- **Project Logs** – Per-project deployment logs with detailed history
- **Live Projects** – Monitor active deployments in real-time

### Analytics & Monitoring
- **Application Health** – CPU, memory, and system metrics
- **Deploy Frequency Chart** – Track deployment patterns
- **Cost Analysis** – Monthly cost breakdowns and predictions
- **Billing Dashboard** – Detailed cost tracking and suggestions

### User Experience
- **Responsive Dashboard** – Sidebar with project navigation and logo link to home
- **Settings Management** – Profile settings, connected repositories, AWS credentials
- **Pricing Page** – Transparent pricing with feature comparison
- **Dark/Light Theme** – Customizable UI theme
- **Mobile Optimized** – Full responsiveness across all devices

## 🛠 Tech Stack

### Frontend
- **React 18** + TypeScript
- **Vite** – Lightning-fast development and builds
- **Tailwind CSS** – Utility-first styling
- **Framer Motion** – Smooth animations
- **React Router** – Client-side routing
- **React Query** – Data fetching and caching

### Backend
- **Node.js** + Express
- **JWT Authentication** – Secure token-based auth
- **GitHub API Integration** – Repository and webhook access
- **Docker** – Container build support
- **Simple Git** – Repository cloning and management

## 📁 Project Structure

```
CloudOps/
├── backend/
│   ├── src/
│   │   ├── controllers/        # Business logic
│   │   │   ├── authController.js
│   │   │   ├── githubController.js
│   │   │   ├── userController.js
│   │   │   └── apiController.js
│   │   ├── routes/             # API endpoints
│   │   │   ├── authRoutes.js
│   │   │   ├── githubRoutes.js
│   │   │   ├── userRoutes.js
│   │   │   ├── apiRoutes.js
│   │   │   └── deployRoutes.js
│   │   ├── middleware/         # Middleware
│   │   │   └── webhookValidator.js
│   │   └── services/           # Utilities
│   │       └── dockerService.js
│   ├── index.js               # Server bootstrap
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── app/               # App wrapper
│   │   │   ├── App.tsx
│   │   │   ├── main.tsx
│   │   │   ├── providers/     # Context providers
│   │   │   └── router/        # Route definitions
│   │   ├── components/        # Reusable components
│   │   │   ├── analytics/
│   │   │   ├── auth/
│   │   │   ├── billing/
│   │   │   ├── dashboard/
│   │   │   ├── deployments/
│   │   │   ├── layout/        # Navbar, Sidebar, Footer
│   │   │   ├── settings/
│   │   │   └── ui/            # UI components
│   │   ├── pages/             # Page components
│   │   │   ├── Home.tsx
│   │   │   ├── Login.tsx
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Analytics.tsx
│   │   │   ├── Billing.tsx
│   │   │   ├── Settings.tsx
│   │   │   ├── Pricing.tsx
│   │   │   └── DeploymentLogs.tsx
│   │   ├── services/          # API services
│   │   ├── hooks/             # Custom React hooks
│   │   ├── context/           # Context API setup
│   │   ├── types/             # TypeScript types
│   │   ├── lib/               # Utilities
│   │   └── styles/            # Global styles
│   ├── public/                # Static assets
│   ├── vite.config.ts
│   ├── tsconfig.json
│   └── package.json
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v18+)
- npm or yarn
- Docker (for deployments)
- GitHub OAuth App credentials

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the backend root:
```env
PORT=5000
GITHUB_CLIENT_ID=your_github_client_id
GITHUB_CLIENT_SECRET=your_github_client_secret
GITHUB_WEBHOOK_SECRET=your_webhook_secret
JWT_SECRET=your_jwt_secret
FRONTEND_URL=http://localhost:3002
```

4. Start the server:
```bash
npm start
```

The backend will run on `http://localhost:5000`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file in the frontend root:
```env
VITE_API_URL=http://localhost:5000
```

4. Start the development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:3002` (or next available port if in use)

## 📚 API Endpoints

### Authentication
- `GET /auth/github` – Redirect to GitHub OAuth
- `GET /auth/github/callback` – GitHub OAuth callback
- `POST /auth/login` – Username/password login (placeholder)
- `POST /auth/logout` – Logout
- `POST /auth/verify` – Verify JWT token

### User
- `GET /user/me` – Get current user profile

### GitHub
- `GET /github/repos` – List connected repositories

### Deployments
- `POST /deploy/webhook` – GitHub webhook for auto-deployment

### Analytics & Billing (Placeholder)
- `GET /api/health` – Application health status
- `GET /api/deployments` – List deployments
- `GET /api/analytics` – Analytics data
- `GET /api/billing` – Billing information
- `POST /api/predict-cost` – Predict costs

## 🔐 Authentication Flow

1. User clicks "Sign in with GitHub"
2. Redirected to `GET /auth/github` → GitHub OAuth login
3. GitHub redirects back to `GET /auth/github/callback`
4. Backend verifies code, fetches user data, issues JWT
5. Frontend receives token, saves to localStorage
6. All subsequent requests include JWT in Authorization header

## 📦 Building for Production

### Frontend Build
```bash
cd frontend
npm run build
```

Output will be in `frontend/dist/`

### Backend Deployment
Ensure all environment variables are set in production, then:
```bash
npm start
```

## 🧪 Development Tips

- **Hot Reload** – Both frontend (Vite HMR) and backend support auto-reload
- **Database** – Currently using localStorage for frontend state; add a real DB for production
- **Docker** – The platform supports Docker deployments; ensure Docker daemon is running
- **Logging** – Check browser console (frontend) and terminal (backend) for debug info

## 🐛 Troubleshooting

### Port Already in Use
If port 3002 is already in use, Vite automatically tries the next available port (3003, 3004, etc.)

### CORS Issues
Ensure `FRONTEND_URL` in backend `.env` matches your frontend domain

### Auth Token Expiration
JWT tokens are validated on each request; expired tokens will redirect to login

### Docker Build Failures
Ensure Docker is running and the repository clone succeeds before attempting build


## 📝 License

This project is open source.

## 🤝 Contributing

Contributions are welcome! Please fork the repository and submit a pull request with your improvements.

---

**Last Updated:** May 13, 2026  
**Status:** Development Complete – Production Hardening In Progress
