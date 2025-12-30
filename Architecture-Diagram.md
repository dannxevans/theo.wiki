# THEO AWS Architecture Diagram

## Component Overview

This diagram represents THEO's production AWS infrastructure as defined in the [[CloudFormation Template]].

### Architecture Flow

```
Internet Traffic
     │
     ▼
┌────────────────────────────────────────────────┐
│  Route 53 (DNS)                                │
│  app.yourdomain.com → CloudFront               │
└────────────────┬───────────────────────────────┘
                 │
                 ▼
┌────────────────────────────────────────────────┐
│  CloudFront Distribution                       │
│  - Global CDN (Edge Locations)                 │
│  - HTTPS Termination (TLS 1.2+)                │
│  - Certificate: ACM (us-east-1)                │
│  - Cache Behaviors:                            │
│    • /api/* → No cache                         │
│    • /* → Cached (frontend assets)             │
└────────────────┬───────────────────────────────┘
                 │
                 ▼
┌────────────────────────────────────────────────┐
│  Application Load Balancer (ALB)               │
│  - Certificate: ACM (deployment region)        │
│  - Security Group: ALB-SG                      │
│    • Inbound: 80, 443 from 0.0.0.0/0           │
│    • Outbound: All                             │
│  - Listeners:                                  │
│    • HTTP:80 → Redirect to HTTPS               │
│    • HTTPS:443 → Route by path                 │
└──────────┬─────────────────────────┬───────────┘
           │                         │
     /api/*│                         │/*
           │                         │
    ┌──────▼──────┐          ┌──────▼──────┐
    │  Backend TG │          │ Frontend TG │
    │  Port: 1066 │          │  Port: 80   │
    │  Health:    │          │  Health:    │
    │  /health    │          │  /          │
    └──────┬──────┘          └──────┬──────┘
           │                         │
           ▼                         ▼
┌──────────────────────────────────────────────────┐
│  ECS Cluster: {env}-theo                         │
│  Capacity: FARGATE + FARGATE_SPOT                │
│                                                   │
│  ┌─────────────────────┐  ┌─────────────────────┐
│  │  Backend Service    │  │  Frontend Service   │
│  │  ─────────────────  │  │  ──────────────────  │
│  │  Desired: 1         │  │  Desired: 1         │
│  │  CPU: 512           │  │  CPU: 512           │
│  │  Memory: 1024       │  │  Memory: 1024       │
│  │  Port: 1066         │  │  Port: 80           │
│  │  Security: ECS-SG   │  │  Security: ECS-SG   │
│  │                     │  │                     │
│  │  Image:             │  │  Image:             │
│  │  ghcr.io/dannx...   │  │  ghcr.io/dannx...   │
│  │  ...backend:latest  │  │  ...frontend:latest │
│  │                     │  │                     │
│  │  Env Variables:     │  │  Env Variables:     │
│  │  - ENV=prod         │  │  - VITE_API_URL=/api│
│  │  - PORT=1066        │  │  - THEO_BACKEND_... │
│  │  - THEO_S3_BACKUP_  │  │                     │
│  │    BUCKET           │  │                     │
│  │  - M365_CLIENT_ID   │  │                     │
│  │  - M365_TENANT_ID   │  │                     │
│  │                     │  │                     │
│  │  IAM Role:          │  │  IAM Role:          │
│  │  - Task Role        │  │  - Exec Role only   │
│  │    (S3, SSM, CW)    │  │                     │
│  │  - Exec Role        │  │                     │
│  │    (ECR, Logs)      │  │                     │
│  │                     │  │                     │
│  │  Logs:              │  │  Logs:              │
│  │  /ecs/theo-backend  │  │  /ecs/theo-frontend │
│  └─────────┬───────────┘  └─────────────────────┘
│            │                                      │
└────────────┼──────────────────────────────────────┘
             │
             │ EFS Mount
             │ /app/backend/data
             │
             ▼
┌────────────────────────────────────────────────┐
│  EFS File System                               │
│  - Performance: General Purpose                │
│  - Throughput: Elastic                         │
│  - Encryption: AWS Managed Keys                │
│  - Security Group: EFS-SG                      │
│    • Inbound: 2049 from ECS-SG                 │
│  - Mount Targets: 3 (one per AZ)               │
│                                                 │
│  Storage:                                      │
│  └── theo.db (SQLite Database)                 │
└────────────────┬───────────────────────────────┘
                 │
                 │ Backup
                 │
                 ▼
┌────────────────────────────────────────────────┐
│  AWS Backup                                    │
│  - Schedule: Daily @ 05:00 UTC                 │
│  - Retention: 35 days                          │
│  - Vault: {env}-theo-efs-backup-vault          │
└────────────────────────────────────────────────┘

Backend also backs up to:

┌────────────────────────────────────────────────┐
│  S3 Bucket: theo-database-backups-{account}    │
│  - Encryption: AES-256                         │
│  - Versioning: Enabled                         │
│  - Lifecycle:                                  │
│    • Delete after 30 days                      │
│    • Old versions: 7 days                      │
│  - Access: Private                             │
│                                                 │
│  Objects:                                      │
│  └── theo/theo.db (Application backup)         │
└────────────────────────────────────────────────┘

┌────────────────────────────────────────────────┐
│  CloudWatch Logs                               │
│  - /ecs/{env}-theo-backend (7-day retention)   │
│  - /ecs/{env}-theo-frontend (7-day retention)  │
└────────────────────────────────────────────────┘
```

## Security Groups

### ALB Security Group
```
Inbound:
  - Port 80 (HTTP) from 0.0.0.0/0
  - Port 443 (HTTPS) from 0.0.0.0/0

Outbound:
  - All traffic
```

### ECS Security Group
```
Inbound:
  - Port 1066 from ALB-SG (Backend)
  - Port 80 from ALB-SG (Frontend)

Outbound:
  - All traffic (for internet access to AI APIs, etc.)
```

### EFS Security Group
```
Inbound:
  - Port 2049 (NFS) from ECS-SG

Outbound:
  - All traffic
```

## IAM Roles

### ECS Task Execution Role
**Purpose:** Pull container images and write logs

**Policies:**
- AmazonECSTaskExecutionRolePolicy (AWS managed)

**Permissions:**
- `ecr:GetAuthorizationToken`
- `ecr:BatchCheckLayerAvailability`
- `ecr:GetDownloadUrlForLayer`
- `ecr:BatchGetImage`
- `logs:CreateLogStream`
- `logs:PutLogEvents`

### ECS Task Role (Backend Only)
**Purpose:** Application runtime permissions

**Policies:**
- AmazonSSMManagedInstanceCore (AWS managed)
- CloudWatchLogsFullAccess (AWS managed)
- Custom S3 Backup Policy

**Permissions:**
- `s3:GetObject` on backup bucket
- `s3:PutObject` on backup bucket
- `s3:ListBucket` on backup bucket
- `ssm:*` for ECS Exec
- `logs:*` for application logging

## Network Topology

```
VPC: {your-vpc-id}
│
├── Subnet 1 (AZ-a)
│   ├── ECS Task (Backend or Frontend)
│   ├── EFS Mount Target
│   └── ALB Endpoint
│
├── Subnet 2 (AZ-b)
│   ├── ECS Task (Backend or Frontend)
│   ├── EFS Mount Target
│   └── ALB Endpoint
│
└── Subnet 3 (AZ-c)
    ├── ECS Task (Backend or Frontend)
    ├── EFS Mount Target
    └── ALB Endpoint
```

**Note:** All subnets must be public (with Internet Gateway) or private with NAT Gateway for container image pulls and external API calls.

## Data Flow

### 1. User Request Flow
```
User Browser
  → CloudFront (HTTPS)
    → ALB (HTTPS)
      → Target Group (Backend or Frontend)
        → ECS Task
          → Response back through chain
```

### 2. Database Operations
```
Backend Container
  → Read/Write /app/backend/data/theo.db
    → EFS (NFS mount)
      → Persistent storage across restarts
```

### 3. Backup Flow
```
Backend Startup
  → Check S3 for latest backup
    → Restore if exists and newer
      → Continue with local EFS database

Backend Periodic (or shutdown)
  → Upload current database to S3
    → theo-database-backups/theo/theo.db

AWS Backup (Daily @ 05:00 UTC)
  → Snapshot entire EFS filesystem
    → Store in Backup Vault
      → Retain for 35 days
```

## Scaling Configuration

### Current (Default)
- Backend: 1 task
- Frontend: 1 task
- Total cost: ~$30/month for compute

### Recommended Production
- Backend: 2-3 tasks with auto-scaling
- Frontend: 2 tasks
- Auto-scaling targets:
  - CPU: 70%
  - Memory: 80%
  - Request count: 1000/minute
- Estimated cost: ~$60-90/month

### High Availability
- Backend: 3+ tasks across all AZs
- Frontend: 3+ tasks across all AZs
- Health checks: 2 success / 3 fail threshold
- Graceful draining: 30 seconds
- Estimated cost: ~$180+/month

## Resource Naming Convention

All resources follow the pattern: `{EnvironmentName}-theo-{ResourceType}`

Examples:
- Cluster: `prod-theo`
- Backend Service: `prod-theo-backend`
- Frontend Service: `prod-theo-frontend`
- ALB: `prod-theo-alb`
- Target Groups: `prod-theo-backend-tg`, `prod-theo-frontend-tg`
- Security Groups: `prod-theo-alb-sg`, `prod-theo-ecs-sg`, `prod-theo-efs-sg`
- Log Groups: `/ecs/prod-theo-backend`, `/ecs/prod-theo-frontend`

## Cost Breakdown by Component

| Component | Monthly Cost (USD) |
|-----------|-------------------|
| ECS Fargate (2 tasks, 0.5 vCPU, 1 GB each) | $30.00 |
| Application Load Balancer | $20.00 |
| EFS (1 GB storage) | $0.30 |
| S3 (5 GB backups) | $0.12 |
| CloudFront (10 GB, 1M requests) | $1.50 |
| CloudWatch Logs (1 GB, 7 days) | $0.50 |
| AWS Backup (EFS snapshots) | $0.50 |
| Data Transfer (10 GB out) | $0.90 |
| **Total** | **~$53.82** |

## High Availability Features

1. **Multi-AZ Deployment**
   - ECS tasks distributed across 3 availability zones
   - EFS accessible from all AZs via mount targets
   - ALB endpoints in each AZ

2. **Health Checks**
   - ALB checks backend `/health` every 30s
   - ALB checks frontend `/` every 30s
   - Unhealthy tasks automatically replaced

3. **Automatic Failover**
   - If task fails, ECS launches replacement
   - ALB removes unhealthy targets from rotation
   - Zero downtime with rolling deployments

4. **Data Durability**
   - EFS: 99.999999999% (11 nines) durability
   - S3: 99.999999999% (11 nines) durability
   - Daily EFS snapshots to AWS Backup
   - S3 versioning enabled

5. **Disaster Recovery**
   - RTO: 15-30 minutes (restore from backup)
   - RPO: 24 hours (daily backups)
   - Cross-region capable (S3 replication)

## Monitoring Points

### Application Metrics
- Backend response time (ALB → Backend TG)
- Frontend response time (ALB → Frontend TG)
- Request count per minute
- HTTP status codes (2xx, 4xx, 5xx)

### Infrastructure Metrics
- ECS CPU utilization
- ECS memory utilization
- Task count (desired vs running)
- ALB target health
- EFS throughput
- EFS IOPS

### Cost Metrics
- Fargate task hours
- EFS storage size
- S3 storage size
- CloudFront data transfer
- Log storage size

## Deployment Process

1. **Initial Deploy**
   ```bash
   aws cloudformation create-stack \
     --stack-name prod-theo \
     --template-body file://cloudformation-theo.yaml \
     --parameters file://parameters.json \
     --capabilities CAPABILITY_NAMED_IAM
   ```

2. **Update Stack**
   ```bash
   aws cloudformation update-stack \
     --stack-name prod-theo \
     --template-body file://cloudformation-theo.yaml \
     --parameters file://parameters.json \
     --capabilities CAPABILITY_NAMED_IAM
   ```

3. **Update Container Images**
   ```bash
   aws ecs update-service \
     --cluster prod-theo \
     --service prod-theo-backend \
     --force-new-deployment
   ```

4. **Rollback**
   ```bash
   aws cloudformation cancel-update-stack --stack-name prod-theo
   # OR
   aws ecs update-service \
     --cluster prod-theo \
     --service prod-theo-backend \
     --task-definition prod-theo-backend:3  # Previous version
   ```

---

**See Also:**
- [[AWS Infrastructure]] - Complete deployment guide
- [[CloudFormation Template]] - Production template
- [[Infrastructure Files]] - File descriptions and usage

**Last Updated:** December 30, 2025
