# Deployment Guide - DevSecOps-Core

## Overview

This guide covers deploying applications using DevSecOps-Core infrastructure.

## Deployment Strategies

### 1. Blue-Green Deployment

**Why**: Zero-downtime updates, instant rollback capability

**How it works**:
```
Blue (current) → Traffic
Green (new) → Staged

1. Deploy to Green
2. Run health checks & smoke tests
3. Switch traffic to Green
4. Keep Blue as rollback target
```

**File**: `.github/workflows/deploy-prod.yml`

### 2. Canary Deployment

**Why**: Gradual rollout, monitor before full release

**How it works**:
```
10% traffic → New version (canary)
90% traffic → Current version

Monitor metrics for 30 minutes
If metrics good: 100% to new version
If metrics bad: rollback
```

### 3. Rolling Update

**Why**: Kubernetes native, gradual instance replacement

**How it works**:
```
maxSurge: 1
maxUnavailable: 0

Always maintain full capacity while updating
```

## Pre-Deployment Checklist

- [ ] All tests passing
- [ ] Security scans completed
- [ ] Database migrations tested
- [ ] Rollback procedure documented
- [ ] Monitoring alerts configured
- [ ] Team notified
- [ ] Maintenance window scheduled (if needed)

## Step-by-Step Deployment

### Local Testing

```bash
# Test with Docker Compose
docker-compose -f docker/docker-compose.prod.yml up --build

# Run smoke tests
curl http://localhost:3000/health
```

### Staging Deployment

```bash
# Automatically deployed from develop branch
git push origin develop

# Verify in GitHub Actions
# Wait for deploy-staging.yml workflow to complete

# Test staging
curl https://staging.app.com/health
```

### Production Deployment

```bash
# Create release
git tag v1.2.3
git push origin v1.2.3

# Automatically triggered deploy-prod.yml workflow
# Monitor in GitHub Actions

# Verify production
curl https://app.com/health
```

## Monitoring Deployment

### GitHub Actions

1. Go to Actions tab
2. Click workflow run
3. Review logs for each step

### Kubernetes

```bash
# Watch deployment progress
kubectl rollout status deployment/app -n production --timeout=10m

# Check pod status
kubectl get pods -n production -w

# View logs
kubectl logs -f deployment/app -n production

# Check events
kubectl describe deployment app -n production
```

### Health Checks

```bash
# Application health
curl https://app.com/health

# Detailed health
curl https://app.com/health/detailed

# Database health
curl https://app.com/health/db

# Cache health
curl https://app.com/health/cache
```

## Rollback Procedures

### Automatic Rollback

The deploy-prod.yml workflow automatically rolls back if:
- Health checks fail
- Smoke tests fail
- Deployment timeout

### Manual Rollback

```bash
# Kubernetes rollback
kubectl rollout undo deployment/app -n production

# Or specific revision
kubectl rollout history deployment/app -n production
kubectl rollout undo deployment/app -n production --to-revision=2

# Verify rollback
kubectl rollout status deployment/app -n production
```

### Database Rollback

```bash
# Rollback migrations
npm run migrate:down

# Or specific steps back
npm run migrate:down -- --steps=2
```

## Troubleshooting

### Deployment stuck

```bash
# Check pod status
kubectl describe pod <pod-name> -n production

# Check events
kubectl get events -n production --sort-by='.lastTimestamp'

# Check logs
kubectl logs <pod-name> -n production
```

### Health checks failing

```bash
# Debug health endpoint
kubectl exec -it <pod-name> -n production -- curl http://localhost:3000/health

# Check environment variables
kubectl exec <pod-name> -n production -- env | grep DATABASE
```

### Database connection issues

```bash
# Verify DATABASE_URL
kubectl get secret app-secrets -n production -o jsonpath='{.data.database-url}' | base64 -d

# Test connection from pod
kubectl exec -it <pod-name> -n production -- psql $DATABASE_URL -c "SELECT 1"
```

## Performance Optimization

### Database
- Enable query logging
- Monitor slow queries
- Create indexes on frequently queried columns
- Use connection pooling

### Application
- Enable caching
- Optimize API responses
- Compress payloads
- Monitor memory usage

### Infrastructure
- Right-size pod resources
- Use horizontal pod autoscaling
- Enable pod disruption budgets

## Security Checklist

- [ ] Secrets stored in GitHub Secrets (not in code)
- [ ] TLS/HTTPS enforced
- [ ] Network policies configured
- [ ] Pod security policies enabled
- [ ] Regular security scanning enabled
- [ ] Access logs enabled
- [ ] Secret rotation scheduled

---

For more details, see README.md and SECURITY.md
