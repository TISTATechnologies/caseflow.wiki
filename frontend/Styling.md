## Styling Component
Styles can be applied two ways:
- Globally
- Component-Specific

Global styles are necessary for certain things that our out of our direct control. This is how we apply styles from the [US Web Design System](https://v1.designsystem.digital.gov/components/).

In general, we should prefer to apply component-specific styles in order to:
- avoid collisions in class names
- bring greater clarity to which styles apply to which components

Traditionally, Caseflow has used the [`glamor` library](https://github.com/threepointone/glamor) to do CSS-in-JS styling. This library has ceased active development, so we will need to find a replacement. However, until that decision is made, it makes sense to continue using it.

<!-- ### CSS Modules
For component-specific styling, it is preferred to use [CSS modules](https://github.com/css-modules/css-modules). Caseflow's Webpack config is set up so that all one needs to do to use them is to put `.module` in the filename and import the file into your component.

#### Example of component-specific styling
```scss
// path/to/MyComponent/MyComponent.module.scss
.my-component { text-align: center; }
.title { color: red; }
.subhead { color: purple; }
```
```jsx
// path/to/MyComponent/MyComponent.jsx

import React from 'react';
import PropTypes from 'prop-types';
import styles from './MyComponent.module.scss';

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
``` -->