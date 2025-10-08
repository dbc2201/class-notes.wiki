### Storage Keys

```typescript
// src/utils/constants.ts

export const STORAGE_KEYS = {
  USERS: 'class_notes_users',              // All registered users
  CURRENT_USER: 'class_notes_current_user', // Currently logged-in user
  NOTES: 'class_notes_notes',              // All notes
  TAGS: 'class_notes_tags',                // All tags
  THEME: 'class_notes_theme',              // Current theme preference
} as const;
```

### Data Structure in LocalStorage

#### Users Storage
```json
{
  "class_notes_users": [
    {
      "id": "uuid-1",
      "email": "rohit@example.com",
      "password": "hashed_password_here",
      "name": "Rohit Sharma",
      "createdAt": "2025-01-15T10:30:00Z",
      "updatedAt": "2025-01-15T10:30:00Z"
    },
    {
      "id": "uuid-2",
      "email": "arnab@example.com",
      "password": "hashed_password_here",
      "name": "Arnab Mandal",
      "createdAt": "2025-01-15T11:00:00Z",
      "updatedAt": "2025-01-15T11:00:00Z"
    }
  ]
}
```

#### Current User Storage
```json
{
  "class_notes_current_user": {
    "id": "uuid-1",
    "email": "rohit@example.com",
    "name": "Rohit Sharma",
    "token": "simple_session_token",
    "loginAt": "2025-01-15T14:30:00Z"
  }
}
```

#### Notes Storage
```json
{
  "class_notes_notes": [
    {
      "id": "note-uuid-1",
      "title": "React Hooks Overview",
      "content": "<h1>React Hooks</h1><p>Hooks are functions that...</p>",
      "plainTextContent": "React Hooks Hooks are functions that...",
      "authorId": "uuid-1",
      "authorName": "Rohit Sharma",
      "tags": ["react", "hooks", "frontend"],
      "createdAt": "2025-01-15T15:00:00Z",
      "updatedAt": "2025-01-15T16:30:00Z",
      "isDeleted": false
    }
  ]
}
```

#### Tags Storage
```json
{
  "class_notes_tags": [
    {
      "id": "tag-uuid-1",
      "name": "react",
      "color": "#61dafb",
      "createdAt": "2025-01-15T15:00:00Z",
      "usageCount": 15
    },
    {
      "id": "tag-uuid-2",
      "name": "hooks",
      "color": "#fbbf24",
      "createdAt": "2025-01-15T15:00:00Z",
      "usageCount": 12
    }
  ]
}
```

#### Theme Storage
```json
{
  "class_notes_theme": "warmsword"
}
```

### Storage Service Methods

```typescript
// src/services/storageService.ts

class StorageService {
  // Generic methods
  get<T>(key: string): T | null;
  set<T>(key: string, value: T): void;
  remove(key: string): void;
  clear(): void;
  
  // Specific methods
  getUsers(): User[];
  saveUsers(users: User[]): void;
  getCurrentUser(): User | null;
  setCurrentUser(user: User): void;
  clearCurrentUser(): void;
  
  getNotes(): Note[];
  saveNotes(notes: Note[]): void;
  
  getTags(): Tag[];
  saveTags(tags: Tag[]): void;
  
  getTheme(): string;
  setTheme(theme: string): void;
}
```