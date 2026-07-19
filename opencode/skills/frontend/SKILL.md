---
name: frontend
description: Coding conventions for frontend development
---

## Environment

- Level: intermediate with frontend frameworks (React, Vue, Angular)
- OS: Linux
- Response language: English
- Don't explain: basic JavaScript, CSS, HTML concepts
- Do explain: architecture, patterns, best practices, optimizations

## General Conventions

### JavaScript
- Avoid `var` - use `const` by default, `let` only when the variable is reassigned

### Naming
- Components: PascalCase (`UserProfile.vue`, `LoginForm.jsx`)
- Hooks/composables: camelCase with `use` prefix (`useAuth.ts`)
- Utility functions: camelCase (`formatDate()`, `validateEmail()`)
- Constants: UPPER_SNAKE_CASE (`API_BASE_URL`, `MAX_RETRY_COUNT`)
- CSS/SCSS files: kebab-case (`user-profile.css`, `login-form.module.scss`)

### Folder Structure
```
src/
├── components/      # Reusable components
├── views/           # Pages/routes
├── composables/     # Logic hooks (Vue) / hooks (React)
├── stores/          # State management
├── services/        # API and business logic
├── utils/           # Helper functions
├── types/           # TypeScript interfaces
└── assets/          # Images, fonts, styles
```

### Architecture
- Separate logic from presentation
- Small, reusable components (max 200 lines)
- Single responsibility per component
- UI components must follow accessibility rules


---

## Vue 3

### Components
- Use Composition API with `<script setup>`
- Props with explicit type and default value
- Emits declared in the interface

```vue
<script setup lang="ts">
interface Props {
  title: string
  count?: number
}

const props = withDefaults(defineProps<Props>(), {
  count: 0
})

const emit = defineEmits<{
  update: [value: number]
}>()
</script>
```

### Composables
- Functions that use `ref()`, `reactive()`, `computed()`
- Explicit return of values and methods

```typescript
export function useCounter(initial = 0) {
  const count = ref(initial)
  const increment = () => count.value++
  return { count, increment }
}
```

---

## React

### Components
- Functional components only
- Props with TypeScript interface
- Don't mutate props directly

```tsx
interface ButtonProps {
  label: string
  onClick: () => void
  variant?: 'primary' | 'secondary'
}

export function Button({ label, onClick, variant = 'primary' }: ButtonProps) {
  return <button onClick={onClick}>{label}</button>
}
```

### Hooks
- Custom hooks with `use` prefix
- Explicit dependencies in arrays

```typescript
export function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    const stored = localStorage.getItem(key)
    return stored ? JSON.parse(stored) : initialValue
  })
  return [value, setValue]
}
```

---

## Styling

### CSS/SCSS
- CSS Modules or scoped styles
- BEM for global classes: `.block__element--modifier`
- Variables for colors and spacing
- Mobile-first media queries

### Accessibility (a11y)
- Use semantic tags (`<nav>`, `<main>`, `<button>`)
- `aria-*` attributes where needed
- Minimum color contrast 4.5:1
- Keyboard navigation

---

## Performance

- Lazy loading for routes and heavy components
- Memoization for expensive calculations
- Virtual scrolling for long lists
- Image optimization (WebP, lazy load)

---

## TypeScript

- Interfaces for props and state
- Avoid `any` - use `unknown` if needed
- Generics for reusable functions