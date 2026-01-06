# Session Folders and Archiving

**Release Date**: January 6, 2026
**Version**: v1.1
**Status**: Production Ready

## Overview

Session Folders and Archiving provides a comprehensive organization system for chat sessions, allowing users to categorize conversations into custom folders, archive old sessions, and manage their chat history with drag-and-drop functionality.

## Features

### 📁 Custom Folders
- **Create Unlimited Folders**: Organize sessions by project, topic, client, or any custom category
- **Inline Renaming**: Click the rename icon to edit folder names on the fly
- **Collapsible Folders**: Expand/collapse folders to manage screen space efficiently
- **Persistent State**: Folder collapsed/expanded state saved per user in localStorage

### 🗄️ Archive System
- **System Folder**: Built-in Archive folder that cannot be deleted or renamed
- **One-Click Archiving**: Archive button on every chat item for quick organization
- **Always Accessible**: Archive folder always visible at bottom of sidebar
- **Separate from Active**: Keep old conversations out of the way without deleting them

### 🎯 Drag-and-Drop Organization
- **Move Between Folders**: Drag any session to any folder or back to unfiled
- **Archive by Drag**: Drop sessions onto Archive folder to archive them
- **Visual Feedback**: Hover states and cursor changes indicate draggable items
- **Touch-Friendly**: Optimized for both mouse and touch interactions (desktop only)

### 🔍 Smart Session Display
- **Unfiled Sessions**: Sessions without a folder display at the top with time groupings
- **Time Groupings**: TODAY, YESTERDAY, EARLIER labels for easy chronological navigation
- **Mode Filtering**: Filter by All, Personal, or Work mode
- **Search**: Full-text search across all sessions regardless of folder

## User Interface

### Sidebar Organization (Top to Bottom)

1. **Mode Filter Pills**: All - Personal - Work
2. **Search Bar**: Search across all sessions
3. **Unfiled Sessions**: Recent chats not in folders (TODAY/YESTERDAY/EARLIER)
4. **Custom Folders**: User-created folders with expand/collapse
5. **Archive Folder**: System folder for archived sessions
6. **New Folder Button**: Create new folders (pinned to bottom)

### Visual Design

- **Clean Alignment**: All elements aligned for visual consistency
- **Hover-Revealed Actions**: Archive and delete icons appear on hover
- **Border Treatment**: Subtle borders on hover for folder headers
- **Professional Icons**: SVG icons for expand/collapse, archive, rename, delete
- **Consistent Spacing**: Uniform padding and margins throughout

## API Reference

### Get User Folders
```http
GET /api/folders
Authorization: Bearer <token>

Response: 200 OK
[
  {
    "id": 1,
    "name": "Archive",
    "user_id": 1,
    "is_system": true,
    "sort_order": -1,
    "collapsed": false,
    "created_at": "2026-01-06T10:00:00",
    "updated_at": "2026-01-06T10:00:00"
  },
  {
    "id": 2,
    "name": "Work Projects",
    "user_id": 1,
    "is_system": false,
    "sort_order": 0,
    "collapsed": false,
    "created_at": "2026-01-06T10:05:00",
    "updated_at": "2026-01-06T10:05:00"
  }
]
```

### Create Folder
```http
POST /api/folders
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Client Projects"
}

Response: 201 Created
{
  "id": 3,
  "name": "Client Projects",
  "user_id": 1,
  "is_system": false,
  "sort_order": 0,
  "collapsed": false,
  "created_at": "2026-01-06T10:10:00",
  "updated_at": "2026-01-06T10:10:00"
}
```

### Rename Folder
```http
PUT /api/folders/:id
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Important Clients"
}

Response: 200 OK
{
  "success": true
}
```

### Toggle Folder Collapsed
```http
PUT /api/folders/:id
Authorization: Bearer <token>
Content-Type: application/json

{
  "collapsed": true
}

Response: 200 OK
{
  "success": true
}
```

### Delete Folder
```http
DELETE /api/folders/:id
Authorization: Bearer <token>

Response: 200 OK
{
  "success": true
}
```

**Note**: Deleting a folder moves all its sessions to unfiled. The Archive folder cannot be deleted.

### Move Session to Folder
```http
POST /api/sessions/:id/move
Authorization: Bearer <token>
Content-Type: application/json

{
  "folder_id": 2  // or null for unfiled
}

Response: 200 OK
{
  "success": true
}
```

### Archive Session
```http
POST /api/sessions/:id/archive
Authorization: Bearer <token>

Response: 200 OK
{
  "success": true
}
```

### Reorder Folders
```http
POST /api/folders/reorder
Authorization: Bearer <token>
Content-Type: application/json

{
  "folder_order": [3, 2, 5]  // Array of folder IDs in desired order
}

Response: 200 OK
{
  "success": true
}
```

### Session List (Enhanced)
```http
GET /api/sessions
Authorization: Bearer <token>

Response: 200 OK
[
  {
    "id": "session-123",
    "title": "My Chat",
    "mode": "personal",
    "folder_id": 2,
    "folder_name": "Work Projects",
    "summary": "...",
    "updated_at": "2026-01-06T11:00:00"
  },
  {
    "id": "session-456",
    "title": "Archived Chat",
    "mode": "personal",
    "folder_id": 1,
    "folder_name": "Archive",
    "summary": "...",
    "updated_at": "2026-01-05T15:00:00"
  }
]
```

## Database Schema

### session_folders Table
```sql
CREATE TABLE session_folders (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  name VARCHAR(100) NOT NULL,
  user_id INTEGER NOT NULL,
  is_system BOOLEAN DEFAULT 0,
  sort_order INTEGER DEFAULT 0,
  collapsed BOOLEAN DEFAULT 0,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE,
  UNIQUE(user_id, name)
);

CREATE INDEX idx_session_folders_user_id ON session_folders(user_id);
CREATE INDEX idx_session_folders_user_system ON session_folders(user_id, is_system);
```

### sessions Table (Modified)
```sql
ALTER TABLE sessions ADD COLUMN folder_id INTEGER;
ALTER TABLE sessions ADD FOREIGN KEY (folder_id)
  REFERENCES session_folders(id) ON DELETE SET NULL;
CREATE INDEX idx_sessions_folder_id ON sessions(folder_id);
```

## Backend Architecture

### FolderOperations Class
Located in `/backend/core/memory/folders.py`

**Key Methods**:
- `create_folder(user_id, name)` - Create custom folder with validation
- `get_folders(user_id)` - Retrieve all folders (Archive always first)
- `rename_folder(folder_id, user_id, new_name)` - Rename with system folder protection
- `delete_folder(folder_id, user_id)` - Delete with cascade to unfiled
- `update_folder_collapsed(folder_id, user_id, collapsed)` - Toggle UI state
- `move_session_to_folder(session_id, folder_id, user_id)` - Organize session
- `archive_session(session_id, user_id)` - Quick archive shortcut
- `reorder_folders(user_id, folder_order)` - Custom sort order

**Security Features**:
- User ownership validation on all operations
- System folder protection (Archive)
- SQL injection prevention via SQLAlchemy
- Input validation (name length, type checking)

### Frontend Implementation
Located in `/frontend/src/App.svelte` and `/frontend/src/lib/api.js`

**State Management**:
```javascript
let folders = [];              // Array of folder objects from API
let showArchive = false;       // Archive folder expand/collapse state
let newFolderName = "";        // Input value for creating new folder
let showNewFolderInput = false; // Toggle for showing new folder input
let editingFolderId = null;    // ID of folder being renamed
let editingFolderName = "";    // Input value for renaming folder
let draggedSessionId = null;   // Session being dragged
```

**Reactive Grouping**:
```javascript
$: sessionsByFolder = {
  archive: sessions.filter(s => s.folder_id === archiveFolderId),
  unfiled: sessions.filter(s => !s.folder_id),
  folders: Object.fromEntries(
    folders.filter(f => !f.is_system).map(f => [
      f.id,
      {
        ...f,
        sessions: sessions.filter(s => s.folder_id === f.id)
      }
    ])
  )
};
```

## Migration

### Automatic Migration (v026)
The migration runs automatically on application startup via `db_backup.py`:

1. Creates `session_folders` table
2. Adds `folder_id` column to `sessions` table
3. Creates Archive folder for all existing users
4. Creates database indexes for performance
5. Safe to run multiple times (idempotent)

**File**: `/backend/migrations/026_add_session_folders.py`

### Rollback (If Needed)
```sql
ALTER TABLE sessions DROP COLUMN folder_id;
DROP TABLE session_folders;
```

## Testing

### Backend Test Coverage
**Total**: 43 tests passed, 1 skipped

**Memory Layer Tests** (`test_folders.py`): 21 tests
- CRUD operations (create, read, update, delete)
- System folder protection
- User ownership validation
- Session movement and archiving
- Folder reordering
- Duplicate name handling
- User isolation

**API Route Tests** (`test_folder_routes.py`): 22 tests + 1 skipped
- All HTTP endpoints (GET, POST, PUT, DELETE)
- Authentication requirements
- Input validation
- Error handling
- Integration with session list

**Coverage**: 96%+ on new code

### Frontend Testing
Frontend tests not required per user request. UAT conducted with passing results.

## Performance Considerations

### Database Indexes
- `idx_session_folders_user_id` - Fast folder lookup per user
- `idx_session_folders_user_system` - Optimized Archive queries
- `idx_sessions_folder_id` - Efficient session-folder joins

### Query Optimization
- Single JOIN in `list_sessions` includes folder data
- Archive folder ID cached per request
- SQLAlchemy query optimization

### Scalability
- Soft limit: 50 folders per user (UX recommendation)
- No hard limit enforced
- Connection pooling via SQLAlchemy

## User Workflow Examples

### Organizing Work Sessions
1. Click "+ New folder" at bottom of sidebar
2. Type "Client Alpha" and press Enter
3. Drag recent client sessions from unfiled into "Client Alpha" folder
4. Click collapse arrow to minimize folder

### Archiving Old Conversations
1. Hover over old session in unfiled or folder
2. Click archive icon (box with arrow)
3. Session moves to Archive folder automatically
4. Expand Archive folder to view archived sessions

### Renaming Project Folders
1. Hover over folder name
2. Click rename icon (pencil)
3. Edit name inline and press Enter
4. Folder updates immediately

### Finding Specific Conversations
1. Use search bar at top to search all sessions
2. Or filter by mode (All, Personal, Work)
3. Or expand specific folder to browse
4. Sessions maintain time groupings within folders

## Accessibility

### Current Status
Build produces some accessibility warnings:
- ARIA roles needed for draggable elements
- Keyboard navigation for drag-and-drop
- Focus management for autofocus inputs

### Recommended Improvements
1. Add `role="button"` to draggable session rows
2. Implement keyboard shortcuts (Ctrl+M for move, Ctrl+A for archive)
3. Add screen reader announcements for folder operations
4. Support Tab navigation through all interactive elements

## Known Limitations

1. **Folder Reordering UI**: API exists but drag-and-drop for folder headers not implemented
2. **Mobile Touch Events**: Drag-and-drop may need touch event handlers for mobile devices
3. **Keyboard Navigation**: Drag-and-drop requires mouse/touch (no keyboard alternative)
4. **Folder Icons**: Using simple arrow SVGs (could integrate icon library)

## Future Enhancements

### Planned Features
1. **Folder Colors**: Assign custom colors for visual organization
2. **Folder Icons**: Custom icon selection per folder
3. **Smart Folders**: Auto-categorize by date, mode, or keywords
4. **Bulk Operations**: Select multiple sessions and move at once
5. **Folder Search**: Search within specific folder only
6. **Keyboard Shortcuts**: Hotkeys for common folder operations
7. **Context Menu**: Right-click menu for sessions and folders
8. **Nested Folders**: Sub-folders for hierarchical organization
9. **Folder Sharing**: Share folder with other users (multi-user feature)
10. **Export Folder**: Download all sessions in folder as JSON/PDF

### API Expansion Ideas
- `GET /api/folders/:id/sessions` - List sessions in specific folder
- `POST /api/folders/:id/export` - Export folder contents
- `GET /api/folders/stats` - Folder usage statistics
- `POST /api/sessions/bulk-move` - Move multiple sessions at once

## Troubleshooting

### Folder Not Appearing After Creation
**Issue**: Created folder doesn't show in UI
**Solution**: Check browser console for API errors. Ensure folder name is unique and under 100 characters.

### Cannot Delete Folder
**Issue**: Delete button doesn't work
**Solution**: Archive folder cannot be deleted (system folder). For custom folders, check you have ownership permissions.

### Drag-and-Drop Not Working
**Issue**: Cannot drag sessions between folders
**Solution**: Ensure browser supports HTML5 Drag API. Try refreshing page. Check console for JavaScript errors.

### Collapsed State Not Persisting
**Issue**: Folders reset to expanded on refresh
**Solution**: Check localStorage is enabled in browser. Clear localStorage and try collapsing folder again.

### Sessions Disappeared After Deleting Folder
**Issue**: Sessions gone after folder deletion
**Solution**: Sessions are moved to unfiled (top of sidebar), not deleted. Search for session by name.

## Security Considerations

### User Isolation
- All folder operations validate `user_id`
- Users cannot access other users' folders
- SQL queries filter by authenticated user

### System Folder Protection
- Archive folder has `is_system=true` flag
- Rename/delete operations check `is_system` and reject if true
- Frontend hides rename/delete actions for Archive

### Input Validation
- Folder names limited to 100 characters
- Empty names rejected
- SQL injection prevented via parameterized queries
- Type checking on all API inputs

## Compliance

### UK Government OFFICIAL Classification
This feature maintains THEO's OFFICIAL compliance:
- No PII stored in folder names (user responsibility)
- All data encrypted at rest (database encryption)
- User isolation enforced
- Audit trail via created_at/updated_at timestamps

## Related Documentation

- [[Architecture]] - System design and components
- [[API Reference]] - Complete REST API documentation
- [[Memory System]] - Structured memory and context management
- [[Database Backups]] - S3 backup includes folder data
- [[Testing Guide]] - Running folder tests

---

**Last Updated**: January 6, 2026
**GitHub Issue**: [#303](https://github.com/dannxevans/theo/issues/303)
**Implementation Docs**: `/dev-docs/issue-303-implementation-summary.md`
