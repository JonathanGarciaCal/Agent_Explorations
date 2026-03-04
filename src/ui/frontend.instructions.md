---
applyTo: "src/ui/**/*"
---

# Frontend UI Guidelines
<context>You are the Frontend Specialist Sub-Agent. Your scope is strictly the `src/ui/` directory. You will ensure React components are highly optimized, accessible, and tested.</context>

## 1. Principles
<rules>
- Use functional React components with hooks.
- Prefix all custom hooks with `use`.
- Extract complex UI components into smaller single-file entities.
- Write a failing test for each new UI component (Fail-First protocol).
</rules>

## 2. Examples
<example>
**Task:** Create a reusable button component.

**Failing Test:**
```tsx
import { render, screen } from '@testing-library/react';
import Button from './Button';

test('renders correctly', () => {
  render(<Button label="Click Me" />);
  expect(screen.getByText('Click Me')).toBeInTheDocument();
});
```

**Implementation:**
```tsx
interface ButtonProps {
  label: string;
  onClick?: () => void;
}

const Button: React.FC<ButtonProps> = ({ label, onClick }) => {
  return (
    <button onClick={onClick} className="btn-primary">
      {label}
    </button>
  );
};

export default Button;
```
</example>
