## Build Concise, Readable Components that are Function-Specific
Always aim to make it readily obvious as to the purpose and functionality of a particular component. Components should have descriptive names (always capitalize component names and their respective file names), and should be as short as possible to perform a given piece of work. If a particular component gets too large or complex to readily grasp its functioning, it should likely be split into multiple smaller components.

## Separate Data-Related Logic from Presentation Logic
When tasked with creating new functionality, consider the division of concerns between data management and the elements that will be shown on screen. Rather than having a single large component that handles everything, we want to write two different types of components:
1. Stateful "container" components that handle data loading and management
2. Stateless presentational components that render output based solely upon their props

#### Example
```jsx
// This is where we would maintain state, make calls to the API or the Redux store, etc
const MyContainerComponent = () => {
  const [state, setState] = useState({foo: 'value1', bar: 'value2});

  return <PresentationalComponent foo={state.foo} bar={state.bar} />
}

// Given the same props, this component will always render the same output
const MyPresentationalComponent = ({foo, bar}) => {
  return (<div><h1>{foo}</h1><p>{bar}</p></div>);
}
```

## Aim to Maximize Reusability
As always, aim to follow DRY (Don't Repeat Yourself) principles. Whenever building new components, consider how they might be used in multiple contexts, and how you might build them to be modular and reusable. For instance, instead of building separate components for every form field on every form, we might build a `TextField` component that handles the presentation/styling that is common for all <input> and <label> combos for our particular design system. 

However, it's [possible to go too far](https://www.youtube.com/watch?v=TqfbAXCCVwE) in abstraction, resulting in a mix of internal dependencies that make it difficult to change one section of the application without possibly negatively affecting another. DRY is a principle, not a dogma.

## Directory Structure
Some principles to follow:
- Every component gets its own file(s)  
Except in very limited cases, a given file shouldn't contain more than one component
- All files related to a given component go in a single folder  
It is common to have multiple files (tests, styles, reducers, stories, etc) that pertain to a given component; these should all be grouped into a single folder matching the component name
- Group components by module/section  
A flat file structure (e.g. putting everything into a single ```/components``` folder) can quickly get cumbersome. Instead, it is helpful to group components by module/function. 

#### Example
```
└── client
    ├── app
    │   ├── index.js
    │   └── <app_name>
    │       ├── index.js
    │       ├── routes.js
    │       ├── constants.js
    │       ├── reducers.js
    │       ├── components
    │       │   ├── index.js
    │       │   ├── Component1.js
    │       │   └── Component2
    │       │       ├── Component2.js
    │       │       ├── Component2.stories.js
    │       │       ├── Component2.test.js
    │       │       └── Component2.scss
    │       └── module1
    │           └── moduleSpecificRoutes.js
    │           └── page1
    │               ├── Page1ContainerComponent.js
    │               ├── reducers.js
    │               ├── actions.js
    │               ├── constants.js
    │               └── Page1SpecificPresentationComponent1
    │                   └── Page1SpecificPresentationComponent1.js
    │                   └── Page1SpecificPresentationComponent1.scss
    ├── components
    ├── utils
    └── constants
```

## Functional/Hook-Based vs Class-Based Components
In general, we should favor function-based components that use [React Hooks](https://reactjs.org/docs/hooks-intro.html) as needed rather than traditional class-based components. While there is nothing inherently wrong with class-based components (and there are no plans to do away with them), functional components tend to be more concise and help lead us to smaller, function-specific files. 

In the past, one had to choose class-based components if one needed to maintain state, perform side effects, or access shared context. Those restrictions no longer apply with the introduction of React Hooks.

Instead of:
```jsx
import React from 'react';

class Example extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      count: 0
    };
  }

  render() {
    return (
      <div>
        <p>You clicked {this.state.count} times</p>
        <button onClick={() => this.setState({ count: this.state.count + 1 })}>
          Click me
        </button>
      </div>
    );
  }
}

```

We can write the same as a more concise functional component using the `useState` hook:
```jsx
import React, { useState } from 'react';

function Example() {
  // Declare a new state variable, which we'll call "count"
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

In addition to the [useState](https://reactjs.org/docs/hooks-state.html) hook, you can utilize the [useEffect](https://reactjs.org/docs/hooks-effect.html) hook to perform side effects (such as performing API requests, etc). The `useEffect` hook in large part performs the roles of the `componentDidMount`, `componentDidUpdate`, and `componentWillUnmount` lifecycle methods of class components. 

Hooks can also be used for both [React Router](https://reacttraining.com/react-router/web/api/Hooks) and [React Redux](https://react-redux.js.org/api/hooks).

## Application State & Component Communication
There are multiple ways that components can store & access state and the data that they need to perform their functions. While it's tempting to think that there might be a one-size-fits-all approach, each has their own strengths and weaknesses.

### Stateful Container Passes Props to Presentational Component
The parent/container component maintains state (using `this.setState` for classes and the `useState` hook for functional components), and passes whatever portions of that are needed as props to their child components. This unidirectional flow is simple and straightforward, but can get cumbersome as the hierarchy grows. 

### Redux
Caseflow uses [React Redux](https://react-redux.js.org/) to store global application state. This is particularly useful for storing data that needs to be accessed in completely separate parts of the application (such as accessing the currently logged-in user), but accessing it is often more complicated than is needed for most simple uses cases. One should resist using it until placing something in global state seems definitively better than simpler alternatives.

It should be noted that React Redux also now [supports the use of hooks](https://react-redux.js.org/api/hooks) for functional components.

### React Context API
The [Context API](https://reactjs.org/docs/context.html) is primarily useful when one needs to access a particular set of data from multiple components at different levels within a single hierarchy. Essentially one can establish a state using [React.createContext](https://reactjs.org/docs/context.html#reactcreatecontext) at a particular level (designated by a [Context.Provider](https://reactjs.org/docs/context.html#contextprovider) of the component tree. This shared state can then be accessed by any component nested anywhere below that in the component tree. This is done via use of a [Context.Consumer](https://reactjs.org/docs/context.html#contextconsumer) component, or the [useContext](https://reactjs.org/docs/hooks-reference.html#usecontext) hook.

This is a good way to share state between multiple components that exist more than one layer apart in the component tree, or between sibling components (which can not pass props to each other). Choose this over using Redux if the stateful data you need to use is not needed at a global/application scale.

## Styling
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

## Other Conventions
#### Avoid using Higher Order Components (HOCs)
Higher order components obscure application logic and data and can make components harder to reason about. Consider refactoring components to take additional props rather than wrapping components to add new props / functionality.

#### Avoid Defining Components via Class Methods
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