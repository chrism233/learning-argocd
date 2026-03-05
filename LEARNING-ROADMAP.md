# Learning Roadmap: ArgoCD - GitOps for Kubernetes

## Your Learning Journey

Master **ArgoCD** - the leading GitOps continuous delivery tool for Kubernetes. Essential for modern deployment workflows.

## What is ArgoCD?

**ArgoCD** is a declarative, GitOps continuous delivery tool for Kubernetes. Git repos are the source of truth, ArgoCD syncs K8s state to match.

### Why ArgoCD?
- 🔄 **GitOps**: Git as single source of truth
- 👀 **Visibility**: Web UI for all deployments
- 🔒 **Security**: Pull, not push (safer)
- 🎯 **Declarative**: Desired state, not imperative scripts
- 💼 **Industry Standard**: CNCF graduated project

### ArgoCD vs Alternatives

| Tool | Approach | Complexity |
|------|----------|------------|
| **ArgoCD** | GitOps, Pull-based | Medium |
| **Flux** | GitOps, Pull-based | Medium |
| **Jenkins** | Push-based CI/CD | High |
| **GitHub Actions** | Push-based CI/CD | Low-Medium |
| **Spinnaker** | Multi-cloud CD | Very High |

**Use ArgoCD when**: Kubernetes-native, want GitOps, need visibility

## Prerequisites (Week 0)

- [ ] Kubernetes fundamentals (you have this!)
- [ ] kubectl basics
- [ ] Git knowledge
- [ ] Helm basics helpful
- [ ] Completed Kafka Exercise 02 (to deploy with ArgoCD)

**Time**: 30 minutes
**Cost**: $0

## Phase 1: ArgoCD Fundamentals (Week 1)

### Goal
Deploy applications with ArgoCD using GitOps.

### Exercises
1. **Exercise 01: Installation** ⭐ START HERE
   - Install ArgoCD on k3s
   - Access ArgoCD UI
   - ArgoCD CLI setup
   - Initial configuration
   - **Time**: 2-3 hours

2. **Exercise 02: First Application**
   - Connect Git repository
   - Create Application CRD
   - Auto-sync configuration
   - Manual sync vs auto-sync
   - **Time**: 2-3 hours

3. **Exercise 03: Sync Strategies**
   - Auto-sync policies
   - Self-heal
   - Prune resources
   - Sync waves and hooks
   - **Time**: 2-3 hours

4. **Exercise 04: Deployment Patterns**
   - Raw manifests
   - Helm charts
   - Kustomize
   - Which to use when?
   - **Time**: 3-4 hours

5. **Exercise 05: Multi-Environment Setup**
   - Dev, Staging, Production
   - Overlays with Kustomize
   - Environment-specific values
   - **Time**: 3-4 hours

**Checkpoint**: ✅ Applications deployed via GitOps, multi-env working

**Total Time**: 12-17 hours

## Phase 2: Advanced Features (Week 2)

### Exercises
6. **Exercise 06: App of Apps Pattern**
   - Bootstrap entire infrastructure
   - Manage multiple applications
   - Dependencies between apps
   - **Time**: 3-4 hours

7. **Exercise 07: ApplicationSets**
   - Generate applications from templates
   - Git directory generator
   - Cluster generator
   - Matrix generator
   - **Time**: 4-5 hours

8. **Exercise 08: Health Checks**
   - Resource health status
   - Custom health checks
   - Lua scripts for health
   - **Time**: 2-3 hours

9. **Exercise 09: Sync Hooks**
   - PreSync, Sync, PostSync
   - SyncFail hooks
   - Skip hook on first sync
   - **Time**: 3-4 hours

10. **Exercise 10: Rollback & History**
    - Application history
    - Rollback to previous version
    - Diff between versions
    - **Time**: 2-3 hours

**Checkpoint**: ✅ Advanced patterns, auto-generation, health checks

**Total Time**: 14-19 hours

## Phase 3: Production Setup (Week 3)

### Exercises
11. **Exercise 11: RBAC & Security**
    - ArgoCD Projects
    - Role-based access control
    - SSO integration (OIDC)
    - AppProject restrictions
    - **Time**: 4-5 hours

12. **Exercise 12: Notifications**
    - Slack notifications
    - Email alerts
    - Webhook triggers
    - Notification triggers (sync success/fail)
    - **Time**: 3-4 hours

13. **Exercise 13: High Availability**
    - Multiple replicas
    - Redis for HA
    - Horizontal scaling
    - Disaster recovery
    - **Time**: 4-5 hours

14. **Exercise 14: Secrets Management**
    - Sealed Secrets
    - External Secrets Operator
    - ArgoCD Vault Plugin
    - Never commit secrets to Git!
    - **Time**: 4-5 hours
    - **Integration**: Vault path!

15. **Exercise 15: Monitoring & Observability**
    - Prometheus metrics
    - Grafana dashboard
    - Application metrics
    - ArgoCD performance
    - **Time**: 3-4 hours
    - **Integration**: Observability path!

**Checkpoint**: ✅ Production-ready, secured, monitored

**Total Time**: 18-23 hours

## Phase 4: CI/CD Integration (Week 4)

### Exercises
16. **Exercise 16: GitHub Actions + ArgoCD**
    - Build image in GitHub Actions
    - Update image tag in Git
    - ArgoCD auto-syncs
    - Complete CI/CD flow
    - **Time**: 4-5 hours
    - **Integration**: CI/CD path!

17. **Exercise 17: Image Updater**
    - ArgoCD Image Updater
    - Automatic image tag updates
    - Semantic versioning
    - **Time**: 3-4 hours

18. **Exercise 18: Progressive Delivery**
    - Canary with Argo Rollouts
    - Blue/green deployments
    - Traffic splitting
    - Automated rollback
    - **Time**: 5-6 hours

19. **Exercise 19: Argo Rollouts** ⭐ ADVANCED
    - Install Argo Rollouts
    - Rollout CRD
    - Analysis templates
    - Integration with Prometheus
    - **Time**: 5-6 hours

20. **Exercise 20: Multi-Cluster**
    - Manage multiple K8s clusters
    - Cluster secrets
    - Cluster generator
    - Hub-spoke model
    - **Time**: 4-5 hours

**Checkpoint**: ✅ Full CI/CD pipeline, progressive delivery

**Total Time**: 21-26 hours

## Phase 5: Advanced Patterns (Week 5)

### Exercises
21. **Exercise 21: Monorepo Management**
    - Multiple apps in one repo
    - Path-based application creation
    - ApplicationSet generators
    - **Time**: 3-4 hours

22. **Exercise 22: Custom Tools**
    - Custom config management plugins
    - Helm with custom values
    - Kustomize with plugins
    - **Time**: 4-5 hours

23. **Exercise 23: Disaster Recovery**
    - Backup ArgoCD config
    - Export applications
    - Restore procedures
    - GitOps disaster recovery
    - **Time**: 3-4 hours

24. **Exercise 24: Resource Hooks**
    - Custom resource hooks
    - Job-based deployments
    - Database migrations in hooks
    - **Time**: 3-4 hours

25. **Exercise 25: Performance Optimization**
    - Large application handling
    - Application sharding
    - Cache optimization
    - API server load
    - **Time**: 3-4 hours

**Checkpoint**: ✅ Complex patterns mastered

**Total Time**: 16-21 hours

## Phase 6: Complete Project (Week 6-7)

### Project: Complete GitOps Platform

**Deploy Everything with ArgoCD**:
1. **Bootstrap ArgoCD itself** (App of Apps)
2. **Kafka cluster** (Strimzi operator)
3. **ClickHouse** (StatefulSet)
4. **MongoDB** (Operator)
5. **Observability stack** (Prometheus, Grafana)
6. **Applications** (Your Kafka exercises!)

**Features**:
- Multi-environment (dev, staging, prod)
- Sealed Secrets for credentials
- Progressive delivery with Rollouts
- Automated image updates
- Full monitoring
- CI/CD pipeline (GitHub Actions → ArgoCD)

**Deliverables**:
- Git repository with all manifests
- ArgoCD configuration
- Documentation (runbooks)
- Disaster recovery plan

**Time**: 25-35 hours

**Total Time**: 25-35 hours

## Complete Learning Time

| Phase | Hours | Weeks |
|-------|-------|-------|
| Phase 1: Fundamentals | 12-17 | 1 |
| Phase 2: Advanced | 14-19 | 1 |
| Phase 3: Production | 18-23 | 1 |
| Phase 4: CI/CD | 21-26 | 1 |
| Phase 5: Patterns | 16-21 | 1 |
| Phase 6: Project | 25-35 | 2 |
| **Total** | **106-141** | **7** |

## GitOps Principles

### Core Tenets
1. **Declarative**: Entire system state in Git
2. **Versioned**: Git history tracks all changes
3. **Immutable**: Never modify running state directly
4. **Continuous Reconciliation**: ArgoCD constantly syncs

### Benefits
✅ **Audit Trail**: Every change in Git history  
✅ **Rollback**: Git revert = instant rollback  
✅ **Security**: Pull-based, no cluster credentials in CI  
✅ **Collaboration**: Code review for infrastructure  
✅ **Disaster Recovery**: Git repo = full backup  

## ArgoCD Architecture

```
Git Repository (Source of Truth)
        ↓
ArgoCD Server (discovers changes)
        ↓
Application Controller (syncs state)
        ↓
Kubernetes Cluster (target state)
```

## Integration with Other Paths

### Kafka
- Deploy Strimzi operator with ArgoCD
- Deploy Kafka clusters declaratively
- Manage Kafka topics as CRDs
- **Exercise**: GitOps your Kafka exercises!

### CI/CD
- ArgoCD handles CD (deployment)
- GitHub Actions handles CI (build, test)
- Image Updater bridges them
- **Best Practice**: CI builds, ArgoCD deploys

### Helm + K8s
- ArgoCD manages Helm releases
- Values per environment
- Helm diff before sync
- **Integration**: Deploy Helm charts via ArgoCD

### Observability
- ArgoCD metrics in Prometheus
- Grafana dashboard for ArgoCD
- Application health monitoring
- **Integration**: Full stack observability

## Common Patterns

### 1. **App of Apps**
Bootstrap pattern - one ArgoCD app manages all others.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: bootstrap
spec:
  source:
    path: argocd-apps/
  destination:
    server: https://kubernetes.default.svc
```

### 2. **Environment Overlays**
```
├── base/           # Common manifests
├── overlays/
│   ├── dev/        # Dev-specific
│   ├── staging/
│   └── production/
```

### 3. **Sealed Secrets**
Encrypt secrets, commit to Git, ArgoCD decrypts in-cluster.

### 4. **Progressive Delivery**
Argo Rollouts for canary/blue-green with automated rollback.

## Common Mistakes to Avoid

### ❌ Don't
1. Push directly to cluster (breaks GitOps!)
2. Auto-sync without prune (orphaned resources)
3. Store secrets unencrypted in Git
4. Use root Application for everything
5. Ignore sync status
6. Forget to version control ArgoCD config itself

### ✅ Do
1. All changes through Git (PRs)
2. Use Projects for multi-tenancy
3. Sealed Secrets or External Secrets
4. Use ApplicationSets for scale
5. Monitor sync health
6. Bootstrap ArgoCD with itself (App of Apps)

## ArgoCD vs Flux

Both excellent GitOps tools:

| Feature | ArgoCD | Flux |
|---------|--------|------|
| **UI** | Beautiful web UI ✅ | CLI-focused |
| **Multi-Source** | Yes ✅ | Limited |
| **Rollouts** | Argo Rollouts ✅ | Flagger |
| **Maturity** | CNCF Graduated ✅ | CNCF Graduated ✅ |
| **Community** | Large ✅ | Growing |

**Recommendation**: Start with ArgoCD (better UI, easier learning)

## Resources

### Official Documentation
- **ArgoCD Docs**: argo-cd.readthedocs.io
- **Argo Rollouts**: argoproj.github.io/rollouts
- **CNCF ArgoCD**: cncf.io/projects/argo

### Learning
- **Codefresh ArgoCD Tutorial** (free, excellent!)
- **ArgoCD in Practice** (Red Hat)
- **Udemy**: ArgoCD courses

### Books
- **"GitOps and Kubernetes"** by Jesse Suen
- **"GitOps Cookbook"** by O'Reilly

### Videos
- **CNCF ArgoCD Webinars**
- **KubeCon talks on GitOps**

## Success Metrics

You've mastered ArgoCD when:

✅ All deployments through Git (no kubectl apply!)  
✅ Multi-environment setup working  
✅ Can bootstrap entire infrastructure  
✅ Progressive delivery implemented  
✅ Team using GitOps workflow  
✅ Understand App of Apps pattern  
✅ Secrets managed securely  
✅ Production-ready setup on K8s  

## You've Got This! 🚀

ArgoCD transforms how you deploy to Kubernetes. Once you experience GitOps, you won't want to go back!

**Your Advantages**:
- ✅ You know Kubernetes (pods, services, deployments)
- ✅ You understand Git workflows
- ✅ You've deployed Kafka (now make it GitOps!)

**Next Steps**:
1. Install ArgoCD on your k3s cluster
2. Deploy one of your Kafka exercises via ArgoCD
3. Make a change in Git, watch it auto-sync
4. Experience the magic of GitOps! ✨

**Start with Phase 1, and you'll have production GitOps in 7 weeks!** 🔄🎯
