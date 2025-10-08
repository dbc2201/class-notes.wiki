Use this template when creating new components:

```typescript
// src/components/[category]/[ComponentName]/[ComponentName].tsx
import { FC } from 'react';
import { ComponentNameProps } from './ComponentName.types';

/**
 * ComponentName - Brief description
 * 
 * @param {ComponentNameProps} props - Component props
 * @returns {JSX.Element} Rendered component
 * 
 * @example
 * <ComponentName prop1="value" prop2={true} />
 */
export const ComponentName: FC<ComponentNameProps> = ({
  prop1,
  prop2,
  ...rest
}) => {
  // Component logic here

  return (
    <div className="component-name" {...rest}>
      {/* Component JSX */}
    </div>
  );
};

export default ComponentName;
```

```typescript
// src/components/[category]/[ComponentName]/ComponentNameProps.types.ts
export interface ComponentNameProps {
  prop1: string;
  prop2: boolean;
  className?: string;
  children?: React.ReactNode;
}
```

```typescript
// src/components/[category]/[ComponentName]/index.ts
export { ComponentName } from './ComponentName';
export type { ComponentNameProps } from './ComponentName.types';
```

```typescript
// src/__tests__/components/[category]/ComponentName.test.tsx
import { render, screen } from '@testing-library/react';
import { ComponentName } from '@/components/[category]/ComponentName';

describe('ComponentName', () => {
  describe('Rendering', () => {
    it('should render correctly', () => {
      render(<ComponentName prop1="test" prop2={true} />);
      expect(screen.getByRole('...')).toBeInTheDocument();
    });
  });

  describe('Interactions', () => {
    it('should handle user interactions', () => {
      // Test user interactions
    });
  });

  describe('Edge Cases', () => {
    it('should handle edge cases', () => {
      // Test edge cases
    });
  });
});
```