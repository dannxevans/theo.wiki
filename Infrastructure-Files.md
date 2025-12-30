# THEO Infrastructure Files

This wiki section contains infrastructure-as-code templates and documentation for deploying THEO to AWS.

## Files

### [[CloudFormation Template]]
**Complete AWS CloudFormation template** for deploying THEO's production infrastructure.

Download: [[CloudFormation-Template.yaml]]

**What it creates:**
- ECS Fargate cluster and services (backend + frontend)
- Application Load Balancer with path-based routing
- EFS file system for persistent database storage
- S3 bucket for database backups
- CloudFront distribution for global CDN
- IAM roles and security groups
- CloudWatch log groups
- AWS Backup for EFS snapshots

**Deployment:**
```bash
aws cloudformation create-stack \
  --stack-name theo-prod \
  --template-body file://cloudformation-theo.yaml \
  --parameters file://parameters.json \
  --capabilities CAPABILITY_NAMED_IAM \
  --region eu-west-2
```

See the [AWS Infrastructure Wiki](https://github.com/dannxevans/theo/wiki/AWS-Infrastructure) for complete deployment guide.

### [[Architecture Diagram]]
**Detailed architecture documentation** with:
- Complete component diagram
- Security group configurations
- IAM role permissions
- Data flow diagrams
- Network topology
- Scaling configurations
- Cost breakdown by component

### Former2 Export (Reference Only)
**Original Former2 export** - Generated from existing AWS infrastructure.

The original Former2 export has been cleaned and converted into the production-ready [[CloudFormation Template]].

**Differences between Former2 export and production template:**

| Former2 Export | Production Template |
|----------------|---------------------|
| 1,619 lines | 744 lines (54% reduction) |
| Hardcoded values | Parameterized |
| Embedded JSON | Clean YAML |
| Includes test resources | Production-only resources |
| 89 log streams | Auto-created by ECS |
| Hardcoded IPs/ENIs | Dynamic references |
| No documentation | Fully documented |
| Not reusable | Deploy anywhere |

**What was removed from Former2 export:**
- ❌ Former2 IAM user and access keys (security risk)
- ❌ 89 individual CloudWatch log streams (auto-created)
- ❌ Hardcoded network interfaces
- ❌ Test/development resources
- ❌ Unused ElastiCache configurations
- ❌ XRay and Cost Explorer setup
- ❌ Redundant IAM policies

**What was improved:**
- ✅ Parameters for all environment-specific values
- ✅ Proper YAML formatting (no embedded JSON)
- ✅ Dynamic ARN/ID references using CloudFormation functions
- ✅ Comprehensive outputs for easy reference
- ✅ Comments and documentation
- ✅ Best practices for security groups
- ✅ Lifecycle policies for cost optimization

### Former2 Diagram

The Former2-generated architecture diagram shows the actual deployed resources and is useful for visual reference alongside the detailed [[Architecture Diagram]].

## Using Former2

[Former2](https://former2.com/) is a tool to generate CloudFormation templates from existing AWS resources.

**Use cases:**
- ✅ Document existing infrastructure
- ✅ Compare actual vs. intended state
- ✅ Generate initial templates for refactoring
- ⚠️ **Not recommended** for production deployment without cleanup

**After generating with Former2:**
1. Review and remove test/temporary resources
2. Convert embedded JSON to YAML
3. Add parameters for reusability
4. Remove hardcoded IPs and resource IDs
5. Add proper tagging and naming conventions
6. Test in non-production environment first

## Deployment Checklist

Before deploying the CloudFormation stack:

- [ ] Request and validate ACM certificates (us-east-1 + deployment region)
- [ ] Identify VPC and 3 subnets in different AZs
- [ ] Configure parameters.json with your values
- [ ] Review estimated costs (~$54/month for single instance)
- [ ] Set up Route 53 or DNS provider for domain
- [ ] Prepare M365 OAuth credentials (if using M365 features)
- [ ] Review security group rules for your environment
- [ ] Decide on Fargate vs Fargate Spot for cost savings

## Post-Deployment Steps

After stack creation completes:

1. **Get outputs:**
   ```bash
   aws cloudformation describe-stacks --stack-name theo-prod \
     --query 'Stacks[0].Outputs'
   ```

2. **Configure DNS:**
   Point your domain to CloudFront distribution domain

3. **Access application:**
   Navigate to `https://app.yourdomain.com`

4. **Change default password:**
   Login with `admin`/`admin` and immediately change password

5. **Configure providers:**
   Add AI provider API keys in Settings

6. **Test backup/restore:**
   Verify S3 backups are being created

7. **Set up monitoring:**
   Create CloudWatch alarms and dashboards

## Cost Optimization

Default configuration costs ~$54/month. To reduce costs:

1. **Use Fargate Spot** (50-70% cheaper)
   - Modify CapacityProviderStrategy in template
   - Accept potential task interruptions

2. **Reduce log retention**
   - Change from 7 days to 1-3 days
   - Saves ~$0.25/month

3. **Use CloudFront Price Class 100**
   - Already configured
   - Only US/Canada/Europe edge locations

4. **Schedule non-production**
   - Stop dev/staging tasks outside business hours
   - Use EventBridge rules or Lambda

5. **Right-size resources**
   - Monitor CPU/memory usage
   - Reduce to 256 CPU / 512 MB if sufficient

## Disaster Recovery

The infrastructure includes two backup mechanisms:

1. **EFS Daily Snapshots**
   - AWS Backup runs daily at 05:00 UTC
   - 35-day retention
   - Point-in-time recovery

2. **S3 Database Backups**
   - Application backs up on startup
   - 30-day lifecycle policy
   - Versioning enabled

**Recovery Time Objectives:**
- Single-region failure: 15-30 minutes (restore from backup)
- Complete region loss: 2-4 hours (deploy in new region)

See [Disaster Recovery](https://github.com/dannxevans/theo/wiki/AWS-Infrastructure#disaster-recovery) in the wiki for detailed procedures.

## Multi-Environment Deployment

Deploy multiple environments (dev, staging, prod) using different parameter files:

```bash
# Production
aws cloudformation create-stack \
  --stack-name theo-prod \
  --parameters file://parameters-prod.json

# Staging
aws cloudformation create-stack \
  --stack-name theo-staging \
  --parameters file://parameters-staging.json

# Development
aws cloudformation create-stack \
  --stack-name theo-dev \
  --parameters file://parameters-dev.json
```

Each environment is completely isolated with separate:
- ECS clusters
- Load balancers
- Databases (EFS + S3)
- Log groups
- CloudFront distributions

## Troubleshooting

Common deployment issues:

**Stack creation fails:**
- Check CloudFormation events: `aws cloudformation describe-stack-events --stack-name theo-prod`
- Verify ACM certificates are validated
- Ensure subnets have internet access
- Check IAM permissions

**Tasks won't start:**
- Check ECS task logs in CloudWatch
- Verify security groups allow EFS mount (port 2049)
- Ensure Docker images are accessible

**Health checks failing:**
- Increase health check grace period
- Verify backend responds on port 1066
- Check security group allows ALB → ECS communication

See [Troubleshooting](https://github.com/dannxevans/theo/wiki/AWS-Infrastructure#troubleshooting) in the wiki for detailed solutions.

## Support

- **Documentation:** [AWS Infrastructure Wiki](https://github.com/dannxevans/theo/wiki/AWS-Infrastructure)
- **Issues:** [GitHub Issues](https://github.com/dannxevans/theo/issues)
- **CloudFormation Docs:** [AWS Documentation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/)

---

**Last Updated:** December 30, 2025
