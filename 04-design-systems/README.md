# 🎨 Design Systems Mastery

> Build scalable, consistent, and accessible design systems from scratch

## Table of Contents
1. [What is a Design System](#what-is-a-design-system)
2. [Design Tokens](#design-tokens)
3. [Component Library](#component-library)
4. [Theming & Styling](#theming--styling)
5. [Accessibility (a11y)](#accessibility-a11y)
6. [Responsive Design](#responsive-design)
7. [Documentation](#documentation)
8. [Daily Quiz](#daily-quiz)

---

## What is a Design System

A design system is a collection of reusable components, guidelines, and standards that ensures consistency across products.

### Key Components:
1. **Design Tokens** - Core visual values (colors, spacing, typography)
2. **Component Library** - Reusable UI components
3. **Documentation** - Usage guidelines and examples
4. **Accessibility Standards** - WCAG compliance guidelines
5. **Brand Guidelines** - Visual identity rules

### Benefits:
- Consistency across products
- Faster development
- Better collaboration between design and development
- Easier maintenance
- Improved accessibility

---

## Design Tokens

Design tokens are the atomic values of your design system (colors, typography, spacing, etc.)

### Structure

```javascript
// tokens.js
export const tokens = {
  // Colors
  colors: {
    // Brand colors
    primary: {
      50: '#e3f2fd',
      100: '#bbdefb',
      200: '#90caf9',
      300: '#64b5f6',
      400: '#42a5f5',
      500: '#2196f3', // Base
      600: '#1e88e5',
      700: '#1976d2',
      800: '#1565c0',
      900: '#0d47a1',
    },
    
    // Semantic colors
    success: '#4caf50',
    warning: '#ff9800',
    error: '#f44336',
    info: '#2196f3',
    
    // Neutrals
    gray: {
      50: '#fafafa',
      100: '#f5f5f5',
      200: '#eeeeee',
      300: '#e0e0e0',
      400: '#bdbdbd',
      500: '#9e9e9e',
      600: '#757575',
      700: '#616161',
      800: '#424242',
      900: '#212121',
    },
    
    // Text colors
    text: {
      primary: 'rgba(0, 0, 0, 0.87)',
      secondary: 'rgba(0, 0, 0, 0.6)',
      disabled: 'rgba(0, 0, 0, 0.38)',
    }
  },
  
  // Typography
  typography: {
    fontFamily: {
      base: '"Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif',
      heading: '"Poppins", sans-serif',
      mono: '"Fira Code", "Courier New", monospace',
    },
    
    fontSize: {
      xs: '0.75rem',    // 12px
      sm: '0.875rem',   // 14px
      base: '1rem',     // 16px
      lg: '1.125rem',   // 18px
      xl: '1.25rem',    // 20px
      '2xl': '1.5rem',  // 24px
      '3xl': '1.875rem',// 30px
      '4xl': '2.25rem', // 36px
      '5xl': '3rem',    // 48px
    },
    
    fontWeight: {
      light: 300,
      normal: 400,
      medium: 500,
      semibold: 600,
      bold: 700,
      extrabold: 800,
    },
    
    lineHeight: {
      tight: 1.25,
      normal: 1.5,
      relaxed: 1.75,
      loose: 2,
    },
  },
  
  // Spacing
  spacing: {
    0: '0',
    1: '0.25rem',   // 4px
    2: '0.5rem',    // 8px
    3: '0.75rem',   // 12px
    4: '1rem',      // 16px
    5: '1.25rem',   // 20px
    6: '1.5rem',    // 24px
    8: '2rem',      // 32px
    10: '2.5rem',   // 40px
    12: '3rem',     // 48px
    16: '4rem',     // 64px
    20: '5rem',     // 80px
  },
  
  // Breakpoints
  breakpoints: {
    xs: '320px',
    sm: '640px',
    md: '768px',
    lg: '1024px',
    xl: '1280px',
    '2xl': '1536px',
  },
  
  // Shadows
  shadows: {
    sm: '0 1px 2px 0 rgba(0, 0, 0, 0.05)',
    base: '0 1px 3px 0 rgba(0, 0, 0, 0.1), 0 1px 2px 0 rgba(0, 0, 0, 0.06)',
    md: '0 4px 6px -1px rgba(0, 0, 0, 0.1), 0 2px 4px -1px rgba(0, 0, 0, 0.06)',
    lg: '0 10px 15px -3px rgba(0, 0, 0, 0.1), 0 4px 6px -2px rgba(0, 0, 0, 0.05)',
    xl: '0 20px 25px -5px rgba(0, 0, 0, 0.1), 0 10px 10px -5px rgba(0, 0, 0, 0.04)',
  },
  
  // Border radius
  borderRadius: {
    none: '0',
    sm: '0.125rem',   // 2px
    base: '0.25rem',  // 4px
    md: '0.375rem',   // 6px
    lg: '0.5rem',     // 8px
    xl: '0.75rem',    // 12px
    '2xl': '1rem',    // 16px
    full: '9999px',
  },
  
  // Transitions
  transitions: {
    duration: {
      fast: '150ms',
      base: '200ms',
      slow: '300ms',
      slower: '500ms',
    },
    timing: {
      ease: 'ease',
      easeIn: 'ease-in',
      easeOut: 'ease-out',
      easeInOut: 'ease-in-out',
      linear: 'linear',
    },
  },
  
  // Z-index
  zIndex: {
    dropdown: 1000,
    sticky: 1020,
    fixed: 1030,
    modalBackdrop: 1040,
    modal: 1050,
    popover: 1060,
    tooltip: 1070,
  },
};
```

### Token Usage in CSS/SCSS

```scss
// Import tokens
@import './tokens';

// Use with CSS variables
:root {
  --color-primary: #{$tokens-colors-primary-500};
  --color-text-primary: #{$tokens-colors-text-primary};
  --font-family-base: #{$tokens-typography-fontFamily-base};
  --spacing-4: #{$tokens-spacing-4};
}

.button {
  background-color: var(--color-primary);
  color: white;
  font-family: var(--font-family-base);
  padding: var(--spacing-3) var(--spacing-6);
  border-radius: var(--border-radius-base);
  transition: all var(--transition-duration-base) var(--transition-timing-easeInOut);
  
  &:hover {
    background-color: var(--color-primary-600);
  }
}
```

### Token Usage in JavaScript/React

```jsx
import { tokens } from './tokens';

// Styled Components
import styled from 'styled-components';

const Button = styled.button`
  background-color: ${tokens.colors.primary[500]};
  color: white;
  font-family: ${tokens.typography.fontFamily.base};
  font-size: ${tokens.typography.fontSize.base};
  padding: ${tokens.spacing[3]} ${tokens.spacing[6]};
  border-radius: ${tokens.borderRadius.base};
  transition: all ${tokens.transitions.duration.base} ${tokens.transitions.timing.easeInOut};
  
  &:hover {
    background-color: ${tokens.colors.primary[600]};
  }
`;

// CSS-in-JS (Emotion, etc.)
const buttonStyles = {
  backgroundColor: tokens.colors.primary[500],
  color: 'white',
  fontFamily: tokens.typography.fontFamily.base,
  fontSize: tokens.typography.fontSize.base,
  padding: `${tokens.spacing[3]} ${tokens.spacing[6]}`,
  borderRadius: tokens.borderRadius.base,
  transition: `all ${tokens.transitions.duration.base} ${tokens.transitions.timing.easeInOut}`,
};
```

---

## Component Library

### Component Architecture

```
components/
├── Button/
│   ├── Button.jsx
│   ├── Button.styles.js
│   ├── Button.test.js
│   ├── Button.stories.js
│   └── index.js
├── Input/
│   ├── Input.jsx
│   ├── Input.styles.js
│   ├── Input.test.js
│   ├── Input.stories.js
│   └── index.js
└── ...
```

### Button Component Example

```jsx
// Button.jsx
import React from 'react';
import PropTypes from 'prop-types';
import { StyledButton } from './Button.styles';

export const Button = ({
  children,
  variant = 'primary',
  size = 'medium',
  disabled = false,
  fullWidth = false,
  startIcon,
  endIcon,
  onClick,
  type = 'button',
  ...props
}) => {
  return (
    <StyledButton
      variant={variant}
      size={size}
      disabled={disabled}
      fullWidth={fullWidth}
      onClick={onClick}
      type={type}
      {...props}
    >
      {startIcon && <span className="button-icon start">{startIcon}</span>}
      <span className="button-content">{children}</span>
      {endIcon && <span className="button-icon end">{endIcon}</span>}
    </StyledButton>
  );
};

Button.propTypes = {
  children: PropTypes.node.isRequired,
  variant: PropTypes.oneOf(['primary', 'secondary', 'outline', 'ghost', 'danger']),
  size: PropTypes.oneOf(['small', 'medium', 'large']),
  disabled: PropTypes.bool,
  fullWidth: PropTypes.bool,
  startIcon: PropTypes.node,
  endIcon: PropTypes.node,
  onClick: PropTypes.func,
  type: PropTypes.oneOf(['button', 'submit', 'reset']),
};
```

```javascript
// Button.styles.js
import styled, { css } from 'styled-components';
import { tokens } from '../../tokens';

const variantStyles = {
  primary: css`
    background-color: ${tokens.colors.primary[500]};
    color: white;
    border: none;
    
    &:hover:not(:disabled) {
      background-color: ${tokens.colors.primary[600]};
    }
    
    &:active:not(:disabled) {
      background-color: ${tokens.colors.primary[700]};
    }
  `,
  
  secondary: css`
    background-color: ${tokens.colors.gray[500]};
    color: white;
    border: none;
    
    &:hover:not(:disabled) {
      background-color: ${tokens.colors.gray[600]};
    }
  `,
  
  outline: css`
    background-color: transparent;
    color: ${tokens.colors.primary[500]};
    border: 2px solid ${tokens.colors.primary[500]};
    
    &:hover:not(:disabled) {
      background-color: ${tokens.colors.primary[50]};
    }
  `,
  
  ghost: css`
    background-color: transparent;
    color: ${tokens.colors.primary[500]};
    border: none;
    
    &:hover:not(:disabled) {
      background-color: ${tokens.colors.primary[50]};
    }
  `,
  
  danger: css`
    background-color: ${tokens.colors.error};
    color: white;
    border: none;
    
    &:hover:not(:disabled) {
      background-color: #d32f2f;
    }
  `,
};

const sizeStyles = {
  small: css`
    padding: ${tokens.spacing[2]} ${tokens.spacing[4]};
    font-size: ${tokens.typography.fontSize.sm};
    min-height: 32px;
  `,
  
  medium: css`
    padding: ${tokens.spacing[3]} ${tokens.spacing[6]};
    font-size: ${tokens.typography.fontSize.base};
    min-height: 40px;
  `,
  
  large: css`
    padding: ${tokens.spacing[4]} ${tokens.spacing[8]};
    font-size: ${tokens.typography.fontSize.lg};
    min-height: 48px;
  `,
};

export const StyledButton = styled.button`
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: ${tokens.spacing[2]};
  font-family: ${tokens.typography.fontFamily.base};
  font-weight: ${tokens.typography.fontWeight.medium};
  border-radius: ${tokens.borderRadius.base};
  cursor: pointer;
  transition: all ${tokens.transitions.duration.base} ${tokens.transitions.timing.easeInOut};
  outline: none;
  position: relative;
  overflow: hidden;
  
  ${props => variantStyles[props.variant]}
  ${props => sizeStyles[props.size]}
  
  ${props => props.fullWidth && css`
    width: 100%;
  `}
  
  &:disabled {
    opacity: 0.6;
    cursor: not-allowed;
  }
  
  &:focus-visible {
    box-shadow: 0 0 0 3px ${tokens.colors.primary[200]};
  }
  
  .button-icon {
    display: flex;
    align-items: center;
    
    &.start {
      margin-right: -${tokens.spacing[1]};
    }
    
    &.end {
      margin-left: -${tokens.spacing[1]};
    }
  }
`;
```

### Input Component Example

```jsx
// Input.jsx
import React, { forwardRef } from 'react';
import PropTypes from 'prop-types';
import {
  InputWrapper,
  Label,
  StyledInput,
  ErrorMessage,
  HelperText,
  InputContainer,
} from './Input.styles';

export const Input = forwardRef(({
  label,
  error,
  helperText,
  fullWidth = false,
  required = false,
  disabled = false,
  startAdornment,
  endAdornment,
  ...props
}, ref) => {
  return (
    <InputWrapper fullWidth={fullWidth}>
      {label && (
        <Label htmlFor={props.id} required={required}>
          {label}
        </Label>
      )}
      
      <InputContainer hasError={!!error}>
        {startAdornment && (
          <span className="adornment start">{startAdornment}</span>
        )}
        
        <StyledInput
          ref={ref}
          disabled={disabled}
          aria-invalid={!!error}
          aria-describedby={error ? `${props.id}-error` : undefined}
          {...props}
        />
        
        {endAdornment && (
          <span className="adornment end">{endAdornment}</span>
        )}
      </InputContainer>
      
      {error && (
        <ErrorMessage id={`${props.id}-error`} role="alert">
          {error}
        </ErrorMessage>
      )}
      
      {helperText && !error && (
        <HelperText>{helperText}</HelperText>
      )}
    </InputWrapper>
  );
});

Input.displayName = 'Input';

Input.propTypes = {
  label: PropTypes.string,
  error: PropTypes.string,
  helperText: PropTypes.string,
  fullWidth: PropTypes.bool,
  required: PropTypes.bool,
  disabled: PropTypes.bool,
  startAdornment: PropTypes.node,
  endAdornment: PropTypes.node,
  id: PropTypes.string,
};
```

---

## Theming & Styling

### Theme Provider Pattern

```jsx
// ThemeProvider.jsx
import React, { createContext, useContext, useState, useEffect } from 'react';
import { ThemeProvider as StyledThemeProvider } from 'styled-components';
import { lightTheme, darkTheme } from './themes';

const ThemeContext = createContext();

export const useTheme = () => {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
};

export const ThemeProvider = ({ children }) => {
  const [theme, setTheme] = useState('light');
  
  useEffect(() => {
    // Load theme from localStorage
    const savedTheme = localStorage.getItem('theme') || 'light';
    setTheme(savedTheme);
    
    // Apply theme class to body
    document.body.className = savedTheme;
  }, []);
  
  const toggleTheme = () => {
    const newTheme = theme === 'light' ? 'dark' : 'light';
    setTheme(newTheme);
    localStorage.setItem('theme', newTheme);
    document.body.className = newTheme;
  };
  
  const currentTheme = theme === 'light' ? lightTheme : darkTheme;
  
  return (
    <ThemeContext.Provider value={{ theme, toggleTheme }}>
      <StyledThemeProvider theme={currentTheme}>
        {children}
      </StyledThemeProvider>
    </ThemeContext.Provider>
  );
};
```

```javascript
// themes.js
import { tokens } from './tokens';

export const lightTheme = {
  colors: {
    background: {
      primary: '#ffffff',
      secondary: tokens.colors.gray[50],
      tertiary: tokens.colors.gray[100],
    },
    text: {
      primary: tokens.colors.text.primary,
      secondary: tokens.colors.text.secondary,
      disabled: tokens.colors.text.disabled,
    },
    border: tokens.colors.gray[300],
    ...tokens.colors,
  },
  ...tokens,
};

export const darkTheme = {
  colors: {
    background: {
      primary: '#121212',
      secondary: '#1e1e1e',
      tertiary: '#2d2d2d',
    },
    text: {
      primary: 'rgba(255, 255, 255, 0.87)',
      secondary: 'rgba(255, 255, 255, 0.6)',
      disabled: 'rgba(255, 255, 255, 0.38)',
    },
    border: 'rgba(255, 255, 255, 0.12)',
    ...tokens.colors,
  },
  ...tokens,
};
```

### CSS Custom Properties Approach

```css
/* themes.css */

/* Light Theme (default) */
:root, [data-theme="light"] {
  --bg-primary: #ffffff;
  --bg-secondary: #f5f5f5;
  --text-primary: rgba(0, 0, 0, 0.87);
  --text-secondary: rgba(0, 0, 0, 0.6);
  --border-color: #e0e0e0;
  
  --color-primary: #2196f3;
  --color-success: #4caf50;
  --color-error: #f44336;
}

/* Dark Theme */
[data-theme="dark"] {
  --bg-primary: #121212;
  --bg-secondary: #1e1e1e;
  --text-primary: rgba(255, 255, 255, 0.87);
  --text-secondary: rgba(255, 255, 255, 0.6);
  --border-color: rgba(255, 255, 255, 0.12);
  
  --color-primary: #90caf9;
  --color-success: #81c784;
  --color-error: #e57373;
}

/* Usage */
body {
  background-color: var(--bg-primary);
  color: var(--text-primary);
}

.card {
  background-color: var(--bg-secondary);
  border: 1px solid var(--border-color);
}
```

---

## Accessibility (a11y)

### WCAG Guidelines

**Levels:**
- **A** - Minimum level
- **AA** - Standard level (most common target)
- **AAA** - Enhanced level

### Key Principles (POUR)

1. **Perceivable** - Information must be presentable in ways users can perceive
2. **Operable** - UI components must be operable
3. **Understandable** - Information and operation must be understandable
4. **Robust** - Content must be robust enough for assistive technologies

### Color Contrast

```javascript
// Minimum contrast ratios (WCAG AA)
const contrastRatios = {
  normalText: 4.5,      // 14pt and above
  largeText: 3.0,       // 18pt+ or 14pt+ bold
  uiComponents: 3.0,    // Buttons, form controls
};

// Check contrast ratio
function getContrastRatio(color1, color2) {
  const l1 = getLuminance(color1);
  const l2 = getLuminance(color2);
  
  const lighter = Math.max(l1, l2);
  const darker = Math.min(l1, l2);
  
  return (lighter + 0.05) / (darker + 0.05);
}

function getLuminance(hex) {
  const rgb = hexToRgb(hex);
  const [r, g, b] = rgb.map(val => {
    val = val / 255;
    return val <= 0.03928
      ? val / 12.92
      : Math.pow((val + 0.055) / 1.055, 2.4);
  });
  
  return 0.2126 * r + 0.7152 * g + 0.0722 * b;
}
```

### Accessible Component Example

```jsx
// AccessibleButton.jsx
import React from 'react';

export const AccessibleButton = ({
  children,
  onClick,
  disabled = false,
  ariaLabel,
  ariaDescribedBy,
  type = 'button',
}) => {
  return (
    <button
      type={type}
      onClick={onClick}
      disabled={disabled}
      aria-label={ariaLabel}
      aria-describedby={ariaDescribedBy}
      aria-disabled={disabled}
      // Keyboard navigation
      onKeyDown={(e) => {
        if (e.key === 'Enter' || e.key === ' ') {
          e.preventDefault();
          onClick?.(e);
        }
      }}
      // Focus management
      style={{
        outline: 'none',
      }}
      className="accessible-button"
    >
      {children}
    </button>
  );
};

// CSS for focus visible
/*
.accessible-button:focus-visible {
  outline: 3px solid #2196f3;
  outline-offset: 2px;
}
*/
```

### Skip Links

```jsx
// SkipLink.jsx
export const SkipLink = ({ href, children }) => {
  return (
    <a
      href={href}
      className="skip-link"
      style={{
        position: 'absolute',
        top: '-40px',
        left: '0',
        background: '#000',
        color: '#fff',
        padding: '8px',
        textDecoration: 'none',
        zIndex: 100,
      }}
      onFocus={(e) => {
        e.target.style.top = '0';
      }}
      onBlur={(e) => {
        e.target.style.top = '-40px';
      }}
    >
      {children}
    </a>
  );
};

// Usage
<SkipLink href="#main-content">Skip to main content</SkipLink>
```

### Screen Reader Support

```jsx
// VisuallyHidden component
export const VisuallyHidden = ({ children }) => {
  return (
    <span
      style={{
        position: 'absolute',
        width: '1px',
        height: '1px',
        padding: '0',
        margin: '-1px',
        overflow: 'hidden',
        clip: 'rect(0, 0, 0, 0)',
        whiteSpace: 'nowrap',
        border: '0',
      }}
    >
      {children}
    </span>
  );
};

// Usage
<button>
  <Icon name="trash" />
  <VisuallyHidden>Delete item</VisuallyHidden>
</button>
```

### ARIA Labels and Roles

```jsx
// Accessible Modal
export const Modal = ({ isOpen, onClose, title, children }) => {
  useEffect(() => {
    if (isOpen) {
      // Trap focus
      const focusableElements = modalRef.current.querySelectorAll(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      );
      
      const firstElement = focusableElements[0];
      const lastElement = focusableElements[focusableElements.length - 1];
      
      firstElement?.focus();
    }
  }, [isOpen]);
  
  if (!isOpen) return null;
  
  return (
    <div
      role="dialog"
      aria-modal="true"
      aria-labelledby="modal-title"
      className="modal-overlay"
      onClick={onClose}
    >
      <div
        className="modal-content"
        onClick={(e) => e.stopPropagation()}
      >
        <h2 id="modal-title">{title}</h2>
        <button
          onClick={onClose}
          aria-label="Close modal"
        >
          ×
        </button>
        {children}
      </div>
    </div>
  );
};
```

---

## Responsive Design

### Breakpoint Hook

```jsx
// useBreakpoint.js
import { useState, useEffect } from 'react';
import { tokens } from './tokens';

export const useBreakpoint = () => {
  const [breakpoint, setBreakpoint] = useState('xl');
  
  useEffect(() => {
    const breakpoints = {
      xs: parseInt(tokens.breakpoints.xs),
      sm: parseInt(tokens.breakpoints.sm),
      md: parseInt(tokens.breakpoints.md),
      lg: parseInt(tokens.breakpoints.lg),
      xl: parseInt(tokens.breakpoints.xl),
      '2xl': parseInt(tokens.breakpoints['2xl']),
    };
    
    const handleResize = () => {
      const width = window.innerWidth;
      
      if (width < breakpoints.sm) setBreakpoint('xs');
      else if (width < breakpoints.md) setBreakpoint('sm');
      else if (width < breakpoints.lg) setBreakpoint('md');
      else if (width < breakpoints.xl) setBreakpoint('lg');
      else if (width < breakpoints['2xl']) setBreakpoint('xl');
      else setBreakpoint('2xl');
    };
    
    handleResize();
    window.addEventListener('resize', handleResize);
    return () => window.removeEventListener('resize', handleResize);
  }, []);
  
  return breakpoint;
};

// Usage
function ResponsiveComponent() {
  const breakpoint = useBreakpoint();
  
  return (
    <div>
      Current breakpoint: {breakpoint}
      {breakpoint === 'xs' && <MobileMenu />}
      {breakpoint !== 'xs' && <DesktopMenu />}
    </div>
  );
}
```

### Responsive Grid System

```jsx
// Grid.jsx
import styled from 'styled-components';
import { tokens } from './tokens';

export const Container = styled.div`
  width: 100%;
  max-width: ${props => props.maxWidth || '1200px'};
  margin: 0 auto;
  padding: 0 ${tokens.spacing[4]};
  
  @media (min-width: ${tokens.breakpoints.md}) {
    padding: 0 ${tokens.spacing[6]};
  }
`;

export const Row = styled.div`
  display: flex;
  flex-wrap: wrap;
  margin: 0 -${tokens.spacing[2]};
  
  @media (min-width: ${tokens.breakpoints.md}) {
    margin: 0 -${tokens.spacing[4]};
  }
`;

export const Col = styled.div`
  flex: ${props => props.flex || '1'};
  padding: 0 ${tokens.spacing[2]};
  
  @media (min-width: ${tokens.breakpoints.md}) {
    padding: 0 ${tokens.spacing[4]};
  }
  
  /* Responsive columns */
  ${props => props.xs && `
    flex-basis: ${(props.xs / 12) * 100}%;
    max-width: ${(props.xs / 12) * 100}%;
  `}
  
  @media (min-width: ${tokens.breakpoints.sm}) {
    ${props => props.sm && `
      flex-basis: ${(props.sm / 12) * 100}%;
      max-width: ${(props.sm / 12) * 100}%;
    `}
  }
  
  @media (min-width: ${tokens.breakpoints.md}) {
    ${props => props.md && `
      flex-basis: ${(props.md / 12) * 100}%;
      max-width: ${(props.md / 12) * 100}%;
    `}
  }
  
  @media (min-width: ${tokens.breakpoints.lg}) {
    ${props => props.lg && `
      flex-basis: ${(props.lg / 12) * 100}%;
      max-width: ${(props.lg / 12) * 100}%;
    `}
  }
`;

// Usage
<Container>
  <Row>
    <Col xs={12} md={6} lg={4}>Column 1</Col>
    <Col xs={12} md={6} lg={4}>Column 2</Col>
    <Col xs={12} md={12} lg={4}>Column 3</Col>
  </Row>
</Container>
```

---

## Documentation

### Storybook Setup

```javascript
// .storybook/preview.js
import { ThemeProvider } from '../src/ThemeProvider';
import { tokens } from '../src/tokens';

export const parameters = {
  actions: { argTypesRegex: '^on[A-Z].*' },
  controls: {
    matchers: {
      color: /(background|color)$/i,
      date: /Date$/,
    },
  },
  backgrounds: {
    default: 'light',
    values: [
      { name: 'light', value: '#ffffff' },
      { name: 'dark', value: '#121212' },
    ],
  },
};

export const decorators = [
  (Story) => (
    <ThemeProvider>
      <Story />
    </ThemeProvider>
  ),
];
```

```jsx
// Button.stories.jsx
import React from 'react';
import { Button } from './Button';

export default {
  title: 'Components/Button',
  component: Button,
  argTypes: {
    variant: {
      control: { type: 'select' },
      options: ['primary', 'secondary', 'outline', 'ghost', 'danger'],
    },
    size: {
      control: { type: 'select' },
      options: ['small', 'medium', 'large'],
    },
    disabled: {
      control: 'boolean',
    },
    fullWidth: {
      control: 'boolean',
    },
  },
};

const Template = (args) => <Button {...args} />;

export const Primary = Template.bind({});
Primary.args = {
  children: 'Primary Button',
  variant: 'primary',
  size: 'medium',
};

export const AllVariants = () => (
  <div style={{ display: 'flex', gap: '1rem', flexWrap: 'wrap' }}>
    <Button variant="primary">Primary</Button>
    <Button variant="secondary">Secondary</Button>
    <Button variant="outline">Outline</Button>
    <Button variant="ghost">Ghost</Button>
    <Button variant="danger">Danger</Button>
  </div>
);

export const AllSizes = () => (
  <div style={{ display: 'flex', gap: '1rem', alignItems: 'center' }}>
    <Button size="small">Small</Button>
    <Button size="medium">Medium</Button>
    <Button size="large">Large</Button>
  </div>
);
```

---

## Daily Quiz

### Quiz 1: Design Tokens

**Question 1:** What are design tokens and why are they important?
<details>
<summary>Answer</summary>
Design tokens are the atomic values of a design system (colors, spacing, typography, etc.). They're important because they:
- Ensure consistency across platforms
- Enable easy theme switching
- Make global changes simple (change once, apply everywhere)
- Improve collaboration between designers and developers
</details>

**Question 2:** How would you implement dark mode using design tokens?
<details>
<summary>Answer</summary>

```javascript
// Create token sets
const lightTokens = {
  backgroundColor: '#ffffff',
  textColor: '#000000',
};

const darkTokens = {
  backgroundColor: '#121212',
  textColor: '#ffffff',
};

// Apply based on theme
const theme = isDarkMode ? darkTokens : lightTokens;

// Or use CSS custom properties
document.documentElement.setAttribute('data-theme', isDarkMode ? 'dark' : 'light');
```
</details>

### Quiz 2: Accessibility

**Question 3:** What is the minimum color contrast ratio for normal text according to WCAG AA?
<details>
<summary>Answer</summary>
**4.5:1** for normal text (under 18pt or 14pt non-bold)
**3:1** for large text (18pt+ or 14pt+ bold)
</details>

**Question 4:** What's wrong with this button?
```jsx
<div onClick={handleClick}>Click me</div>
```
<details>
<summary>Answer</summary>
Multiple issues:
1. Not keyboard accessible (can't tab to it)
2. No semantic meaning (not recognized as button by screen readers)
3. Missing role attribute
4. Should use `<button>` element instead

Correct version:
```jsx
<button onClick={handleClick}>Click me</button>
```
</details>

### Quiz 3: Responsive Design

**Question 5:** What's the difference between mobile-first and desktop-first approach?
<details>
<summary>Answer</summary>
- **Mobile-first**: Start with mobile styles, add complexity for larger screens using `min-width` media queries
```css
/* Base: Mobile */
.container { width: 100%; }

/* Tablet and up */
@media (min-width: 768px) {
  .container { width: 750px; }
}
```

- **Desktop-first**: Start with desktop styles, simplify for smaller screens using `max-width` media queries
```css
/* Base: Desktop */
.container { width: 1200px; }

/* Tablet and down */
@media (max-width: 768px) {
  .container { width: 100%; }
}
```

Mobile-first is generally preferred for performance (smaller initial CSS bundle).
</details>

---

## Practice Projects

### Project 1: Build Your Own Component Library
Create a complete component library with:
- 10+ components (Button, Input, Modal, Dropdown, etc.)
- Design tokens
- Light/Dark theme support
- Storybook documentation

### Project 2: Accessible Form Builder
Build a form builder that automatically ensures:
- Proper ARIA labels
- Keyboard navigation
- Screen reader support
- WCAG AA compliance

### Project 3: Responsive Dashboard
Create a fully responsive dashboard that:
- Works on all screen sizes
- Uses CSS Grid and Flexbox
- Implements lazy loading
- Optimizes for mobile performance

---

**Previous:** [← Design Patterns](../03-design-patterns/README.md) | **Next:** [Architecture →](../05-architecture/README.md)

