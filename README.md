# React TODO App with TypeScript

A modern TODO application built with React, TypeScript, and Vite, featuring a reducer pattern for state management.

![Demo of the TODO App](./assets/demo.gif)

## Project Structure

```
src/
├── index.css        # Global styles
├── main.tsx        # Entry point
├── 05-useReducer/  # Main TODO app implementation
│   ├── TaskApp.tsx          # Main component
│   └── reducer/
│       └── tasksReducer.ts  # State management reducer
├── components/     # Reusable UI components
│   └── ui/
│       ├── button.tsx
│       ├── card.tsx
│       ├── checkbox.tsx
│       └── input.tsx
├── hooks/         # Custom hooks
│   └── useCounter.tsx
└── lib/          # Utility functions
    └── utils.ts
```

## Tech Stack

- React
- TypeScript
- Vite
- ESLint
- Modern UI Components

## Features

- Add, edit, and delete tasks
- Mark tasks as completed
- Type-safe implementation with TypeScript
- Modern UI components
- State management using reducer pattern

## Reducer Implementation

The application uses a TypeScript-based reducer pattern for state management. The reducer is implemented in `tasksReducer.ts` and includes the following key features:

### State Structure

```typescript
interface Todo {
  id: number;
  text: string;
  completed: boolean;
}

interface TaskState {
  todos: Todo[];
  length: number;
  completed: number;
  pending: number;
}
```

### Actions

The reducer handles three main actions:
```typescript
type TaskAction =
  | { type: 'ADD_TODO'; payload: string }
  | { type: 'TOGGLE_TODO'; payload: number }
  | { type: 'DELETE_TODO'; payload: number }
```

### Data Validation

The application uses Zod for runtime type validation, ensuring data integrity especially when working with localStorage:

```typescript
const TodoSchema = z.object({
  id: z.number(),
  text: z.string(),
  completed: z.boolean()
});
```

### Key Features

1. **Immutable State Updates**: The reducer always returns a new state object
2. **Type Safety**: Full TypeScript implementation
3. **Data Validation**: Zod schema validation for localStorage
4. **Automatic Counters**: Tracks total, completed, and pending tasks

## Development Setup

## Installation and Setup

1. Clone the repository:
```bash
git clone <repository-url>
cd react-TODOS-ts-2025
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

## Building for Production

To create a production build:

```bash
npm run build
```

The build artifacts will be stored in the `dist/` directory.

## Contributing

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/AmazingFeature`
3. Commit your changes: `git commit -m 'Add some AmazingFeature'`
4. Push to the branch: `git push origin feature/AmazingFeature`
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.
