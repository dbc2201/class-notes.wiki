The application uses DaisyUI's theming system. Here's the structure:

```css
/* tailwind.config.js - Theme configuration */
@plugin "daisyui/theme" {
  name: "your-theme-name";
  default: true;
  prefersdark: false;
  color-scheme: "light";
  
  /* Base colors */
  --color-base-100: oklch(98% 0.002 247.839);      /* Background */
  --color-base-200: oklch(96% 0.003 264.542);      /* Slightly darker bg */
  --color-base-300: oklch(92% 0.006 264.531);      /* Even darker */
  --color-base-content: oklch(21% 0.034 264.665);  /* Text color */
  
  /* Brand colors */
  --color-primary: oklch(75% 0.183 55.934);        /* Primary actions */
  --color-secondary: oklch(78% 0.154 211.53);      /* Secondary actions */
  --color-accent: oklch(85% 0.199 91.936);         /* Accent elements */
  --color-neutral: oklch(37% 0.034 259.733);       /* Neutral elements */
  
  /* Semantic colors */
  --color-info: oklch(74% 0.16 232.661);           /* Info messages */
  --color-success: oklch(84% 0.238 128.85);        /* Success states */
  --color-warning: oklch(64% 0.222 41.116);        /* Warning states */
  --color-error: oklch(57% 0.245 27.325);          /* Error states */
  
  /* Border radius */
  --radius-selector: 0.25rem;
  --radius-field: 0.5rem;
  --radius-box: 1rem;
  
  /* Other */
  --border: 1px;
}
```

Students will create their own custom theme following this structure.