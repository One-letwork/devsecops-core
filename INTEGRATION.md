# Integrating DevSecOps-Core into Your Project

This guide explains how to integrate DevSecOps infrastructure into an existing project.

## Integration Paths

### Path 1: Copy Everything (Recommended for New Projects)

```bash
# Copy entire DevSecOps folder
cp -r devsecops-core /your/new/project
cd /your/new/project
rm -rf .git && git init
```

**Best for:** Brand new projects, monorepos

### Path 2: Selective Copy (for Existing Projects)

```bash
# Copy only what you need
cp -r devsecops-core/.github/workflows /your/project
cp -r devsecops-core/docker /your/project
cp devsecops-core/.env.example /your/project
```

**Best for:** Existing projects, gradual adoption

### Path 3: Git Submodule (for Shared Infrastructure)

```bash
# Add as submodule
cd /your/project
git submodule add https://github.com/your-org/devsecops-core.git infrastructure

# Update workflows
ln -s infrastructure/.github/workflows .github/workflows
```

**Best for:** Multiple projects, centralized management

## Integration Checklist

### ✅ Phase 1: Environment Setup (30 min)

- [ ] Copy files to project
- [ ] Create `.env` from `.env.example`
- [ ] Configure database connection
- [ ] Update Docker registry details
- [ ] Test locally: `docker-compose up`

### ✅ Phase 2: GitHub Setup (15 min)

- [ ] Enable GitHub Actions in settings
- [ ] Add secrets: `DATABASE_URL`, `DOCKER_REGISTRY_TOKEN`
- [ ] Configure branch protection rules
- [ ] Enable required status checks

### ✅ Phase 3: Workflow Customization (45 min)

- [ ] Review `ci.yml` - update build commands
- [ ] Review `security.yml` - enable needed scans
- [ ] Update `deploy-staging.yml` - set staging target
- [ ] Update `deploy-prod.yml` - set production target

### ✅ Phase 4: Testing (30 min)

- [ ] Push to main branch
- [ ] Verify CI workflow runs
- [ ] Check build succeeds
- [ ] Verify tests pass
- [ ] Check security scans complete

### ✅ Phase 5: Deployment Testing (1 hour)

- [ ] Deploy to staging manually
- [ ] Verify health checks pass
- [ ] Test application functionality
- [ ] Review logs for errors
- [ ] Practice rollback procedure

## Tech Stack Customization

### For Node.js/TypeScript APIs

**Update `.github/workflows/ci.yml`:**
```yaml
- name: Install dependencies
  run: npm ci

- name: Run tests
  run: npm run test

- name: Build
  run: npm run build

- name: Lint
  run: npm run lint
```

**Update `docker/Dockerfile.prod`:**
```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
CMD ["node", "dist/index.js"]
```

### For Python Services

**Update `.github/workflows/ci.yml`:**
```yaml
- name: Set up Python
  uses: actions/setup-python@v4
  with:
    python-version: '3.11'

- name: Install dependencies
  run: pip install -r requirements.txt

- name: Run tests
  run: pytest

- name: Lint
  run: flake8 src/
```

**Update `docker/Dockerfile.prod`:**
```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0"]
```

### For React/Next.js Apps

**Update `.github/workflows/ci.yml`:**
```yaml
- name: Install dependencies
  run: npm ci

- name: Build
  run: npm run build

- name: Run tests
  run: npm run test

- name: Run e2e tests
  run: npm run test:e2e
```

**Update `docker/Dockerfile.prod`:**
```dockerfile
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public
CMD ["npm", "start"]
```

## Environment Variables

### Required Variables

Create `.env` file with:

```bash
# Application
NODE_ENV=development
PORT=3000
LOG_LEVEL=debug

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/dbname

# Security
JWT_SECRET=your-jwt-secret-key
ENCRYPTION_KEY=your-encryption-key

# Container Registry
DOCKER_REGISTRY=ghcr.io
DOCKER_USERNAME=your-username
DOCKER_IMAGE_NAME=your-app

# Optional: Monitoring
SENTRY_DSN=https://xxxx@sentry.io/xxxx
DATADOG_API_KEY=
LOG_AGGREGATOR_URL=

# Optional: Notifications
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/xxx
```

### Security: Never Commit Secrets

❌ **Bad:**
```bash
DATABASE_URL=postgresql://prod_user:prod_pass@prod.db:5432/prod
```

✅ **Good:**
```bash
# .env.example (template only)
DATABASE_URL=postgresql://user:password@localhost:5432/appdb

# Add to .github/workflows with github secrets
env:
  DATABASE_URL: ${{ secrets.DATABASE_URL }}
```

## Database Migrations

### Running Migrations in CI/CD

Add to your deployment workflow:

```yaml
- name: Run database migrations
  env:
    DATABASE_URL: ${{ secrets.DATABASE_URL }}
  run: npm run migrate:up

- name: Verify migration
  run: npm run migrate:status
```

### Migration Scripts Structure

```
migrations/
├── 001_initial_schema.sql
├── 002_add_users_table.sql
└── 003_add_indexes.sql
```

**Run before deployment:**
```bash
# Local
npm run migrate:up

# In production via CI/CD
# Automatically runs before deployment
```

## Monitoring & Alerts

### Health Checks

Implement health endpoint in your app:

```typescript
// src/routes/health.ts
app.get('/health', (req, res) => {
  res.json({
    status: 'ok',
    uptime: process.uptime(),
    timestamp: new Date().toISOString()
  });
});
```

### Kubernetes Probes

In `kubernetes/deployment.yaml`:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 3000
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /health
    port: 3000
  initialDelaySeconds: 5
  periodSeconds: 5
```

### Slack Notifications

Add to workflows:

```yaml
- name: Notify Slack
  if: failure()
  uses: slackapi/slack-github-action@v1
  with:
    webhook-url: ${{ secrets.SLACK_WEBHOOK }}
```

## Deployment Targets

### AWS ECS

Update `deploy-prod.yml`:
```yaml
- name: Deploy to ECS
  run: |
    aws ecs update-service \
      --cluster prod-cluster \
      --service your-app \
      --force-new-deployment
```

### Google Cloud Run

Update `deploy-prod.yml`:
```yaml
- name: Deploy to Cloud Run
  run: |
    gcloud run deploy your-app \
      --image ${{ env.DOCKER_IMAGE }}:${{ github.sha }} \
      --region us-central1
```

### Kubernetes

Update `deploy-prod.yml`:
```yaml
- name: Deploy to K8s
  run: |
    kubectl set image deployment/your-app \
      your-app=${{ env.DOCKER_IMAGE }}:${{ github.sha }}
```

## Troubleshooting Integration

### "Docker build fails"
1. Check `docker/Dockerfile.prod` matches your project structure
2. Verify all dependencies listed in package.json
3. Check `.dockerignore` excludes unnecessary files

### "Workflow doesn't trigger"
1. Verify `.github/workflows/*.yml` files exist
2. Check YAML syntax: `yamllint .github/workflows/*.yml`
3. Review Actions settings in GitHub

### "Secrets not available in CI"
1. Verify secrets added: `gh secret list`
2. Check secret names in workflow files exactly match
3. PR from forks cannot access secrets (security feature)

### "Deployment fails"
1. Check deployment logs in GitHub Actions
2. Verify credentials/tokens in GitHub Secrets
3. Test manual deployment: `docker run your-app:latest`

## Gradual Adoption

If integrating into existing project:

**Week 1:** Copy files, get CI/CD working
**Week 2:** Fix failing tests, update workflows
**Week 3:** Set up staging deployment
**Week 4:** Set up production deployment, monitoring
**Week 5+:** Optimize, add security scans, alerting

## Next Steps

1. ✅ Copy relevant files from DevSecOps-Core
2. ✅ Customize for your tech stack
3. ✅ Test locally with Docker Compose
4. ✅ Configure GitHub secrets
5. ✅ Push and verify CI/CD runs
6. ✅ Deploy to staging environment
7. ✅ Read [DEPLOYMENT.md](../docs/DEPLOYMENT.md) for production
8. ✅ Read [SECURITY.md](../docs/SECURITY.md) for hardening

---

**Your infrastructure is now code-versioned, automated, and ready to scale.** 🚀
