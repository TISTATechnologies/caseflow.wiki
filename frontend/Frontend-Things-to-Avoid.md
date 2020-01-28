### Avoid Using Higher Order Components (HOCs)
Higher order components obscure application logic and data and can make components harder to reason about. Consider refactoring components to take additional props rather than wrapping components to add new props / functionality.

### Avoid Defining Components via Class Methods
```jsx
// do this
const StatelessComponent = () => (
  <div></div>
);

// not this
class StatefulComponent extends React.Component {
  getStatelessComponent = () => (
    <div></div>
  )
}
```

### Avoid Using Glamor for CSS Styles
In the past, many Caseflow components used [Glamor](https://github.com/threepointone/glamor) to apply styling. This is a CSS-in-JS solution that allows for styles to be applied to components without the chance of conflicting class names. While it currently still works, Glamor largely has not had an update for 3+ years, and one can better accomplish the goal of conflict-free component-specific styles by using [CSS Modules](https://github.com/department-of-veterans-affairs/caseflow/wiki/Styling#css-modules).