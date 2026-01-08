# User Management System

**Status**: Production (Added January 2026)
**Issue**: [#219](https://github.com/dannxevans/theo/issues/219)

The User Management System provides comprehensive multi-user support for THEO, allowing organizations to manage multiple users with distinct accounts, authentication, and data isolation.

## Overview

THEO now supports true multi-user functionality with:
- Individual user accounts with unique credentials
- Complete data isolation between users
- Admin/non-admin role-based access control
- Secure password management with strength validation
- Per-user session management
- User statistics and activity tracking

## Key Features

### User Accounts
- **Unique Usernames**: Each user has a unique username for login
- **Secure Passwords**: Bcrypt password hashing with strength requirements
- **Role-Based Access**: Admin and standard user roles
- **Profile Management**: Name and email fields for user profiles

### Data Isolation
All user data is properly isolated:
- **Memories**: Facts, preferences, and context are user-specific
- **Chat Sessions**: Conversations are private to each user
- **API Keys**: Each user can generate their own API keys
- **Intents**: Custom intent configurations per user
- **Routing Preferences**: Model routing rules per user
- **Feature Providers**: Microsoft 365, WHOOP credentials per user
- **Settings**: System prompts, modes, proactive notifications per user
- **Folders**: Session organization and archiving per user
- **Routines**: Custom workflows per user

### Admin Capabilities
Administrators have exclusive access to:
- **User Management Page**: Create, edit, and delete user accounts
- **User Statistics**: View session counts, API key usage, last activity
- **System Administration**: Manage global system settings
- **Debug Console**: Access system-wide debugging logs

### Password Security
- **Minimum Length**: 8 characters required
- **Complexity Requirements**:
  - At least one uppercase letter
  - At least one lowercase letter
  - At least one digit
  - At least one special character
- **Bcrypt Hashing**: Industry-standard password hashing
- **Change Password**: Users can update their own passwords

## User Interface

### Login Screen
Located at `/login`, the login screen provides:
- Username and password authentication
- Password visibility toggle
- Session token generation
- Error handling for invalid credentials

### User Management Page (Admin Only)
Located at `/user-management`, accessible only to administrators:

#### User List
- Table view of all users with:
  - Username
  - Name (if provided)
  - Email (if provided)
  - Role (Admin/User)
  - Session count
  - API key count
  - Last activity timestamp
- Edit and delete actions for each user

#### Create User
Modal dialog for creating new users:
- Username (required, unique)
- Password (required, strength validated)
- Name (optional)
- Email (optional)
- Admin checkbox (grant admin privileges)

#### Edit User
Modal dialog for modifying existing users:
- Update name, email, and admin status
- Delete user with confirmation dialog
- Cannot delete yourself while logged in

### Settings Page Updates
The Settings page now includes:
- **Change Password**: Update your password with current password verification
- Logout button moved to Settings page

## API Endpoints

### Authentication
```
POST /api/auth/login
POST /api/auth/logout
POST /api/auth/validate
POST /api/auth/change-password
```

### User Management (Admin Only)
```
GET    /api/users              # List all users
POST   /api/users              # Create new user
GET    /api/users/:id          # Get user details
PUT    /api/users/:id          # Update user
DELETE /api/users/:id          # Delete user
GET    /api/users/:id/stats    # Get user statistics
```

### Memory Routes (Now User-Scoped)
All memory routes now require authentication and scope data to the authenticated user:
```
GET    /api/memories           # List user's memories
POST   /api/memories           # Create memory for user
PUT    /api/memories/:id       # Update user's memory
DELETE /api/memories/:id       # Delete user's memory
```

## Technical Implementation

### Authentication Flow
1. User submits credentials via `/api/auth/login`
2. Backend validates password against bcrypt hash
3. Session token generated and stored in database
4. Token returned to frontend and stored in localStorage
5. All subsequent requests include `Authorization: Bearer <token>` header
6. `@require_auth` decorator validates token on protected routes

### Data Isolation
The `@require_auth` decorator extracts the user_id from the session token and makes it available to route handlers. All database operations use this user_id to scope queries:

```python
@require_auth(lambda: memory_store)
def list_memories():
    user_id = request.current_user['id']
    memories = memory.list_memories(user_id)
    return jsonify(memories)
```

### Database Schema

#### users table
```sql
CREATE TABLE users (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    username TEXT UNIQUE NOT NULL,
    password_hash TEXT NOT NULL,
    name TEXT,
    email TEXT,
    is_admin BOOLEAN DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

All user-scoped tables include a `user_id` foreign key referencing `users.id`.

### Migration 029
Added `name` and `email` columns to existing users table, allowing user profiles without breaking existing installations.

## Testing

### Test Coverage
- **1170 tests passing** (100% success rate)
- **18 memory route tests** updated for authentication
- **13 voice route tests** updated for authentication
- **Password change tests** validate strength requirements
- **User management tests** cover CRUD operations

### Test User Cleanup
An automatic cleanup system removes test users on deployment:
- Runs during application startup after migrations
- Removes users matching `testuser_*`, `testuser`, and `voicetest_user` patterns
- Cleans up all related data (sessions, API keys, memories, etc.)
- Handles missing tables gracefully for backwards compatibility

## Security Considerations

### Password Storage
- Never stored in plaintext
- Bcrypt hashing with per-password salt
- Password strength validation before hashing
- Minimum 8 characters with complexity requirements

### Session Management
- Tokens stored server-side with expiration
- Token validation on every protected request
- Logout invalidates server-side session
- No sensitive data in localStorage except token

### Role-Based Access Control
- Admin role required for user management
- Non-admins cannot access user management API
- Users cannot escalate their own privileges
- Users cannot delete themselves while logged in

### Data Isolation
- All routes use `@require_auth` decorator
- User ID extracted from authenticated session
- Database queries scope to authenticated user
- No cross-user data leakage

## Upgrade Path

### For Existing Installations
1. **Database Migration**: Migration 029 adds `name` and `email` columns
2. **Default Admin**: Existing installation continues with default user (ID: 1)
3. **Add Users**: Admin can create new users via User Management page
4. **Migrate Data**: Existing data remains accessible under default user

### For New Installations
1. **First Launch**: Default admin user created automatically
2. **Initial Setup**: Configure providers and settings as admin
3. **Add Users**: Create additional user accounts as needed
4. **User Onboarding**: New users start with clean slate

## Troubleshooting

### "No such column: users.name" Error
If you see this error after upgrading:
1. Restart the application - migration 029 runs automatically
2. Or manually run: `python3 backend/migrations/029_add_user_name_email.py`

### Test Users in Production
If you find test users in your production database:
1. Run cleanup script: `python3 backend/cleanup_test_users.py`
2. Or restart application - cleanup runs automatically on startup

### Password Too Weak
Ensure passwords meet requirements:
- Minimum 8 characters
- At least one uppercase letter (A-Z)
- At least one lowercase letter (a-z)
- At least one digit (0-9)
- At least one special character (!@#$%^&*()_+-=[]{}|;:,.<>?)

### Cannot Access User Management
User Management is admin-only. Ensure:
1. You're logged in as an admin user
2. Default user (ID: 1) is admin by default
3. Check `is_admin` column in users table

## Future Enhancements

Potential future improvements:
- Email verification for new accounts
- Password reset via email
- Two-factor authentication (2FA)
- User groups and team collaboration
- Audit log for user actions
- User quotas and rate limiting
- LDAP/SSO integration
- User profile pictures

## Related Documentation

- [[Authentication]] - Login, sessions, and password management
- [[Security Best Practices]] - Hardening THEO for production
- [[Privacy]] - Data storage and privacy considerations
- [[API Reference]] - Complete REST API documentation
- [[Testing Guide]] - Running and writing tests

---

**Last Updated**: January 8, 2026
