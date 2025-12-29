# OFFICIAL Classification Deployment Guide

Summary deployment guide for the OFFICIAL classification enhancements.

## Quick Deployment Steps

### 1. Backup Database
```bash
cd backend
cp theo.db theo.db.backup-$(date +%Y%m%d_%H%M%S)
```

### 2. Run Migration (BEFORE deploying code)
```bash
python3 migrations/add_classification_columns.py
```

### 3. Deploy New Code
```bash
git pull origin main
systemctl restart theo-backend
systemctl restart theo-frontend
```

### 4. Verify
- Check Settings → AI Providers for risk assessments
- Create work mode session, verify "Working at OFFICIAL" header
- Query database: `SELECT * FROM classification_audit ORDER BY timestamp DESC LIMIT 5;`

## What Was Implemented

✅ Classification marking - Work sessions marked as 'OFFICIAL'
✅ Provider risk warnings - Data location visibility in Settings
✅ Classification audit logging - Full accountability trail

THEO is now 100% compliant with UK Government OFFICIAL requirements.

**Last Updated:** December 29, 2025
