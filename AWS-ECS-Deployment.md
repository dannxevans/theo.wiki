# AWS ECS Deployment

Deploy THEO to AWS using Elastic Container Service (ECS) for production hosting.

---

## 🏗️ Architecture

```
CloudFront CDN
      ↓
Application Load Balancer
      ↓
ECS Cluster
├── Frontend Task (Nginx)
└── Backend Task (Flask)
      ↓
S3 Bucket (Database Backups)
```

---

## 📋 Prerequisites

- AWS Account
- AWS CLI installed and configured
- Docker installed locally
- ECR repositories created

---

## 🚀 Quick Deploy

### 1. Create ECR Repositories

```bash
aws ecr create-repository --repository-name theo-backend
aws ecr create-repository --repository-name theo-frontend
```

### 2. Build and Push Images

```bash
# Login to ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  YOUR_ACCOUNT.dkr.ecr.us-east-1.amazonaws.com

# Build and push backend
cd backend
docker build -t theo-backend .
docker tag theo-backend:latest \
  YOUR_ACCOUNT.dkr.ecr.us-east-1.amazonaws.com/theo-backend:latest
docker push YOUR_ACCOUNT.dkr.ecr.us-east-1.amazonaws.com/theo-backend:latest

# Build and push frontend
cd ../frontend
docker build -t theo-frontend .
docker tag theo-frontend:latest \
  YOUR_ACCOUNT.dkr.ecr.us-east-1.amazonaws.com/theo-frontend:latest
docker push YOUR_ACCOUNT.dkr.ecr.us-east-1.amazonaws.com/theo-frontend:latest
```

### 3. Create ECS Cluster

```bash
aws ecs create-cluster --cluster-name theo-cluster
```

### 4. Create Task Definitions

See task definition JSON files in `docs/aws/` directory.

### 5. Create ECS Service

```bash
aws ecs create-service \
  --cluster theo-cluster \
  --service-name theo-service \
  --task-definition theo-task \
  --desired-count 1 \
  --launch-type FARGATE \
  --network-configuration "awsvpcConfiguration={subnets=[subnet-xxx],securityGroups=[sg-xxx],assignPublicIp=ENABLED}"
```

---

## 💾 Database Backup (S3)

### Configure S3

**Create bucket:**
```bash
aws s3 mb s3://theo-backups
```

**Set environment variables:**
```bash
THEO_S3_BACKUP_BUCKET=theo-backups
THEO_S3_BACKUP_KEY=theo/theo.db
```

### Automatic Backups

Backend automatically backs up to S3 every 5 minutes when configured.

**Manual backup:**
```bash
python backend/backup_db.py
```

**Manual restore:**
```bash
python backend/restore_db.py
```

---

## 🔧 Configuration

### Environment Variables

Set in ECS task definition:

```json
{
  "environment": [
    {
      "name": "ENV",
      "value": "prod"
    },
    {
      "name": "DATABASE_URL",
      "value": "sqlite:///data/theo.db"
    },
    {
      "name": "THEO_S3_BACKUP_BUCKET",
      "value": "theo-backups"
    },
    {
      "name": "THEO_S3_BACKUP_KEY",
      "value": "theo/theo.db"
    }
  ]
}
```

### Secrets

Use AWS Secrets Manager for sensitive data:

```json
{
  "secrets": [
    {
      "name": "OPENAI_API_KEY",
      "valueFrom": "arn:aws:secretsmanager:region:account:secret:theo/openai"
    }
  ]
}
```

---

## 📊 Monitoring

### CloudWatch Logs

Logs automatically sent to CloudWatch.

**View logs:**
```bash
aws logs tail /ecs/theo-backend --follow
```

### Metrics

Monitor in CloudWatch:
- CPU utilization
- Memory utilization
- Request count
- Error rate

### Alarms

Create alarms for:
- High CPU usage
- High memory usage
- Task failures
- Health check failures

---

## 🔒 Security

### IAM Roles

**ECS Task Execution Role:**
- Permissions to pull ECR images
- Access to Secrets Manager
- Write to CloudWatch Logs

**ECS Task Role:**
- Read/write to S3 backup bucket
- Access to other AWS services as needed

### Security Groups

**Backend security group:**
- Allow inbound: 1066 from frontend security group
- Allow outbound: All (for API calls)

**Frontend security group:**
- Allow inbound: 80/443 from ALB
- Allow outbound: All

**ALB security group:**
- Allow inbound: 80/443 from 0.0.0.0/0
- Allow outbound: To frontend security group

---

## 🌐 Load Balancer Setup

### Application Load Balancer

**Create ALB:**
```bash
aws elbv2 create-load-balancer \
  --name theo-alb \
  --subnets subnet-xxx subnet-yyy \
  --security-groups sg-xxx
```

**Target groups:**
- Frontend: Port 80
- Backend: Port 1066

**Listener rules:**
- `/api/*` → Backend target group
- `/*` → Frontend target group

---

## 🔄 CI/CD Pipeline

### GitHub Actions

```yaml
name: Deploy to ECS

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v1
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: us-east-1

      - name: Login to ECR
        run: |
          aws ecr get-login-password | docker login --username AWS --password-stdin $ECR_REGISTRY

      - name: Build and push
        run: |
          docker build -t theo-backend backend/
          docker tag theo-backend:latest $ECR_REGISTRY/theo-backend:latest
          docker push $ECR_REGISTRY/theo-backend:latest

      - name: Update ECS service
        run: |
          aws ecs update-service --cluster theo-cluster --service theo-service --force-new-deployment
```

---

## 💰 Cost Optimization

### Right-Sizing

**Fargate tasks:**
- Start small (0.25 vCPU, 0.5 GB RAM)
- Monitor usage
- Scale as needed

### Spot Instances

Use Fargate Spot for 70% cost savings (dev/test environments).

### Auto-Scaling

**CPU-based scaling:**
```bash
aws application-autoscaling register-scalable-target \
  --service-namespace ecs \
  --resource-id service/theo-cluster/theo-service \
  --scalable-dimension ecs:service:DesiredCount \
  --min-capacity 1 \
  --max-capacity 4

aws application-autoscaling put-scaling-policy \
  --policy-name cpu-scaling \
  --service-namespace ecs \
  --resource-id service/theo-cluster/theo-service \
  --scalable-dimension ecs:service:DesiredCount \
  --policy-type TargetTrackingScaling \
  --target-tracking-scaling-policy-configuration file://scaling-policy.json
```

---

## 🐛 Troubleshooting

### Task Won't Start

```bash
# Check task definition
aws ecs describe-task-definition --task-definition theo-task

# Check task logs
aws logs tail /ecs/theo-backend

# Describe failed task
aws ecs describe-tasks --cluster theo-cluster --tasks TASK_ID
```

### Database Issues

```bash
# Check S3 backups exist
aws s3 ls s3://theo-backups/theo/

# Restore from S3
docker exec CONTAINER_ID python restore_db.py
```

### Network Issues

- Verify security groups allow traffic
- Check subnet route tables
- Ensure public IP assigned (or NAT Gateway for private)
- Test connectivity between services

---

## 📖 Related Documentation

- [[Docker Deployment]] - Container setup
- [[Database Backups]] - Backup strategies
- [[Security Best Practices]] - Production security
- [[Troubleshooting]] - Common issues

---

**Last Updated**: December 29, 2025
