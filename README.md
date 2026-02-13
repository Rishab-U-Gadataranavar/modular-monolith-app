# Production-Ready Modular Monolith Application

A scalable, production-ready full-stack application built with modern technologies following industry best practices.

## 🏗️ Architecture

This project follows a **Modular Monolith** architecture pattern, designed to scale from hundreds to thousands of users while maintaining simplicity and developer productivity.

## 🛠️ Tech Stack

### Frontend
- **React.js 18+** - UI library
- **Next.js 14+** - React framework with SSR/SSG
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling

### Backend
- **Node.js 18+** - Runtime environment
- **NestJS** - Progressive Node.js framework
- **TypeScript** - Type safety
- **PostgreSQL** - Primary database
- **Redis** - Caching and sessions

### Infrastructure
- **Docker** - Containerization
- **AWS** - Cloud hosting
- **GitHub Actions** - CI/CD

## 📁 Project Structure

```
project-root/
├── frontend/          # React.js + Next.js application
├── backend/           # NestJS Modular Monolith
├── shared/            # Shared types and constants
├── docs/              # Project documentation
├── scripts/           # Utility scripts
└── .github/           # CI/CD workflows
```

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- PostgreSQL 15+
- Redis 7+
- Docker (optional)

### Installation

1. Clone the repository
```bash
git clone <repository-url>
cd Assignment
```

2. Install dependencies
```bash
# Frontend
cd frontend
npm install

# Backend
cd ../backend
npm install
```

3. Set up environment variables
```bash
# Copy example files
cp frontend/.env.example frontend/.env.local
cp backend/.env.example backend/.env
```

4. Start development servers
```bash
# Frontend (from frontend/)
npm run dev

# Backend (from backend/)
npm run start:dev
```

## 📚 Documentation

- [Architecture Guide](./docs/architecture/ARCHITECTURE_GUIDE.md)
- [Tech Stack Guide](./docs/architecture/TECH_STACK_GUIDE.md)
- [Complete Architecture](./docs/architecture/COMPLETE_ARCHITECTURE.md)
- [Folder Structure](./FOLDER_STRUCTURE.md)

## 🧪 Testing

```bash
# Frontend tests
cd frontend
npm test

# Backend tests
cd backend
npm test

# E2E tests
cd backend
npm run test:e2e
```

## 🐳 Docker

```bash
# Build and run with Docker Compose
docker-compose -f .docker/docker-compose.yml up
```

## 📝 Contributing

1. Create a feature branch
2. Make your changes
3. Write/update tests
4. Submit a pull request

## 📄 License

MIT License

## 👥 Team

This project follows industry-standard practices for team collaboration and scalability.
