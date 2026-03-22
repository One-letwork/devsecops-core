# Getting Started with DevSecOps-Core

This guide walks you through setting up DevSecOps-Core in your project.

## Prerequisites

- Docker & Docker Compose installed
- Git repository initialized
- GitHub account with a repository
- Node.js 18+ (for local development)

## Step 1: Copy DevSecOps-Core Files

```bash
# Clone or copy the entire folder
cp -r devsecops-core /your/project

# Or copy selectively to existing project:
cp -r devsecops-core/.github/workflows /your/project
cp -r devsecops-core/docker /your/project
cp -r devsecops-core/kubernetes /your/project
```

## Step 2: Set Up Environment Files

```bash
# Copy the example environment
cp devsecops-core/.env.example /your/project/.env

# Edit with your configuration
nano /your/project/.env
```

### Required Environment Variables

```bash
# Application
NODE_ENV=development
PORT=3000
LOG_LEVEL=debug

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/appdb

# Registry (for Docker images)
DOCKER_REGISTRY=ghcr.io
DOCKER_IMAGE=your-username/your-app

# Monitoring (optional)
SENTRY_DSN=
DATADOG_API_KEY=
```

## Step 3: Test Locally with Docker Compose

```bash
# Start development environment
docker-compose -f docker/docker-compose.dev.yml up --build

# In another terminal, verify it's running
curl http://localhost:3000/health

# Stop with
docker-compose -f docker/docker-compose.dev.yml down
```

### Troubleshooting Local Setup

**Port 3000 already in use?**
```bash
docker-compose -f docker/docker-compose.dev.yml up -p 8000:3000
```

**Database connection failed?**
```bash
# Check logs
docker-compose logs database

# Verify DATABASE_URL in .env
```

## Step 4: Configure GitHub

### 4.1 Enable GitHub Actions

1. Go to your repository
2. Click **Settings** → **Actions** → **General**
3. Enable Actions

### 4.2 Add Secrets

```bash
# Using GitHub CLI
gh secret set DATABASE_URL --body "postgresql://user:pass@host:5432/db"
gh secret set DOCKER_REGISTRY_TOKEN --body "ghcr.io_token"
gh secret set DEPLOY_KEY --body "ssh-rsa ..."
```

**Or manually in GitHub UI:**
1. Settings → Secrets and variables → Actions
2. Click "New repository secret"
3. Add each secret

### 4.3 Required Secrets

- `DATABASE_URL` - Database connection string
- `DOCKER_REGISTRY_TOKEN` - Docker registry authentication token
- `DEPLOY_KEY` - SSH key for deployment server
- `SLACK_WEBHOOK` (optional) - For CI/CD notifications

## Step 5: Customize Workflows

Edit `.github/workflows/` files for your setup:

### ci.yml - Build and Test

```yaml
# Update these for your tech stack
- name: Run tests
  run: npm run test  # or yarn test, pytest, etc.

- name: Build
  run: npm run build
```

### security.yml - Security Checks

```yaml
# Enable/disable scans as needed
- name: Run CodeQL
  uses: github/codeql-action/analyze@v2
```

### deploy-prod.yml - Production Deployment

```yaml
# Update deployment target
env:
  DEPLOY_HOST: your-prod-server.com
  DEPLOY_USER: deploy
```

## Step 6: First Deployment

```bash
# Create a simple change
echo "# DevSecOps Ready" >> README.md

# Commit and push
git add .
git commit -m "chore: add DevSecOps setup"
git push origin main

# Watch CI/CD run
# Go to Actions tab in GitHub to see pipeline
```

## Step 7: Deploy to Staging

Once CI passes:

```bash
# Create release branch
git checkout -b release/1.0.0

# Update version
npm version patch  # or minor/major

# Create tag
git tag -a v1.0.0 -m "Release version 1.0.0"
git push origin --tags

# GitHub Actions will automatically build and deploy
```

## Verify Deployment

```bash
# Check if app is running
curl https://your-staging.com/health

# View logs
kubectl logs -n staging deployment/your-app

# Or check deployment status
gh deployment list
```

## Common Commands

### Local Development
```bash
# Start services
docker-compose -f docker/docker-compose.dev.yml up

# Rebuild after dependency changes
docker-compose -f docker/docker-compose.dev.yml up --build

# View logs
docker-compose logs -f app

# Stop everything
docker-compose down
```

### Manual Deployment
```bash
# Build image
docker build -f docker/Dockerfile.prod -t your-app:latest .

# Push to registry
docker push your-registry/your-app:latest

# Deploy to Kubernetes
kubectl apply -f kubernetes/deployment.yaml

# Check status
kubectl rollout status deployment/your-app
```

### Health Checks
```bash
# Check app health
curl http://localhost:3000/health

# Check database
curl http://localhost:3000/health/db

# Check dependencies
curl http://localhost:3000/health/dependencies
```

## Next Steps

1. ✅ Local setup working with Docker Compose
2. ✅ GitHub workflows configured and running
3. ✅ Secrets added to GitHub
4. ✅ First commit triggered CI/CD pipeline
5. Read **[DEPLOYMENT.md](../docs/DEPLOYMENT.md)** for production setup
6. Read **[SECURITY.md](../docs/SECURITY.md)** for security hardening
7. Read **[INFRASTRUCTURE.md](../docs/INFRASTRUCTURE.md)** for architecture details

## Troubleshooting

### "Docker daemon not running"
```bash
# macOS/Windows: Start Docker Desktop
# Linux: 
sudo systemctl start docker
```

### "Permission denied while trying to connect to Docker daemon"
```bash
sudo usermod -aG docker $USER
newgrp docker
```

### "Workflow not running"
1. Check if Actions is enabled in Settings
2. Verify `.github/workflows/*.yml` exist
3. Check for YAML syntax errors

### "Secrets not found in CI"
1. Verify secret names match in workflow files
2. Secrets are NOT available to PR from forks
3. Use GitHub CLI: `gh secret list` to verify

## Getting Help

- Check logs: `docker-compose logs -f`
- Review workflow runs in GitHub Actions tab
- Check [TROUBLESHOOTING.md](../docs/TROUBLESHOOTING.md)
- Read examples in `examples/` folder

---

**You're ready! Push to GitHub and watch the magic happen.** ✨
