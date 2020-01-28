# Things to Avoid

### Avoid using Higher Order Components (HOCs)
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