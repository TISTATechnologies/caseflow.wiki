### Build Concise, Readable Components that are Function-Specific
Always aim to make it readily obvious as to the purpose and functionality of a particular component. Components should have descriptive names (always capitalize component names and their respective file names), and should be as short as possible to perform a given piece of work. If a particular component gets too large or complex to readily grasp its functioning, it should likely be split into multiple smaller components.

### Separate Data-Related Logic from Presentation Logic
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

### Aim to Maximize Reusability
As always, aim to follow DRY (Don't Repeat Yourself) principles. Whenever building new components, consider how they might be used in multiple contexts, and how you might build them to be modular and reusable. For instance, instead of building separate components for every form field on every form, we might build a `TextField` component that handles the presentation/styling that is common for all <input> and <label> combos for our particular design system. 

However, it's [possible to go too far](https://www.youtube.com/watch?v=TqfbAXCCVwE) in abstraction, resulting in a mix of internal dependencies that make it difficult to change one section of the application without possibly negatively affecting another. DRY is a principle, not a dogma.

### Directory Structure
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