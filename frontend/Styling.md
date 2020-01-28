## Styling Component
Styles can be applied two ways:
- Globally
- Component-Specific

Global styles are necessary for certain things that our out of our direct control. This is how we apply styles from the [US Web Design System](https://v1.designsystem.digital.gov/components/).

In general, we should prefer to apply component-specific styles in order to:
- avoid collisions in class names
- bring greater clarity to which styles apply to which components

#### Example of component-specific styling
```scss
// path/to/MyComponent/MyComponent.scss
.my-component { text-align: center; }
.title { color: red; }
.subhead { color: purple; }
```
```jsx
// path/to/MyComponent/MyComponent.jsx

import React from 'react';
import PropTypes from 'prop-types';
import styles from './MyComponent.scss';

export const MyComponent = ({title, subhead}) => (
  <div className={styles.myComponent}>
    <h1 className={styles.title}>{title}</h1>
    <h3 className={styles.subhead}>{subhead}</h3>
  </div>
);
MyComponent.propTypes = {
  title: PropTypes.string,
  subhead: PropTypes.string
}
```