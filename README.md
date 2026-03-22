# DevSecOps-Core 🔒

**Enterprise-Grade CI/CD, Docker, and Security Infrastructure Templates**

A comprehensive infrastructure toolkit for deploying production-ready applications with automated testing, containerization, security scanning, and multi-environment deployment workflows.

## What is DevSecOps-Core?

DevSecOps-Core is a **reusable infrastructure-as-code foundation** that provides:

- ✅ **Automated CI/CD Pipelines** - GitHub Actions workflows for testing, building, deploying
- ✅ **Docker & Containerization** - Dockerfile templates, Docker Compose for local development
- ✅ **Multi-Environment Setup** - Dev, staging, production configs ready to use
- ✅ **Security Scanning** - SAST, dependency checks, secret detection
- ✅ **Database Migrations** - Migration runners, rollback strategies
- ✅ **Health Checks & Monitoring** - Readiness/liveness probes, metrics
- ✅ **Secrets Management** - Environment variable templates, vault patterns
- ✅ **Load Testing & Performance** - K6 scripts, performance baselines
- ✅ **Deployment Strategies** - Blue-green, canary, rolling updates
- ✅ **Infrastructure Templates** - Kubernetes YAML, Terraform, Docker Compose

## Quick Start

### 1. Copy DevSecOps to Your Project

```bash
# Copy the entire devsecops-core folder
cp -r devsecops-core/workflows your-project/.github/workflows
cp -r devsecops-core/docker your-project/docker
cp -r devsecops-core/kubernetes your-project/k8s

# Or copy selectively:
cp devsecops-core/docker/Dockerfile.prod your-project/Dockerfile
cp devsecops-core/.env.example your-project/.env.example
```

### 2. Configure Your Environment

```bash
# Copy environment template
cp .env.example .env

# Update with your values
nano .env
```

### 3. Run Locally with Docker Compose

```bash
docker-compose -f docker/docker-compose.dev.yml up --build
```

### 4. Deploy to Production

```bash
# Using GitHub Actions (configured automatically)
git push origin main  # Triggers CI/CD pipeline

# Or manually
docker build -f docker/Dockerfile.prod -t app:latest .
docker push your-registry/app:latest
```

## Directory Structure

```
devsecops-core/
├── workflows/              # GitHub Actions workflows
│   ├── ci.yml             # Build, test, lint
│   ├── security.yml       # SAST, dependency checks
│   ├── deploy-staging.yml # Staging deployment
│   └── deploy-prod.yml    # Production deployment
├── docker/                # Container configuration
│   ├── Dockerfile.dev     # Development image
│   ├── Dockerfile.prod    # Production image (optimized)
│   ├── docker-compose.dev.yml
│   ├── docker-compose.prod.yml
│   └── .dockerignore
├── kubernetes/            # K8s deployment manifests
│   ├── namespace.yaml
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── configmap.yaml
│   └── secrets-template.yaml
├── terraform/             # Infrastructure-as-Code
│   ├── main.tf           # Main resources
│   ├── variables.tf      # Variable definitions
│   ├── outputs.tf        # Output values
│   └── environments/     # Dev/staging/prod configs
├── scripts/              # Utility scripts
│   ├── deploy.sh        # Deployment script
│   ├── health-check.sh  # Health monitoring
│   └── rollback.sh      # Rollback procedure
├── docs/                # Documentation
│   ├── DEPLOYMENT.md    # How to deploy
│   ├── SECURITY.md      # Security practices
│   ├── TROUBLESHOOTING.md
│   └── INFRASTRUCTURE.md
├── examples/            # Real-world examples
│   ├── nodejs-api/     # Node.js + Express setup
│   ├── nextjs-app/     # Next.js full-stack
│   └── python-worker/  # Python background job
├── .env.example        # Environment template
├── .env.schema         # Environment schema validation
├── package.json        # Dependencies
└── README.md
```

## Key Features

### 🚀 CI/CD Automation
- **GitHub Actions workflows** for every stage
- Automatic testing on PR and push
- Scheduled security scans
- Automated releases with semantic versioning
- Matrix testing (Node versions, databases)

### 🐳 Docker Excellence
- **Production-ready images** with multi-stage builds
- **Development convenience** with hot-reload
- **Security hardening** (non-root users, minimal layers)
- **Performance optimized** (small image sizes)

### 🔐 Security First
- SAST scanning (CodeQL)
- Dependency vulnerability checks (Dependabot)
- Secret detection (TruffleHog)
- Container image scanning
- OWASP Top 10 compliance

### 📊 Environment Management
- Templated `.env.example` for all environments
- Schema validation for environment variables
- Secrets management (GitHub Secrets integration)
- Multi-stage deployments (dev → staging → prod)

### 🏥 Health & Monitoring
- Kubernetes liveness/readiness probes
- Health check endpoints
- Metrics collection ready
- Logging structured for ELK/Datadog
- Performance baselines

### 📈 Deployment Strategies
- Blue-green deployments
- Canary releases with traffic splitting
- Rolling updates with health checks
- Automatic rollback on failure
- Zero-downtime updates

## Integration Examples

### Node.js + Express API

```bash
cd examples/nodejs-api
docker-compose -f docker-compose.dev.yml up
# API runs on http://localhost:3000
```

### Next.js Full-Stack

```bash
cd examples/nextjs-app
docker-compose -f docker-compose.dev.yml up
# App runs on http://localhost:3000
```

### Python Background Worker

```bash
cd examples/python-worker
docker-compose -f docker-compose.dev.yml up
# Worker starts processing jobs
```

## Configuration

### Environment Variables

```bash
# .env
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://user:pass@localhost:5432/db
LOG_LEVEL=debug
ENABLE_PROFILING=true
```

### GitHub Secrets Setup

```bash
gh secret set DATABASE_URL --body "postgresql://..."
gh secret set DOCKER_REGISTRY_TOKEN --body "ghcr.io_token"
gh secret set SLACK_WEBHOOK --body "https://hooks.slack.com/..."
```

## Common Tasks

### Deploy Manually

```bash
./scripts/deploy.sh --env prod --version 1.2.3
```

### Check Health

```bash
./scripts/health-check.sh
curl http://localhost:3000/health
```

### Rollback a Deployment

```bash
./scripts/rollback.sh --env prod --version 1.2.2
```

### Run Security Scan Locally

```bash
docker run -v /var/run/docker.sock:/var/run/docker.sock \
  aquasec/trivy image your-app:latest
```

### Load Test

```bash
k6 run load-tests/stress-test.js --vus 100 --duration 1m
```

## Documentation

- **[DEPLOYMENT.md](./docs/DEPLOYMENT.md)** - Step-by-step deployment guide
- **[SECURITY.md](./docs/SECURITY.md)** - Security best practices
- **[INFRASTRUCTURE.md](./docs/INFRASTRUCTURE.md)** - Infrastructure architecture
- **[TROUBLESHOOTING.md](./docs/TROUBLESHOOTING.md)** - Common issues & fixes
- **[GETTING_STARTED.md](./GETTING_STARTED.md)** - Detailed setup guide

## Use Cases

✅ **Microservices** - Deploy multiple services with independent pipelines
✅ **Monorepos** - Monorepo-aware workflows with path filtering
✅ **Multi-cloud** - AWS, GCP, Azure templates included
✅ **Kubernetes** - Production K8s deployment configs
✅ **Serverless** - AWS Lambda, Google Cloud Functions support
✅ **Mobile Backends** - API deployment for mobile apps
✅ **Data Pipelines** - Background job and scheduled task runners

## Best Practices

1. **Never commit secrets** - Use GitHub Secrets always
2. **One image per environment** - Build once, deploy everywhere
3. **Health checks required** - Don't deploy without them
4. **Database migrations first** - Always run migrations before app deploy
5. **Gradual rollouts** - Use canary deployments for new versions
6. **Monitoring mandatory** - Set up alerts before going live
7. **Immutable releases** - Tag releases, never update production tags

## Next Steps

1. ✅ Copy to your project
2. ✅ Read [GETTING_STARTED.md](./GETTING_STARTED.md)
3. ✅ Configure `.env` file
4. ✅ Test locally with Docker Compose
5. ✅ Set up GitHub Secrets
6. ✅ Push to GitHub and watch CI/CD run
7. ✅ Deploy to staging/production

## Support

For questions or issues:
- Check [TROUBLESHOOTING.md](./docs/TROUBLESHOOTING.md)
- Review examples in `examples/` folder
- Read individual workflow YAML files for configuration

---

**Ready for production. Built for scale. Secure by default.** 🚀
