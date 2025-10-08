```
App
├── ThemeProvider
├── AuthProvider
└── Router
    ├── PublicRoute
    │   └── LoginPage
    │       ├── LoginForm
    │       │   ├── Input (email)
    │       │   ├── Input (password)
    │       │   └── Button (submit)
    │       └── ErrorMessage
    │
    └── ProtectedRoute
        ├── Layout
        │   ├── Header
        │   │   ├── Logo
        │   │   ├── ThemeToggle
        │   │   └── UserMenu
        │   │       └── Dropdown
        │   │
        │   ├── Sidebar (optional)
        │   │   ├── Navigation
        │   │   └── TagList
        │   │
        │   └── MainContent
        │       └── Outlet (React Router)
        │
        ├── DashboardPage
        │   ├── SearchBar
        │   │   ├── Input
        │   │   └── SearchIcon
        │   │
        │   ├── FilterBar
        │   │   ├── TagFilter
        │   │   │   └── TagBadge (multiple)
        │   │   └── SortDropdown
        │   │
        │   ├── NotesList
        │   │   └── NoteCard (multiple)
        │   │       ├── NoteTitle
        │   │       ├── NotePreview
        │   │       ├── NoteMeta
        │   │       │   ├── AuthorInfo
        │   │       │   ├── DateInfo
        │   │       │   └── TagBadge (multiple)
        │   │       └── ActionButtons
        │   │           ├── EditButton
        │   │           └── DeleteButton
        │   │
        │   └── CreateNoteButton
        │       └── FloatingActionButton
        │
        └── NoteEditorPage
            ├── EditorHeader
            │   ├── BackButton
            │   ├── TitleInput
            │   └── SaveButton
            │
            ├── RichTextEditor (Quill)
            │   └── EditorToolbar
            │       ├── FormatButtons
            │       ├── ListButtons
            │       └── LinkButton
            │
            ├── TagSelector
            │   ├── TagInput
            │   ├── TagSuggestions
            │   │   └── TagOption (multiple)
            │   └── SelectedTags
            │       └── TagBadge (multiple)
            │
            └── EditorFooter
                ├── WordCount
                └── LastSaved
```
