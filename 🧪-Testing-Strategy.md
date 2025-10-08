### Testing Pyramid

```
        /\
       /  \
      / E2E \
     /______\
    /        \
   /Integration\
  /____________\
 /              \
/  Unit Tests    \
/__________________\
```

### Unit Testing Guidelines

#### What to Test
✅ **DO Test:**
- Component rendering with different props
- User interactions (clicks, inputs, form submissions)
- Conditional rendering logic
- Event handler calls
- Accessibility attributes
- Error states
- Edge cases

❌ **DON'T Test:**
- Implementation details
- Third-party library internals
- Styling (unless critical to functionality)

#### Testing Best Practices

1. **Follow AAA Pattern**
   ```typescript
   it('should do something', () => {
     // Arrange: Setup test data and environment
     const mockData = { ... };
     
     // Act: Perform the action
     render(<Component {...mockData} />);
     fireEvent.click(screen.getByRole('button'));
     
     // Assert: Verify the result
     expect(screen.getByText('Expected')).toBeInTheDocument();
   });
   ```

2. **Use React Testing Library Queries (Priority Order)**
   - `getByRole` (most preferred)
   - `getByLabelText`
   - `getByPlaceholderText`
   - `getByText`
   - `getByTestId` (last resort)

3. **Test User Behavior, Not Implementation**
   ```typescript
   // ❌ Bad: Testing implementation
   expect(component.state.count).toBe(5);
   
   // ✅ Good: Testing user-visible behavior
   expect(screen.getByText('Count: 5')).toBeInTheDocument();
   ```

4. **Mock External Dependencies**
   ```typescript
   import { storageService } from '@/services/storageService';
   
   jest.mock('@/services/storageService');
   
   it('should load notes from storage', () => {
     (storageService.getNotes as jest.Mock).mockReturnValue([
       { id: '1', title: 'Test Note' }
     ]);
     
     render(<NotesList />);
     expect(screen.getByText('Test Note')).toBeInTheDocument();
   });
   ```

### Test File Organization

```typescript
// src/__tests__/components/ui/Button.test.tsx

import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from '@/components/ui/Button';

describe('Button Component', () => {
  describe('Rendering', () => {
    it('should render with text', () => { ... });
    it('should render with icon', () => { ... });
  });

  describe('Variants', () => {
    it('should apply primary variant class', () => { ... });
    it('should apply secondary variant class', () => { ... });
  });

  describe('Interactions', () => {
    it('should handle click events', () => { ... });
    it('should not trigger click when disabled', () => { ... });
  });

  describe('Accessibility', () => {
    it('should have correct role', () => { ... });
    it('should be keyboard accessible', () => { ... });
  });
});
```

### Coverage Goals

- **Unit Tests**: 80%+ coverage
- **Integration Tests**: Critical user flows
- **E2E Tests**: (Future) Main user journeys