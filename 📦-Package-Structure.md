```
class-notes-app/
│
├── public/
│   ├── favicon.ico
│   └── robots.txt
│
├── src/
│   ├── __tests__/                    # Test files organized by feature
│   │   ├── components/
│   │   │   ├── ui/
│   │   │   │   ├── Button.test.tsx
│   │   │   │   ├── Input.test.tsx
│   │   │   │   └── Card.test.tsx
│   │   │   ├── features/
│   │   │   │   ├── NoteCard.test.tsx
│   │   │   │   ├── NotesList.test.tsx
│   │   │   │   └── RichTextEditor.test.tsx
│   │   │   └── layout/
│   │   │       ├── Header.test.tsx
│   │   │       └── Layout.test.tsx
│   │   ├── pages/
│   │   │   ├── LoginPage.test.tsx
│   │   │   ├── DashboardPage.test.tsx
│   │   │   └── NoteEditorPage.test.tsx
│   │   ├── hooks/
│   │   │   ├── useAuth.test.ts
│   │   │   ├── useNotes.test.ts
│   │   │   └── useLocalStorage.test.ts
│   │   └── services/
│   │       ├── authService.test.ts
│   │       └── storageService.test.ts
│   │
│   ├── assets/                        # Static assets
│   │   ├── images/
│   │   └── icons/
│   │
│   ├── components/
│   │   ├── ui/                        # Reusable UI components
│   │   │   ├── Button/
│   │   │   │   ├── Button.tsx
│   │   │   │   ├── Button.types.ts
│   │   │   │   └── index.ts
│   │   │   ├── Input/
│   │   │   │   ├── Input.tsx
│   │   │   │   ├── Input.types.ts
│   │   │   │   └── index.ts
│   │   │   ├── Card/
│   │   │   │   ├── Card.tsx
│   │   │   │   ├── Card.types.ts
│   │   │   │   └── index.ts
│   │   │   ├── Modal/
│   │   │   │   ├── Modal.tsx
│   │   │   │   ├── Modal.types.ts
│   │   │   │   └── index.ts
│   │   │   ├── Badge/
│   │   │   │   ├── Badge.tsx
│   │   │   │   ├── Badge.types.ts
│   │   │   │   └── index.ts
│   │   │   ├── Dropdown/
│   │   │   │   ├── Dropdown.tsx
│   │   │   │   ├── Dropdown.types.ts
│   │   │   │   └── index.ts
│   │   │   └── index.ts               # Barrel export
│   │   │
│   │   ├── features/                  # Feature-specific components
│   │   │   ├── auth/
│   │   │   │   ├── LoginForm/
│   │   │   │   │   ├── LoginForm.tsx
│   │   │   │   │   ├── LoginForm.types.ts
│   │   │   │   │   └── index.ts
│   │   │   │   └── index.ts
│   │   │   │
│   │   │   ├── notes/
│   │   │   │   ├── NoteCard/
│   │   │   │   │   ├── NoteCard.tsx
│   │   │   │   │   ├── NoteCard.types.ts
│   │   │   │   │   └── index.ts
│   │   │   │   ├── NotesList/
│   │   │   │   │   ├── NotesList.tsx
│   │   │   │   │   ├── NotesList.types.ts
│   │   │   │   │   └── index.ts
│   │   │   │   ├── RichTextEditor/
│   │   │   │   │   ├── RichTextEditor.tsx
│   │   │   │   │   ├── RichTextEditor.types.ts
│   │   │   │   │   └── index.ts
│   │   │   │   ├── NotePreview/
│   │   │   │   │   ├── NotePreview.tsx
│   │   │   │   │   ├── NotePreview.types.ts
│   │   │   │   │   └── index.ts
│   │   │   │   └── index.ts
│   │   │   │
│   │   │   ├── search/
│   │   │   │   ├── SearchBar/
│   │   │   │   │   ├── SearchBar.tsx
│   │   │   │   │   ├── SearchBar.types.ts
│   │   │   │   │   └── index.ts
│   │   │   │   ├── FilterBar/
│   │   │   │   │   ├── FilterBar.tsx
│   │   │   │   │   ├── FilterBar.types.ts
│   │   │   │   │   └── index.ts
│   │   │   │   └── index.ts
│   │   │   │
│   │   │   └── tags/
│   │   │       ├── TagBadge/
│   │   │       │   ├── TagBadge.tsx
│   │   │       │   ├── TagBadge.types.ts
│   │   │       │   └── index.ts
│   │   │       ├── TagSelector/
│   │   │       │   ├── TagSelector.tsx
│   │   │       │   ├── TagSelector.types.ts
│   │   │       │   └── index.ts
│   │   │       ├── TagInput/
│   │   │       │   ├── TagInput.tsx
│   │   │       │   ├── TagInput.types.ts
│   │   │       │   └── index.ts
│   │   │       └── index.ts
│   │   │
│   │   └── layout/                    # Layout components
│   │       ├── Header/
│   │       │   ├── Header.tsx
│   │       │   ├── Header.types.ts
│   │       │   └── index.ts
│   │       ├── Layout/
│   │       │   ├── Layout.tsx
│   │       │   ├── Layout.types.ts
│   │       │   └── index.ts
│   │       ├── ThemeToggle/
│   │       │   ├── ThemeToggle.tsx
│   │       │   ├── ThemeToggle.types.ts
│   │       │   └── index.ts
│   │       └── index.ts
│   │
│   ├── contexts/                      # React Context providers
│   │   ├── AuthContext.tsx
│   │   ├── ThemeContext.tsx
│   │   └── index.ts
│   │
│   ├── hooks/                         # Custom React hooks
│   │   ├── useAuth.ts
│   │   ├── useNotes.ts
│   │   ├── useLocalStorage.ts
│   │   ├── useSearch.ts
│   │   ├── useTheme.ts
│   │   └── index.ts
│   │
│   ├── models/                        # TypeScript interfaces/types
│   │   ├── Note.ts
│   │   ├── User.ts
│   │   ├── Tag.ts
│   │   └── index.ts
│   │
│   ├── pages/                         # Page components
│   │   ├── LoginPage/
│   │   │   ├── LoginPage.tsx
│   │   │   └── index.ts
│   │   ├── DashboardPage/
│   │   │   ├── DashboardPage.tsx
│   │   │   └── index.ts
│   │   ├── NoteEditorPage/
│   │   │   ├── NoteEditorPage.tsx
│   │   │   └── index.ts
│   │   ├── NotFoundPage/
│   │   │   ├── NotFoundPage.tsx
│   │   │   └── index.ts
│   │   └── index.ts
│   │
│   ├── routes/                        # Route configuration
│   │   ├── AppRouter.tsx
│   │   ├── ProtectedRoute.tsx
│   │   ├── PublicRoute.tsx
│   │   └── index.ts
│   │
│   ├── services/                      # Business logic services
│   │   ├── authService.ts             # Authentication operations
│   │   ├── storageService.ts          # LocalStorage operations
│   │   ├── noteService.ts             # Note CRUD operations
│   │   ├── tagService.ts              # Tag operations
│   │   └── index.ts
│   │
│   ├── utils/                         # Utility functions
│   │   ├── dateUtils.ts               # Date formatting helpers
│   │   ├── searchUtils.ts             # Search/filter helpers
│   │   ├── validationUtils.ts         # Form validation
│   │   ├── constants.ts               # App constants
│   │   └── index.ts
│   │
│   ├── App.tsx                        # Root component
│   ├── main.tsx                       # Entry point
│   └── index.css                      # Global styles
│
├── .eslintrc.cjs                      # ESLint configuration
├── .prettierrc                        # Prettier configuration
├── .gitignore                         # Git ignore rules
├── index.html                         # HTML entry point
├── package.json                       # Dependencies
├── postcss.config.js                  # PostCSS config
├── tailwind.config.js                 # TailwindCSS config
├── tsconfig.json                      # TypeScript config
├── tsconfig.node.json                 # TypeScript config for Node
├── vite.config.ts                     # Vite configuration
├── jest.config.js                     # Jest configuration
├── vitest.config.ts                   # Vitest configuration
└── README.md                          # This file
```