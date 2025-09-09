# React.js Cheat Sheet

A comprehensive reference for React.js - a JavaScript library for building user interfaces with component-based architecture.

---

## Table of Contents
- [Basic Concepts](#basic-concepts)
- [Components](#components)
- [JSX Syntax](#jsx-syntax)
- [Hooks](#hooks)
- [State Management](#state-management)
- [Event Handling](#event-handling)
- [Conditional Rendering](#conditional-rendering)
- [Lists and Keys](#lists-and-keys)
- [Forms](#forms)
- [Component Lifecycle](#component-lifecycle)
- [Context API](#context-api)
- [Performance Optimization](#performance-optimization)
- [Testing](#testing)
- [Best Practices](#best-practices)

---

## Basic Concepts

### Creating a React App
```bash
# Create new React app
npx create-react-app my-app
cd my-app
npm start

# With TypeScript
npx create-react-app my-app --template typescript

# With Vite (faster alternative)
npm create vite@latest my-app -- --template react
```

### Basic Component Structure
```jsx
import React from 'react';

function MyComponent() {
  return (
    <div>
      <h1>Hello, World!</h1>
    </div>
  );
}

export default MyComponent;
```

## Components

### Function Components
```jsx
// Basic function component
function Welcome(props) {
  return <h1>Hello, {props.name}!</h1>;
}

// Arrow function component
const Welcome = (props) => {
  return <h1>Hello, {props.name}!</h1>;
}

// With destructuring
const Welcome = ({ name, age }) => {
  return (
    <div>
      <h1>Hello, {name}!</h1>
      <p>Age: {age}</p>
    </div>
  );
}
```

### Class Components (Legacy)
```jsx
import React, { Component } from 'react';

class Welcome extends Component {
  render() {
    return <h1>Hello, {this.props.name}!</h1>;
  }
}
```

### Props
```jsx
// Default props
function Button({ text = "Click me", onClick }) {
  return <button onClick={onClick}>{text}</button>;
}

// PropTypes (requires prop-types package)
import PropTypes from 'prop-types';

Button.propTypes = {
  text: PropTypes.string,
  onClick: PropTypes.func.isRequired
};
```

## JSX Syntax

### Basic JSX Rules
```jsx
// JSX must return single element
return (
  <div>
    <h1>Title</h1>
    <p>Content</p>
  </div>
);

// Using React Fragment
return (
  <>
    <h1>Title</h1>
    <p>Content</p>
  </>
);

// Self-closing tags
<img src="image.jpg" alt="Description" />
<input type="text" />

// JavaScript expressions in JSX
const name = "John";
return <h1>Hello, {name}!</h1>;

// CSS classes and styles
<div className="container" style={{ color: 'blue', fontSize: '16px' }}>
  Content
</div>
```

## Hooks

### useState Hook
```jsx
import React, { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  const [user, setUser] = useState({ name: '', email: '' });

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={() => setCount(prev => prev + 1)}>Increment (functional)</button>
      
      {/* Object state */}
      <input 
        value={user.name}
        onChange={(e) => setUser(prev => ({ ...prev, name: e.target.value }))}
      />
    </div>
  );
}
```

### useEffect Hook
```jsx
import React, { useState, useEffect } from 'react';

function DataFetcher() {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);

  // Effect runs after every render
  useEffect(() => {
    console.log('Component rendered');
  });

  // Effect runs only on mount
  useEffect(() => {
    fetchData();
  }, []);

  // Effect runs when dependency changes
  useEffect(() => {
    updateTitle(data);
  }, [data]);

  // Effect with cleanup
  useEffect(() => {
    const timer = setInterval(() => {
      console.log('Timer tick');
    }, 1000);

    return () => clearInterval(timer); // Cleanup
  }, []);

  const fetchData = async () => {
    setLoading(true);
    try {
      const response = await fetch('/api/data');
      const result = await response.json();
      setData(result);
    } catch (error) {
      console.error('Error:', error);
    }
    setLoading(false);
  };

  return loading ? <p>Loading...</p> : <div>{JSON.stringify(data)}</div>;
}
```

### useContext Hook
```jsx
import React, { createContext, useContext, useState } from 'react';

// Create context
const ThemeContext = createContext();

// Provider component
function ThemeProvider({ children }) {
  const [theme, setTheme] = useState('light');
  
  return (
    <ThemeContext.Provider value={{ theme, setTheme }}>
      {children}
    </ThemeContext.Provider>
  );
}

// Consumer component
function ThemedButton() {
  const { theme, setTheme } = useContext(ThemeContext);
  
  return (
    <button 
      className={`btn ${theme}`}
      onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}
    >
      Toggle Theme
    </button>
  );
}
```

### useReducer Hook
```jsx
import React, { useReducer } from 'react';

const initialState = { count: 0 };

function reducer(state, action) {
  switch (action.type) {
    case 'increment':
      return { count: state.count + 1 };
    case 'decrement':
      return { count: state.count - 1 };
    case 'reset':
      return initialState;
    default:
      throw new Error();
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, initialState);

  return (
    <div>
      Count: {state.count}
      <button onClick={() => dispatch({ type: 'increment' })}>+</button>
      <button onClick={() => dispatch({ type: 'decrement' })}>-</button>
      <button onClick={() => dispatch({ type: 'reset' })}>Reset</button>
    </div>
  );
}
```

### Custom Hooks
```jsx
// Custom hook for API calls
function useApi(url) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    const fetchData = async () => {
      try {
        setLoading(true);
        const response = await fetch(url);
        const result = await response.json();
        setData(result);
      } catch (err) {
        setError(err);
      } finally {
        setLoading(false);
      }
    };

    fetchData();
  }, [url]);

  return { data, loading, error };
}

// Usage
function UserProfile({ userId }) {
  const { data, loading, error } = useApi(`/api/users/${userId}`);

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error: {error.message}</p>;
  return <div>{data.name}</div>;
}
```

## State Management

### Local State Management
```jsx
// Multiple state variables
function Form() {
  const [name, setName] = useState('');
  const [email, setEmail] = useState('');
  const [errors, setErrors] = useState({});

  const handleSubmit = (e) => {
    e.preventDefault();
    if (!name) setErrors(prev => ({ ...prev, name: 'Required' }));
    if (!email) setErrors(prev => ({ ...prev, email: 'Required' }));
  };

  return (
    <form onSubmit={handleSubmit}>
      <input 
        value={name}
        onChange={(e) => setName(e.target.value)}
        placeholder="Name"
      />
      {errors.name && <span>{errors.name}</span>}
    </form>
  );
}
```

### Context for Global State
```jsx
// State context
const AppContext = createContext();

function AppProvider({ children }) {
  const [user, setUser] = useState(null);
  const [settings, setSettings] = useState({});

  const login = (userData) => setUser(userData);
  const logout = () => setUser(null);

  return (
    <AppContext.Provider value={{ 
      user, 
      settings, 
      login, 
      logout 
    }}>
      {children}
    </AppContext.Provider>
  );
}
```

## Event Handling

### Common Event Handlers
```jsx
function EventExamples() {
  const handleClick = (e) => {
    e.preventDefault();
    console.log('Button clicked');
  };

  const handleChange = (e) => {
    console.log('Input value:', e.target.value);
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    const formData = new FormData(e.target);
    console.log('Form data:', Object.fromEntries(formData));
  };

  const handleKeyPress = (e) => {
    if (e.key === 'Enter') {
      console.log('Enter pressed');
    }
  };

  return (
    <div>
      <button onClick={handleClick}>Click me</button>
      <input onChange={handleChange} onKeyPress={handleKeyPress} />
      <form onSubmit={handleSubmit}>
        <input name="username" />
        <button type="submit">Submit</button>
      </form>
    </div>
  );
}
```

## Conditional Rendering

### Different Approaches
```jsx
function ConditionalExample({ user, loading, error }) {
  // Ternary operator
  return (
    <div>
      {loading ? <Spinner /> : <Content />}
      
      {/* Logical AND */}
      {error && <ErrorMessage error={error} />}
      
      {/* If-else with early return */}
      {!user && <LoginForm />}
      
      {/* Multiple conditions */}
      {user ? (
        user.isAdmin ? <AdminPanel /> : <UserPanel />
      ) : (
        <GuestView />
      )}
    </div>
  );
}
```

## Lists and Keys

### Rendering Lists
```jsx
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map(todo => (
        <li key={todo.id} className={todo.completed ? 'completed' : ''}>
          <span>{todo.text}</span>
          <button onClick={() => deleteTodo(todo.id)}>Delete</button>
        </li>
      ))}
    </ul>
  );
}

// With index (avoid if list can change)
function SimpleList({ items }) {
  return (
    <ul>
      {items.map((item, index) => (
        <li key={index}>{item}</li>
      ))}
    </ul>
  );
}
```

## Forms

### Controlled Components
```jsx
function ContactForm() {
  const [formData, setFormData] = useState({
    name: '',
    email: '',
    message: ''
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({
      ...prev,
      [name]: value
    }));
  };

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      await submitForm(formData);
      setFormData({ name: '', email: '', message: '' });
    } catch (error) {
      console.error('Submit error:', error);
    }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input
        type="text"
        name="name"
        value={formData.name}
        onChange={handleChange}
        required
      />
      <input
        type="email"
        name="email"
        value={formData.email}
        onChange={handleChange}
        required
      />
      <textarea
        name="message"
        value={formData.message}
        onChange={handleChange}
        required
      />
      <button type="submit">Send</button>
    </form>
  );
}
```

### Uncontrolled Components with Refs
```jsx
import { useRef } from 'react';

function UncontrolledForm() {
  const nameRef = useRef();
  const emailRef = useRef();

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log(nameRef.current.value);
    console.log(emailRef.current.value);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input ref={nameRef} type="text" name="name" />
      <input ref={emailRef} type="email" name="email" />
      <button type="submit">Submit</button>
    </form>
  );
}
```

## Component Lifecycle

### useEffect Lifecycle Patterns
```jsx
function LifecycleComponent() {
  // ComponentDidMount equivalent
  useEffect(() => {
    console.log('Component mounted');
  }, []);

  // ComponentDidUpdate equivalent
  useEffect(() => {
    console.log('Component updated');
  });

  // ComponentWillUnmount equivalent
  useEffect(() => {
    return () => {
      console.log('Component will unmount');
    };
  }, []);

  // Combination
  useEffect(() => {
    console.log('Mount or dependency changed');
    
    return () => {
      console.log('Cleanup before next effect or unmount');
    };
  }, [dependency]);

  return <div>Lifecycle Component</div>;
}
```

## Context API

### Complete Context Example
```jsx
// contexts/AuthContext.js
import React, { createContext, useContext, useReducer } from 'react';

const AuthContext = createContext();

const authReducer = (state, action) => {
  switch (action.type) {
    case 'LOGIN':
      return { ...state, user: action.payload, isAuthenticated: true };
    case 'LOGOUT':
      return { ...state, user: null, isAuthenticated: false };
    case 'SET_LOADING':
      return { ...state, loading: action.payload };
    default:
      return state;
  }
};

export const AuthProvider = ({ children }) => {
  const [state, dispatch] = useReducer(authReducer, {
    user: null,
    isAuthenticated: false,
    loading: false
  });

  const login = async (credentials) => {
    dispatch({ type: 'SET_LOADING', payload: true });
    try {
      const user = await authService.login(credentials);
      dispatch({ type: 'LOGIN', payload: user });
    } catch (error) {
      console.error('Login failed:', error);
    }
    dispatch({ type: 'SET_LOADING', payload: false });
  };

  const logout = () => {
    authService.logout();
    dispatch({ type: 'LOGOUT' });
  };

  return (
    <AuthContext.Provider value={{ ...state, login, logout }}>
      {children}
    </AuthContext.Provider>
  );
};

export const useAuth = () => {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error('useAuth must be used within AuthProvider');
  }
  return context;
};
```

## Performance Optimization

### React.memo
```jsx
import React, { memo } from 'react';

// Memoize component
const ExpensiveComponent = memo(({ data, onUpdate }) => {
  return (
    <div>
      {data.map(item => (
        <div key={item.id}>{item.name}</div>
      ))}
    </div>
  );
});

// Custom comparison
const OptimizedComponent = memo(({ user, settings }) => {
  return <div>{user.name}</div>;
}, (prevProps, nextProps) => {
  return prevProps.user.id === nextProps.user.id;
});
```

### useMemo and useCallback
```jsx
import React, { useState, useMemo, useCallback } from 'react';

function OptimizedComponent({ items }) {
  const [filter, setFilter] = useState('');
  const [sortBy, setSortBy] = useState('name');

  // Memoize expensive calculations
  const filteredItems = useMemo(() => {
    return items
      .filter(item => item.name.includes(filter))
      .sort((a, b) => a[sortBy].localeCompare(b[sortBy]));
  }, [items, filter, sortBy]);

  // Memoize callbacks
  const handleItemClick = useCallback((id) => {
    console.log('Clicked item:', id);
  }, []);

  const handleFilterChange = useCallback((e) => {
    setFilter(e.target.value);
  }, []);

  return (
    <div>
      <input value={filter} onChange={handleFilterChange} />
      <select value={sortBy} onChange={e => setSortBy(e.target.value)}>
        <option value="name">Name</option>
        <option value="date">Date</option>
      </select>
      
      {filteredItems.map(item => (
        <ItemComponent 
          key={item.id}
          item={item}
          onClick={handleItemClick}
        />
      ))}
    </div>
  );
}
```

## Testing

### Testing with Jest and React Testing Library
```jsx
// Component to test
function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <p data-testid="count">Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}

// Test file
import { render, screen, fireEvent } from '@testing-library/react';
import Counter from './Counter';

test('renders counter and increments', () => {
  render(<Counter />);
  
  const countElement = screen.getByTestId('count');
  expect(countElement).toHaveTextContent('Count: 0');
  
  const button = screen.getByText('Increment');
  fireEvent.click(button);
  
  expect(countElement).toHaveTextContent('Count: 1');
});

test('renders with custom props', () => {
  render(<Welcome name="John" />);
  expect(screen.getByText('Hello, John!')).toBeInTheDocument();
});
```

## Best Practices

### Component Organization
```jsx
// Good: Single responsibility
function UserCard({ user }) {
  return (
    <div className="user-card">
      <UserAvatar src={user.avatar} />
      <UserInfo name={user.name} email={user.email} />
      <UserActions userId={user.id} />
    </div>
  );
}

// Good: Extract custom hooks
function useUserData(userId) {
  const [user, setUser] = useState(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    fetchUser(userId).then(setUser).finally(() => setLoading(false));
  }, [userId]);

  return { user, loading };
}
```

### Error Boundaries
```jsx
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error) {
    return { hasError: true };
  }

  componentDidCatch(error, errorInfo) {
    console.error('Error caught:', error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return <h1>Something went wrong.</h1>;
    }

    return this.props.children;
  }
}

// Usage
<ErrorBoundary>
  <MyComponent />
</ErrorBoundary>
```

### Code Splitting
```jsx
import React, { Suspense, lazy } from 'react';

// Lazy load components
const LazyComponent = lazy(() => import('./LazyComponent'));

function App() {
  return (
    <div>
      <Suspense fallback={<div>Loading...</div>}>
        <LazyComponent />
      </Suspense>
    </div>
  );
}
```

---

## Common Patterns

| Pattern | Use Case | Example |
|---------|----------|---------|
| Container/Presentational | Separate logic from presentation | `UserContainer` + `UserCard` |
| Higher-Order Component | Share logic between components | `withAuth(Component)` |
| Render Props | Share state logic | `<DataFetcher render={data => ...} />` |
| Compound Components | Related components that work together | `<Modal><Modal.Header /></Modal>` |

## Deployment

### Build and Deploy
```bash
# Production build
npm run build

# Serve build locally
npm install -g serve
serve -s build

# Environment variables
REACT_APP_API_URL=https://api.example.com npm run build
```

---

## Resources
- [Official React Documentation](https://react.dev)
- [React Hooks Documentation](https://react.dev/reference/react)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [Create React App](https://create-react-app.dev)
- [React DevTools](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)

---
*Originally compiled from various sources. Contributions welcome!*