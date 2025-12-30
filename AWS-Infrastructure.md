# AWS Infrastructure Guide

Complete guide for deploying THEO AI Assistant on AWS using CloudFormation.

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Detailed Component Guide](#detailed-component-guide)
- [Deployment Instructions](#deployment-instructions)
- [Cost Estimation](#cost-estimation)
- [Monitoring and Maintenance](#monitoring-and-maintenance)
- [Troubleshooting](#troubleshooting)
- [Disaster Recovery](#disaster-recovery)

---

## Architecture Overview

THEO's AWS infrastructure uses a modern, scalable, and cost-effective architecture.

**📊 Detailed Architecture Diagram:** See [[Architecture Diagram]] for a comprehensive component breakdown with security groups, IAM roles, data flows, and network topology.

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        Route 53 (DNS)                       │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                  CloudFront (CDN)                           │
│  - HTTPS Termination                                        │
│  - Global Edge Caching                                      │
│  - DDoS Protection                                          │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│         Application Load Balancer (ALB)                     │
│  - Path-based routing (/api/* → Backend)                   │
│  - Health checks                                            │
│  - SSL/TLS termination                                      │
└──────────────┬─────────────────────┬────────────────────────┘
               │                     │
       ┌───────▼────────┐    ┌──────▼──────────┐
       │  ECS Fargate   │    │  ECS Fargate    │
       │   Frontend     │    │    Backend      │
       │   Container    │    │   Container     │
       └────────────────┘    └────┬────────────┘
                                  │
                     ┌────────────┴────────────┐
                     │                         │
              ┌──────▼───────┐        ┌───────▼────────┐
              │  EFS Storage │        │  S3 Backups    │
              │  (Database)  │        │  (Snapshots)   │
              └──────────────┘        └────────────────┘
```

### Key Components

1. **CloudFront** - Global CDN for low-latency access
2. **Application Load Balancer** - Routes traffic between frontend and backend
3. **ECS Fargate** - Serverless container orchestration (no EC2 instances to manage)
4. **EFS** - Persistent file storage for SQLite database
5. **S3** - Database backup storage with lifecycle policies
6. **CloudWatch** - Logs and monitoring
7. **AWS Backup** - Automated EFS snapshots

---

## Prerequisites

### 1. AWS Account Setup

- AWS Account with appropriate permissions
- AWS CLI installed and configured
- Region selected (recommend `us-east-1` or `eu-west-2`)

### 2. Domain and SSL Certificates

You need **two** ACM certificates:

**Certificate 1: CloudFront (us-east-1)**
```bash
# CloudFront requires certificates in us-east-1
aws acm request-certificate \
  --domain-name "app.yourdomain.com" \
  --validation-method DNS \
  --region us-east-1
```

**Certificate 2: ALB (Deployment Region)**
```bash
# ALB certificate in your deployment region (e.g., eu-west-2)
aws acm request-certificate \
  --domain-name "app.yourdomain.com" \
  --validation-method DNS \
  --region eu-west-2
```

Validate both certificates via DNS (add CNAME records provided by ACM).

### 3. VPC and Networking

Requires:
- VPC with at least **3 subnets** in different Availability Zones
- Subnets must have internet gateway access (or NAT gateway for private subnets)
- Default VPC works fine for testing

Get your VPC and Subnet IDs:
```bash
# List VPCs
aws ec2 describe-vpcs --query 'Vpcs[*].[VpcId,Tags[?Key==`Name`].Value|[0]]' --output table

# List Subnets (get at least 3 in different AZs)
aws ec2 describe-subnets --filters "Name=vpc-id,Values=vpc-XXXXXXXX" \
  --query 'Subnets[*].[SubnetId,AvailabilityZone,CidrBlock]' --output table
```

### 4. Docker Images

THEO uses GitHub Container Registry (GHCR) for Docker images:

**Current Images:**
- Backend: `ghcr.io/dannxevans/theo-backend:latest`
- Frontend: `ghcr.io/dannxevans/theo-frontend:latest`

These are public images. For production, consider:
1. Using specific version tags instead of `latest`
2. Creating private ECR repositories
3. Implementing image scanning

### 5. Microsoft 365 Integration (Optional)

If using M365 features, obtain:
- `M365_CLIENT_ID` - Azure AD Application Client ID
- `M365_TENANT_ID` - Azure AD Tenant ID

See [M365 Integration Guide](M365_INTEGRATION.md) for setup.

---

## Quick Start

### 1. Download the CloudFormation Template

The cleaned-up template is available in the wiki: [[CloudFormation Template]]

You can also download it directly:
```bash
# Download from wiki
curl -o cloudformation-theo.yaml https://raw.githubusercontent.com/wiki/dannxevans/theo/CloudFormation-Template.yaml
```

### 2. Create a Parameters File

Create `parameters.json`:

```json
[
  {
    "ParameterKey": "EnvironmentName",
    "ParameterValue": "prod"
  },
  {
    "ParameterKey": "DomainName",
    "ParameterValue": "app.yourdomain.com"
  },
  {
    "ParameterKey": "CertificateArnCloudFront",
    "ParameterValue": "arn:aws:acm:us-east-1:XXXXXXXXXXXX:certificate/XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
  },
  {
    "ParameterKey": "CertificateArnALB",
    "ParameterValue": "arn:aws:acm:eu-west-2:XXXXXXXXXXXX:certificate/XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX"
  },
  {
    "ParameterKey": "VpcId",
    "ParameterValue": "vpc-XXXXXXXXXXXXXXXX"
  },
  {
    "ParameterKey": "SubnetIds",
    "ParameterValue": "subnet-AAAA,subnet-BBBB,subnet-CCCC"
  },
  {
    "ParameterKey": "M365ClientId",
    "ParameterValue": "your-client-id-or-empty"
  },
  {
    "ParameterKey": "M365TenantId",
    "ParameterValue": "your-tenant-id-or-empty"
  },
  {
    "ParameterKey": "TaskCpu",
    "ParameterValue": "512"
  },
  {
    "ParameterKey": "TaskMemory",
    "ParameterValue": "1024"
  }
]
```

### 3. Deploy the Stack

```bash
# Validate template
aws cloudformation validate-template \
  --template-body file://cloudformation-theo.yaml

# Create stack
aws cloudformation create-stack \
  --stack-name theo-prod \
  --template-body file://cloudformation-theo.yaml \
  --parameters file://parameters.json \
  --capabilities CAPABILITY_NAMED_IAM \
  --region eu-west-2

# Monitor deployment (takes 10-15 minutes)
aws cloudformation describe-stacks \
  --stack-name theo-prod \
  --region eu-west-2 \
  --query 'Stacks[0].StackStatus'

# Watch events
aws cloudformation describe-stack-events \
  --stack-name theo-prod \
  --region eu-west-2 \
  --max-items 10
```

### 4. Get Deployment Outputs

```bash
aws cloudformation describe-stacks \
  --stack-name theo-prod \
  --region eu-west-2 \
  --query 'Stacks[0].Outputs'
```

Key outputs:
- `ALBDNSName` - Load balancer DNS for initial testing
- `CloudFrontDomain` - CloudFront distribution domain
- `CloudFrontDistributionId` - For cache invalidation
- `S3BackupBucket` - Database backup bucket name
- `EFSFileSystemId` - Persistent storage filesystem ID

### 5. Configure DNS

Point your domain to CloudFront:

```
Type: CNAME
Name: app.yourdomain.com
Value: <CloudFrontDomain from outputs>
TTL: 300
```

Or use Route53:
```bash
# Create alias record to CloudFront
aws route53 change-resource-record-sets \
  --hosted-zone-id ZXXXXXXXXXXXXX \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "app.yourdomain.com",
        "Type": "A",
        "AliasTarget": {
          "HostedZoneId": "Z2FDTNDATAQYW2",
          "DNSName": "<CloudFrontDomain>",
          "EvaluateTargetHealth": false
        }
      }
    }]
  }'
```

### 6. Access THEO

Navigate to `https://app.yourdomain.com`

**Default Credentials:**
- Username: `admin`
- Password: `admin`

**⚠️ CRITICAL: Change the default password immediately!**

---

## Detailed Component Guide

### ECS Fargate

**Why Fargate?**
- No EC2 instances to manage
- Automatic scaling
- Pay only for what you use
- Built-in security and isolation

**Current Configuration:**
- **CPU:** 512 units (0.5 vCPU)
- **Memory:** 1024 MB (1 GB)
- **Launch Type:** FARGATE
- **Platform Version:** LATEST

**Scaling Configuration:**

To enable auto-scaling:
```bash
# Register scalable target
aws application-autoscaling register-scalable-target \
  --service-namespace ecs \
  --resource-id service/prod-theo/prod-theo-backend \
  --scalable-dimension ecs:service:DesiredCount \
  --min-capacity 1 \
  --max-capacity 4

# Create scaling policy (CPU-based)
aws application-autoscaling put-scaling-policy \
  --service-namespace ecs \
  --resource-id service/prod-theo/prod-theo-backend \
  --scalable-dimension ecs:service:DesiredCount \
  --policy-name cpu-scaling \
  --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration '{
    "TargetValue": 70.0,
    "PredefinedMetricSpecification": {
      "PredefinedMetricType": "ECSServiceAverageCPUUtilization"
    },
    "ScaleInCooldown": 300,
    "ScaleOutCooldown": 60
  }'
```

### Application Load Balancer

**Routing Rules:**
1. `/api/*` → Backend Target Group (port 1066)
2. `/*` → Frontend Target Group (port 80)

**Health Checks:**
- Backend: `GET /health` every 30s
- Frontend: `GET /` every 30s
- Healthy threshold: 2 consecutive successes
- Unhealthy threshold: 3 consecutive failures

**Timeout Settings:**
- Idle timeout: 600 seconds (10 minutes)
- Connection draining: 30 seconds

### EFS File System

**Purpose:** Persistent storage for SQLite database across container restarts

**Configuration:**
- **Performance Mode:** General Purpose
- **Throughput Mode:** Elastic (auto-scales)
- **Encryption:** Enabled (AWS managed keys)
- **Backup:** Daily snapshots at 05:00 UTC
- **Retention:** 35 days

**Mount Path:** `/app/backend/data` in backend container

**Important:** EFS is mounted across all availability zones via mount targets

### S3 Backup Bucket

**Purpose:** Database snapshots for disaster recovery

**Configuration:**
- **Encryption:** AES-256
- **Versioning:** Enabled
- **Lifecycle Policy:**
  - Delete backups older than 30 days
  - Delete old versions after 7 days
- **Access:** Private (blocked public access)

**Backup Process:**
Backend service automatically backs up `theo.db` to S3 on startup and periodically.

**Manual Backup:**
```bash
# Download current database from EFS
aws ecs execute-command \
  --cluster prod-theo \
  --task <task-id> \
  --container backend \
  --interactive \
  --command "/bin/sh"

# Inside container:
aws s3 cp /app/backend/data/theo.db s3://theo-database-backups-XXXX/manual-backup-$(date +%Y%m%d).db
```

### CloudFront Distribution

**Cache Behaviors:**
1. **Default (Frontend assets):** Cached, compressed
2. **/api/*:** Not cached, passes all headers

**Security:**
- HTTPS only (redirects HTTP to HTTPS)
- TLS 1.2 minimum
- IPv6 enabled
- Geo-restriction: None (global access)

**Price Class:** 100 (US, Canada, Europe) - change to `PriceClass_All` for global

**Cache Invalidation:**
```bash
# Invalidate all frontend assets after deployment
aws cloudfront create-invalidation \
  --distribution-id <CloudFrontDistributionId> \
  --paths "/*"
```

---

## Deployment Instructions

### Initial Deployment

Follow [Quick Start](#quick-start) above.

### Updating the Stack

```bash
# Update with same parameters
aws cloudformation update-stack \
  --stack-name theo-prod \
  --template-body file://infrastructure/cloudformation-theo.yaml \
  --parameters file://parameters.json \
  --capabilities CAPABILITY_NAMED_IAM \
  --region eu-west-2

# Monitor update
aws cloudformation wait stack-update-complete \
  --stack-name theo-prod \
  --region eu-west-2
```

### Deploying New Container Images

**Option 1: Update Task Definitions (Recommended)**

```bash
# Force new deployment with latest images
aws ecs update-service \
  --cluster prod-theo \
  --service prod-theo-backend \
  --force-new-deployment \
  --region eu-west-2

aws ecs update-service \
  --cluster prod-theo \
  --service prod-theo-frontend \
  --force-new-deployment \
  --region eu-west-2
```

**Option 2: Update Stack with New Image Tags**

Modify parameters.json:
```json
{
  "ParameterKey": "BackendImage",
  "ParameterValue": "ghcr.io/dannxevans/theo-backend:v1.2.0"
}
```

Then update stack as above.

### Blue/Green Deployment

For zero-downtime deployments:

```bash
# Create new task definition revision
aws ecs register-task-definition --cli-input-json file://new-task-def.json

# Update service with new task definition
aws ecs update-service \
  --cluster prod-theo \
  --service prod-theo-backend \
  --task-definition prod-theo-backend:2 \
  --deployment-configuration "maximumPercent=200,minimumHealthyPercent=100"
```

ECS will:
1. Start new tasks with new definition
2. Wait for health checks to pass
3. Drain and stop old tasks
4. Rollback automatically if new tasks fail health checks

---

## Cost Estimation

### Monthly Cost Breakdown (Single Instance, US East)

| Service | Configuration | Monthly Cost (USD) |
|---------|--------------|-------------------|
| **ECS Fargate** | 2 tasks (512 CPU, 1GB RAM, 24/7) | ~$30 |
| **Application Load Balancer** | 1 ALB, minimal traffic | ~$20 |
| **EFS** | 1 GB storage + minimal throughput | ~$1 |
| **S3** | 5 GB backups | ~$0.12 |
| **CloudFront** | 10 GB transfer, 1M requests | ~$1.50 |
| **CloudWatch Logs** | 1 GB logs, 7-day retention | ~$0.50 |
| **AWS Backup** | Daily EFS snapshots (1 GB) | ~$0.50 |
| **Data Transfer** | 10 GB out to internet | ~$0.90 |
| **Total** | | **~$54.52/month** |

### Cost Optimization Tips

1. **Use Fargate Spot** (50-70% cheaper)
   ```yaml
   CapacityProviderStrategy:
     - CapacityProvider: FARGATE_SPOT
       Weight: 4
       Base: 0
     - CapacityProvider: FARGATE
       Weight: 1
       Base: 1  # Keep 1 task on regular Fargate
   ```

2. **Reduce CloudWatch Logs Retention**
   - Default: 7 days
   - Change to 3 days or 1 day: ~$0.25/month savings

3. **Use CloudFront Price Class 100** (already configured)
   - Only serves from US/Canada/Europe edge locations
   - Saves ~30% vs global

4. **Schedule Non-Production Environments**
   - Dev/staging: Stop tasks during nights/weekends
   - Potential savings: 60-70% on non-prod environments

5. **Reserved Capacity** (if running long-term)
   - Fargate doesn't support reservations
   - Consider EC2 launch type with Reserved Instances for 40-60% savings

### Free Tier Benefits

First 12 months AWS Free Tier includes:
- 750 hours/month ALB usage
- 1 GB/month CloudFront data transfer
- 5 GB S3 storage

**Note:** Fargate is **not** included in free tier.

---

## Monitoring and Maintenance

### CloudWatch Dashboards

Create a dashboard:
```bash
aws cloudwatch put-dashboard \
  --dashboard-name THEO-Production \
  --dashboard-body file://dashboard.json
```

**dashboard.json** example:
```json
{
  "widgets": [
    {
      "type": "metric",
      "properties": {
        "metrics": [
          ["AWS/ECS", "CPUUtilization", {"stat": "Average", "label": "Backend CPU"}],
          ["AWS/ECS", "MemoryUtilization", {"stat": "Average", "label": "Backend Memory"}]
        ],
        "period": 300,
        "stat": "Average",
        "region": "eu-west-2",
        "title": "ECS Resource Usage"
      }
    },
    {
      "type": "metric",
      "properties": {
        "metrics": [
          ["AWS/ApplicationELB", "TargetResponseTime", {"stat": "Average"}],
          ["AWS/ApplicationELB", "RequestCount", {"stat": "Sum"}]
        ],
        "period": 300,
        "stat": "Average",
        "region": "eu-west-2",
        "title": "ALB Performance"
      }
    }
  ]
}
```

### CloudWatch Alarms

**High CPU Alarm:**
```bash
aws cloudwatch put-metric-alarm \
  --alarm-name theo-backend-high-cpu \
  --alarm-description "Alert when backend CPU > 80%" \
  --metric-name CPUUtilization \
  --namespace AWS/ECS \
  --statistic Average \
  --period 300 \
  --evaluation-periods 2 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --dimensions Name=ServiceName,Value=prod-theo-backend Name=ClusterName,Value=prod-theo \
  --alarm-actions <SNS-Topic-ARN>
```

**Health Check Failures:**
```bash
aws cloudwatch put-metric-alarm \
  --alarm-name theo-backend-unhealthy \
  --metric-name UnHealthyHostCount \
  --namespace AWS/ApplicationELB \
  --statistic Average \
  --period 60 \
  --evaluation-periods 2 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --dimensions Name=TargetGroup,Value=<target-group-arn> Name=LoadBalancer,Value=<alb-arn> \
  --alarm-actions <SNS-Topic-ARN>
```

### Log Analysis

**View recent backend logs:**
```bash
aws logs tail /ecs/prod-theo-backend --follow --region eu-west-2
```

**Search for errors:**
```bash
aws logs filter-log-events \
  --log-group-name /ecs/prod-theo-backend \
  --filter-pattern "ERROR" \
  --start-time $(date -u -d '1 hour ago' +%s)000 \
  --region eu-west-2
```

**CloudWatch Insights Query:**
```sql
fields @timestamp, @message
| filter @message like /ERROR/
| sort @timestamp desc
| limit 100
```

### Routine Maintenance Tasks

**Weekly:**
- Review CloudWatch metrics for anomalies
- Check ECS service health and task count
- Verify backup completion in S3

**Monthly:**
- Review and analyze cost reports
- Update container images to latest versions
- Review and rotate access keys
- Test disaster recovery process

**Quarterly:**
- Review security group rules
- Update SSL certificates if expiring
- Review IAM policies and remove unused permissions
- Load testing and performance optimization

---

## Troubleshooting

### Service Won't Start

**Symptom:** ECS tasks fail to start or immediately stop

**Check:**
1. Task logs in CloudWatch
   ```bash
   aws logs tail /ecs/prod-theo-backend --since 30m
   ```

2. Task stopped reason
   ```bash
   aws ecs describe-tasks --cluster prod-theo --tasks <task-id> \
     --query 'tasks[0].stoppedReason'
   ```

**Common Causes:**
- Image pull failure (check ECR/GHCR permissions)
- Insufficient memory (tasks OOM killed)
- Health check failures
- EFS mount timeout

**Solution:**
```bash
# Increase memory
aws cloudformation update-stack \
  --stack-name theo-prod \
  --use-previous-template \
  --parameters ParameterKey=TaskMemory,ParameterValue=2048 \
  --capabilities CAPABILITY_NAMED_IAM
```

### Health Checks Failing

**Symptom:** ALB marks targets as unhealthy

**Check:**
```bash
# View target health
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>
```

**Common Causes:**
- Backend not listening on correct port (1066)
- `/health` endpoint not responding
- Security group blocking ALB → ECS communication
- Container startup time > health check grace period

**Solution:**
```bash
# Increase grace period
aws ecs update-service \
  --cluster prod-theo \
  --service prod-theo-backend \
  --health-check-grace-period-seconds 120
```

### Database Connection Issues

**Symptom:** Backend can't access database on EFS

**Check:**
1. EFS mount targets status
   ```bash
   aws efs describe-mount-targets --file-system-id <efs-id>
   ```

2. Security group allows NFS (port 2049)
   ```bash
   aws ec2 describe-security-groups --group-ids <efs-sg-id>
   ```

3. Task has correct mount point
   ```bash
   aws ecs describe-task-definition --task-definition prod-theo-backend \
     --query 'taskDefinition.volumes'
   ```

**Solution:**
- Ensure EFS security group allows inbound TCP 2049 from ECS security group
- Verify EFS mount targets exist in all AZs where tasks run
- Check CloudWatch logs for mount errors

### High Response Times

**Symptom:** Slow application performance

**Check:**
1. ALB response time metric
   ```bash
   aws cloudwatch get-metric-statistics \
     --namespace AWS/ApplicationELB \
     --metric-name TargetResponseTime \
     --dimensions Name=LoadBalancer,Value=<alb-arn> \
     --start-time 2024-01-01T00:00:00Z \
     --end-time 2024-01-01T23:59:59Z \
     --period 300 \
     --statistics Average
   ```

2. ECS CPU/Memory utilization
3. EFS throughput metrics

**Common Causes:**
- Database queries slow (check EFS IOPS)
- CPU/memory constraints
- External API calls (AI providers, M365) timing out
- Cold start after no traffic

**Solution:**
```bash
# Scale up CPU/Memory
aws cloudformation update-stack \
  --stack-name theo-prod \
  --use-previous-template \
  --parameters \
    ParameterKey=TaskCpu,ParameterValue=1024 \
    ParameterKey=TaskMemory,ParameterValue=2048 \
  --capabilities CAPABILITY_NAMED_IAM

# Or increase task count
aws ecs update-service \
  --cluster prod-theo \
  --service prod-theo-backend \
  --desired-count 2
```

### CloudFront Cache Issues

**Symptom:** Stale content being served

**Solution:**
```bash
# Invalidate all cached content
aws cloudfront create-invalidation \
  --distribution-id <distribution-id> \
  --paths "/*"

# Invalidate specific paths
aws cloudfront create-invalidation \
  --distribution-id <distribution-id> \
  --paths "/index.html" "/assets/*"
```

**Note:** First 1,000 invalidation paths per month are free, then $0.005 per path.

### SSL/TLS Certificate Issues

**Symptom:** HTTPS not working or certificate warnings

**Check:**
1. Certificate status
   ```bash
   aws acm describe-certificate --certificate-arn <cert-arn>
   ```

2. Certificate validation
   ```bash
   aws acm describe-certificate --certificate-arn <cert-arn> \
     --query 'Certificate.DomainValidationOptions'
   ```

**Common Causes:**
- Certificate not validated (missing DNS records)
- Wrong region (CloudFront requires us-east-1)
- Domain mismatch

**Solution:**
- Add CNAME records from ACM to your DNS
- Wait 5-10 minutes for validation
- Ensure CloudFront certificate is in us-east-1

---

## Disaster Recovery

### Backup Strategy

THEO implements **two-layer backup**:

1. **EFS Snapshots** (AWS Backup)
   - Daily at 05:00 UTC
   - 35-day retention
   - Point-in-time recovery

2. **S3 Database Copies**
   - Application-level backups
   - 30-day lifecycle policy
   - Versioning enabled

### Recovery Scenarios

#### Scenario 1: Accidental Data Deletion

**Recovery Time Objective (RTO):** 15 minutes
**Recovery Point Objective (RPO):** 1 day (last backup)

**Steps:**
```bash
# 1. Stop backend service to prevent writes
aws ecs update-service \
  --cluster prod-theo \
  --service prod-theo-backend \
  --desired-count 0

# 2. Restore from S3 backup
aws s3 cp s3://theo-database-backups-XXXX/theo/theo.db /tmp/theo.db

# 3. Use ECS Exec to copy to container
aws ecs execute-command \
  --cluster prod-theo \
  --task <stopped-task-id> \
  --container backend \
  --interactive \
  --command "/bin/sh"

# Inside container:
aws s3 cp s3://theo-database-backups-XXXX/theo/theo.db /app/backend/data/theo.db

# 4. Restart service
aws ecs update-service \
  --cluster prod-theo \
  --service prod-theo-backend \
  --desired-count 1
```

#### Scenario 2: EFS Corruption

**RTO:** 30 minutes
**RPO:** 1 day

**Steps:**
```bash
# 1. Restore EFS from AWS Backup
aws backup start-restore-job \
  --recovery-point-arn <recovery-point-arn> \
  --metadata file-system-id=<new-efs-id> \
  --iam-role-arn <backup-role-arn>

# 2. Update task definition with new EFS ID
# Modify cloudformation-theo.yaml or update task definition directly

# 3. Force new deployment
aws ecs update-service \
  --cluster prod-theo \
  --service prod-theo-backend \
  --task-definition <updated-task-def> \
  --force-new-deployment
```

#### Scenario 3: Region Failure

**RTO:** 2-4 hours
**RPO:** 1 day

**Prerequisites:**
- S3 cross-region replication enabled
- CloudFormation template in version control

**Steps:**
```bash
# 1. Deploy stack in new region
aws cloudformation create-stack \
  --stack-name theo-prod-dr \
  --template-body file://cloudformation-theo.yaml \
  --parameters file://parameters-dr.json \
  --capabilities CAPABILITY_NAMED_IAM \
  --region us-west-2

# 2. Copy database from replicated S3 bucket
aws s3 sync s3://theo-database-backups-XXXX-replica/theo/ /tmp/restore/

# 3. Upload to new EFS (via temporary EC2 or ECS task)

# 4. Update DNS to point to new region
# (Route53 health checks can automate this)
```

#### Scenario 4: Complete Infrastructure Loss

**RTO:** 4-6 hours
**RPO:** 1 day

**Prerequisites:**
- Infrastructure as Code (CloudFormation template) in GitHub
- Database backups in S3
- Docker images in GHCR

**Steps:**
1. Verify backups exist: `aws s3 ls s3://theo-database-backups-XXXX/`
2. Deploy fresh stack: `aws cloudformation create-stack...`
3. Restore database from S3
4. Update DNS records
5. Test application functionality
6. Notify users

### Testing Disaster Recovery

**Monthly DR Test:**
```bash
# 1. Create test stack in different region
aws cloudformation create-stack \
  --stack-name theo-dr-test \
  --template-body file://cloudformation-theo.yaml \
  --parameters file://parameters-test.json \
  --region us-west-2

# 2. Restore latest backup
aws s3 cp s3://theo-database-backups-XXXX/theo/theo.db s3://test-bucket/

# 3. Verify application works
curl https://test-alb-dns/health

# 4. Clean up
aws cloudformation delete-stack --stack-name theo-dr-test --region us-west-2
```

### Backup Verification

**Automated Backup Checks:**
```bash
#!/bin/bash
# Check if daily backup exists

BUCKET="theo-database-backups-${AWS_ACCOUNT_ID}"
TODAY=$(date +%Y/%m/%d)
BACKUP_KEY="theo/theo.db"

if aws s3 ls "s3://${BUCKET}/${BACKUP_KEY}" > /dev/null 2>&1; then
  echo "✓ Backup exists"

  # Check backup is recent (within 25 hours)
  LAST_MODIFIED=$(aws s3api head-object --bucket "${BUCKET}" --key "${BACKUP_KEY}" \
    --query 'LastModified' --output text)
  LAST_MODIFIED_EPOCH=$(date -d "${LAST_MODIFIED}" +%s)
  NOW_EPOCH=$(date +%s)
  AGE_HOURS=$(( (NOW_EPOCH - LAST_MODIFIED_EPOCH) / 3600 ))

  if [ $AGE_HOURS -lt 25 ]; then
    echo "✓ Backup is recent (${AGE_HOURS} hours old)"
  else
    echo "✗ Backup is stale (${AGE_HOURS} hours old)"
    exit 1
  fi
else
  echo "✗ Backup not found"
  exit 1
fi
```

---

## Security Best Practices

### Network Security

1. **Use Private Subnets** (Production)
   - Deploy ECS tasks in private subnets
   - Use NAT Gateway for outbound internet access
   - Reduces attack surface

2. **Security Group Hardening**
   ```yaml
   # ECS Security Group - Minimal access
   SecurityGroupIngress:
     - IpProtocol: tcp
       FromPort: 1066
       ToPort: 1066
       SourceSecurityGroupId: !Ref ALBSecurityGroup  # Only ALB
   ```

3. **WAF Rules** (Optional but recommended)
   ```bash
   # Create WAF Web ACL
   aws wafv2 create-web-acl \
     --name theo-waf \
     --scope CLOUDFRONT \
     --default-action Allow={} \
     --rules file://waf-rules.json \
     --region us-east-1
   ```

### IAM Security

1. **Least Privilege**
   - Task role has only S3, SSM, CloudWatch access
   - Execution role has only ECR, logs access

2. **Secrets Management**
   ```bash
   # Store API keys in Secrets Manager
   aws secretsmanager create-secret \
     --name theo/prod/anthropic-api-key \
     --secret-string "sk-ant-..."

   # Update task definition to use secrets
   # (Requires ECS native secrets support)
   ```

3. **Rotate Access Keys**
   ```bash
   # Audit IAM users
   aws iam get-credential-report

   # Rotate keys older than 90 days
   ```

### Application Security

1. **Change Default Password**
   ```bash
   # On first deployment, immediately login and change password
   # Settings → Account → Change Password
   ```

2. **Enable HTTPS Only**
   - Already enforced via CloudFront and ALB config
   - HTTP requests auto-redirect to HTTPS

3. **Rate Limiting** (via WAF)
   ```json
   {
     "Name": "RateLimit",
     "Priority": 1,
     "Statement": {
       "RateBasedStatement": {
         "Limit": 2000,
         "AggregateKeyType": "IP"
       }
     },
     "Action": {
       "Block": {}
     }
   }
   ```

### Compliance

**Data Residency:**
- Choose deployment region based on data residency requirements
- EU customers: Deploy in eu-west-1, eu-west-2, or eu-central-1
- Enable S3 bucket replication only within compliant regions

**Encryption:**
- ✅ EFS: Encrypted at rest (AWS managed keys)
- ✅ S3: Encrypted at rest (AES-256)
- ✅ ALB: TLS 1.2+ in transit
- ✅ CloudFront: TLS 1.2+ in transit

**Logging:**
- ✅ CloudWatch Logs: All container logs
- ✅ ALB Access Logs: Available (enable if needed)
- ✅ CloudFront Logs: Available (enable if needed)
- ✅ CloudTrail: API call auditing (enable if needed)

---

## Additional Resources

### AWS Documentation

- [ECS Fargate](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/AWS_Fargate.html)
- [Application Load Balancer](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/)
- [EFS User Guide](https://docs.aws.amazon.com/efs/latest/ug/)
- [CloudFormation Reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/)

### THEO Documentation

- [Architecture Overview](Architecture.md)
- [M365 Integration](M365_INTEGRATION.md)
- [Database Persistence](../docs/DATABASE_PERSISTENCE.md)
- [ECS Database Setup](../docs/ECS_DATABASE_SETUP.md)

### Tools

- [Former2](https://former2.com/) - Generate CloudFormation from existing resources
- [AWS Cost Calculator](https://calculator.aws/) - Estimate monthly costs
- [CloudFormation Designer](https://console.aws.amazon.com/cloudformation/designer) - Visual template editor

---

## Support and Feedback

**Issues:** [GitHub Issues](https://github.com/dannxevans/theo/issues)

**Documentation Updates:** This wiki is maintained alongside the codebase. For corrections or improvements, submit a pull request.

---

**Last Updated:** December 30, 2025
