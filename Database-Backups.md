# Database Backups

Backup and restore strategies for THEO's SQLite database.

---

## 💾 Backup Strategies

### Local Backups

**Manual backup:**
```bash
cp backend/theo.db backend/theo.db.backup
```

**Timestamped backup:**
```bash
cp backend/theo.db backend/theo.db.$(date +%Y%m%d_%H%M%S)
```

**Automated local backup (cron):**
```bash
# Add to crontab
0 */6 * * * cp /path/to/theo/backend/theo.db /backups/theo.db.$(date +\%Y\%m\%d_\%H\%M\%S)
```

### S3 Backups

**Configure:**
```bash
# Environment variables
export THEO_S3_BACKUP_BUCKET=theo-backups
export THEO_S3_BACKUP_KEY=theo/theo.db
```

**Manual backup to S3:**
```bash
cd backend
python backup_db.py
```

**Automatic backups:**

THEO automatically backs up to S3 every 5 minutes when configured.

**Script:**
```python
# backend/backup_db.py
import os
import boto3
from config import Config

def backup_to_s3():
    s3 = boto3.client('s3')
    bucket = os.getenv('THEO_S3_BACKUP_BUCKET')
    key = os.getenv('THEO_S3_BACKUP_KEY')

    with open(Config.DATABASE_URL.replace('sqlite:///', ''), 'rb') as f:
        s3.upload_fileobj(f, bucket, key)

    print(f"Backed up to s3://{bucket}/{key}")

if __name__ == '__main__':
    backup_to_s3()
```

---

## 🔄 Restore

### From Local Backup

```bash
# Stop backend
# Replace database
cp backend/theo.db.backup backend/theo.db
# Restart backend
```

### From S3

**Manual restore:**
```bash
cd backend
python restore_db.py
```

**Script:**
```python
# backend/restore_db.py
import os
import boto3
from config import Config

def restore_from_s3():
    s3 = boto3.client('s3')
    bucket = os.getenv('THEO_S3_BACKUP_BUCKET')
    key = os.getenv('THEO_S3_BACKUP_KEY')
    db_path = Config.DATABASE_URL.replace('sqlite:///', '')

    with open(db_path, 'wb') as f:
        s3.download_fileobj(bucket, key, f)

    print(f"Restored from s3://{bucket}/{key}")

if __name__ == '__main__':
    restore_from_s3()
```

---

## 📋 Backup Best Practices

### Frequency

**Production:**
- Automatic: Every 5-15 minutes
- Manual: Before major changes

**Development:**
- Before schema changes
- Before data migrations
- Before major updates

### Retention

**Recommended retention:**
```
Hourly: Keep 24 backups
Daily: Keep 7 backups
Weekly: Keep 4 backups
Monthly: Keep 12 backups
```

**S3 lifecycle policy:**
```json
{
  "Rules": [
    {
      "Id": "DeleteOldBackups",
      "Status": "Enabled",
      "Expiration": {
        "Days": 30
      },
      "Transitions": [
        {
          "Days": 7,
          "StorageClass": "GLACIER"
        }
      ]
    }
  ]
}
```

### Verification

**Test restores regularly:**
```bash
# Restore to test database
export DATABASE_URL=sqlite:///test.db
python restore_db.py

# Verify data
sqlite3 test.db "SELECT COUNT(*) FROM users;"

# Cleanup
rm test.db
```

---

## 🔒 Backup Security

### Encryption

**S3 Server-Side Encryption:**
```bash
aws s3api put-object \
  --bucket theo-backups \
  --key theo/theo.db \
  --server-side-encryption AES256 \
  --body theo.db
```

**Client-Side Encryption:**
```bash
# Encrypt before upload
gpg --encrypt --recipient you@example.com theo.db
aws s3 cp theo.db.gpg s3://theo-backups/

# Decrypt after download
aws s3 cp s3://theo-backups/theo.db.gpg .
gpg --decrypt theo.db.gpg > theo.db
```

### Access Control

**S3 bucket policy:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::ACCOUNT:role/theo-backup-role"
      },
      "Action": [
        "s3:GetObject",
        "s3:PutObject"
      ],
      "Resource": "arn:aws:s3:::theo-backups/*"
    }
  ]
}
```

---

## 🐛 Troubleshooting

### Backup Fails

**Check:**
1. AWS credentials configured
2. S3 bucket exists
3. Permissions correct
4. Network connectivity
5. Disk space available

**Logs:**
```bash
tail -f backend/app.log | grep -i backup
```

### Restore Fails

**Check:**
1. Backup file exists in S3
2. Database file not locked
3. Correct permissions on database directory
4. Sufficient disk space

### Database Corruption

**Check integrity:**
```bash
sqlite3 theo.db "PRAGMA integrity_check;"
```

**If corrupted, restore from backup:**
```bash
# Find latest good backup
aws s3 ls s3://theo-backups/theo/ --recursive

# Restore specific version
aws s3 cp s3://theo-backups/theo/theo.db.20251229 theo.db
```

---

## 📊 Monitoring

### Backup Monitoring

**CloudWatch metrics:**
- Backup success/failure count
- Backup duration
- Backup file size

**Alerts:**
- Alert if backup fails
- Alert if no backup in 1 hour
- Alert if backup size changes significantly

**Script:**
```python
import boto3

cloudwatch = boto3.client('cloudwatch')

cloudwatch.put_metric_data(
    Namespace='THEO',
    MetricData=[
        {
            'MetricName': 'BackupSuccess',
            'Value': 1,
            'Unit': 'Count'
        }
    ]
)
```

---

## 🔄 Database Migrations

### Migration System

THEO uses an automatic migration system that runs on every application startup.

**Main Migration Runner**: `backend/db_backup.py:run_migrations()`
- Runs automatically when the application starts
- Executes all pending migrations (001-019) in sequence
- Used by production deployments (AWS/Docker)
- Called by `init_database_backup()` during app initialization

**Manual Migration Runner**: `backend/migrations/run_migrations.py`
- For development and testing only
- Used for running migrations on specific database files
- Useful for emergency fixes or testing

### How It Works

1. Application starts
2. `init_database_backup()` is called
3. Database is restored from S3 (if configured)
4. Migrations run automatically via `run_migrations(db_path)`
5. All pending migrations are applied in order
6. Application continues normal startup

### Adding New Migrations

When adding a new migration:

1. Create the migration file in `backend/migrations/`
2. **Update `backend/db_backup.py`** - Add to the `migration_files` list
3. Update `backend/migrations/README.md` with migration details
4. Test locally before deploying

**Example**: Adding migration 020

```python
# In backend/db_backup.py, add to migration_files list:
migration_files = [
    "001_add_action_tables.py",
    # ... existing migrations ...
    "019_create_debug_logs.py",
    "020_your_new_migration.py"  # Add here
]
```

### Troubleshooting Migrations

**Migrations not running on AWS?**
- Check CloudWatch logs for migration output
- Verify `db_backup.py` includes all migrations
- Ensure database path is correct (`/data/theo.db`)

**Migration failed?**
- Check the specific migration file for errors
- Verify database schema manually
- Restore from backup if needed

---

## 📤 Data Export and Import

### Exporting Data

**Full database dump:**
```bash
sqlite3 theo.db .dump > theo.sql
```

**Specific tables:**
```bash
sqlite3 theo.db ".dump users sessions" > users_sessions.sql
```

### Importing Data

**From SQL dump:**
```bash
sqlite3 new_theo.db < theo.sql
```

**To PostgreSQL (future):**
```bash
# Convert SQLite to PostgreSQL
pgloader theo.db postgresql://user:pass@localhost/theo
```

---

## 📖 Related Documentation

- [[AWS ECS Deployment]] - Cloud deployment
- [[Docker Deployment]] - Container deployment
- [[Security Best Practices]] - Production security
- [[Troubleshooting]] - Common issues

---

**Last Updated**: January 2, 2026
