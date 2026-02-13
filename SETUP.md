# Setup Instructions

## 🚀 Quick Start Guide

### Prerequisites
- Node.js 18+ installed
- Git installed
- PostgreSQL 15+ (for backend)
- Redis 7+ (for caching)
- GitHub account

### Initial Setup

1. **Clone the repository** (if not already done)
   ```bash
   git clone <repository-url>
   cd Assignment
   ```

2. **Install dependencies**
   ```bash
   # Install root dependencies
   npm install
   
   # Install frontend dependencies
   cd frontend
   npm install
   
   # Install backend dependencies
   cd ../backend
   npm install
   ```

3. **Configure environment variables**
   ```bash
   # Frontend
   cd frontend
   cp .env.example .env.local
   # Edit .env.local with your configuration
   
   # Backend
   cd ../backend
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Set up database**
   ```bash
   # Create PostgreSQL database
   createdb modular_monolith_db
   
   # Run migrations (when implemented)
   npm run migrate
   ```

5. **Start development servers**
   ```bash
   # From root directory
   npm run dev
   
   # Or separately:
   # Terminal 1 - Frontend
   cd frontend
   npm run dev
   
   # Terminal 2 - Backend
   cd backend
   npm run start:dev
   ```

## 📦 Project Structure

```
Assignment/
├── frontend/          # React.js + Next.js application
├── backend/          # NestJS Modular Monolith
├── shared/           # Shared types and constants
├── docs/             # Documentation
├── scripts/          # Utility scripts
└── .github/          # CI/CD workflows
```

## 🔧 Development Tools

### VS Code Extensions (Recommended)
- ESLint
- Prettier
- TypeScript
- Tailwind CSS IntelliSense

### Git Configuration
```bash
# Set up Git user (if not already done)
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"
```

## 🐳 Docker Setup (Optional)

```bash
# Build and run with Docker Compose
docker-compose -f .docker/docker-compose.yml up --build
```

## ✅ Verification

After setup, verify everything works:

1. **Frontend**: http://localhost:3000
2. **Backend API**: http://localhost:3001
3. **Health Check**: http://localhost:3001/health

## 🆘 Troubleshooting

### Common Issues

**Issue**: Port already in use
- **Solution**: Change ports in `.env` files

**Issue**: Database connection failed
- **Solution**: Verify PostgreSQL is running and credentials are correct

**Issue**: Module not found errors
- **Solution**: Run `npm install` in the respective directory

## 📚 Next Steps

1. Read [Architecture Guide](./docs/architecture/ARCHITECTURE_GUIDE.md)
2. Review [Contributing Guide](./CONTRIBUTING.md)
3. Check [Tech Stack Guide](./docs/architecture/TECH_STACK_GUIDE.md)
