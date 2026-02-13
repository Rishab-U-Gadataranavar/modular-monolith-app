# Contributing Guide

Thank you for your interest in contributing to this project! This document provides guidelines and instructions for contributing.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Coding Standards](#coding-standards)
- [Commit Guidelines](#commit-guidelines)
- [Pull Request Process](#pull-request-process)

## 📜 Code of Conduct

- Be respectful and inclusive
- Focus on constructive feedback
- Follow the project's coding standards
- Test your changes thoroughly

## 🚀 Getting Started

1. Fork the repository
2. Clone your fork: `git clone <your-fork-url>`
3. Create a branch: `git checkout -b feature/your-feature-name`
4. Install dependencies: `npm run install:all`
5. Make your changes
6. Test your changes: `npm test`
7. Commit following our guidelines
8. Push and create a Pull Request

## 🔄 Development Workflow

### Branch Naming Convention

- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation updates
- `refactor/` - Code refactoring
- `test/` - Test additions/updates
- `chore/` - Maintenance tasks

### Example:
```bash
git checkout -b feature/user-authentication
git checkout -b fix/login-bug
git checkout -b docs/api-documentation
```

## 💻 Coding Standards

### TypeScript

- Use TypeScript for all new code
- Enable strict mode
- Avoid `any` types
- Use interfaces for object shapes
- Use types for unions and intersections

### Code Style

- Follow ESLint and Prettier configurations
- Use meaningful variable and function names
- Write self-documenting code
- Add comments for complex logic
- Keep functions small and focused

### File Organization

- Follow the existing folder structure
- Co-locate related files
- Use index files for clean exports
- Keep components modular and reusable

## 📝 Commit Guidelines

We follow [Conventional Commits](https://www.conventionalcommits.org/) specification:

### Format:
```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

### Examples:
```bash
feat(auth): add JWT authentication
fix(products): resolve product listing bug
docs(readme): update installation instructions
refactor(users): simplify user service logic
test(orders): add order creation tests
```

## 🔍 Pull Request Process

1. **Update Documentation**: Update README.md if needed
2. **Add Tests**: Include tests for new features
3. **Ensure Tests Pass**: All tests must pass
4. **Update CHANGELOG**: Add entry to CHANGELOG.md
5. **Create PR**: Use descriptive title and description
6. **Link Issues**: Reference related issues
7. **Request Review**: Request review from maintainers

### PR Template:
```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
- [ ] Unit tests added/updated
- [ ] E2E tests added/updated
- [ ] Manual testing completed

## Checklist
- [ ] Code follows style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex code
- [ ] Documentation updated
- [ ] No new warnings generated
```

## 🧪 Testing Requirements

- Write tests for all new features
- Maintain or improve code coverage
- Ensure all existing tests pass
- Test edge cases and error scenarios

## 📚 Documentation

- Update README.md for user-facing changes
- Add JSDoc comments for public APIs
- Update API documentation if endpoints change
- Keep architecture docs up to date

## ✅ Checklist Before Submitting

- [ ] Code follows project style guidelines
- [ ] Self-review completed
- [ ] Comments added for complex logic
- [ ] Documentation updated
- [ ] Tests added/updated
- [ ] All tests pass
- [ ] No console.logs or debug code
- [ ] No commented-out code
- [ ] CHANGELOG.md updated

## 🎯 Questions?

If you have questions, please:
1. Check existing documentation
2. Search existing issues
3. Create a new issue with the `question` label

Thank you for contributing! 🎉
