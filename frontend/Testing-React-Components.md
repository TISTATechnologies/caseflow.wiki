Writing tests for React components is more complicated. We need to ensure that, given a particular set of props, the component renders consistently and accessibly. We need to ensure that user interaction results in the intended changes, either internal to the component or by triggering the expected callbacks.

The [React docs](https://reactjs.org/docs/testing.html) give a good overview of basic principles and best practices.

## Recommended Tools

- [Jest](https://jestjs.io/) — overall test runner
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) — Library for rendering and interacting with component tree / DOM
- [jest-axe](https://github.com/nickcolley/jest-axe) — a11y testing

---

## Snapshot Testing
A good rule of thumb is to add an automated snapshot test for every possible different rendering scenario for a component.

This can be done with a few lines of code:
```js
it('renders correctly', () => {
  const { container } = render(<MyComponent />);

  expect(container).toMatchSnapshot();
});

```

## Accessibility Testing
Much like with snapshots, it is a good rule to add an automated a11y test for every possible different rendering scenario for a component. This can be done fairly simply with this sort of structure:
```js
import { axe } from 'jest-axe';

it('passes a11y', async () => {
  const { container } = render(<MyComponent />);

  const results = await axe(container);

  expect(results).toHaveNoViolations();
});

```

## 

---

### React Testing Library vs Enzyme

Historically, the [Enzyme](https://enzymejs.github.io/enzyme/) library from Airbnb was the utility often used for testing React components. It provides ways to render just a portion of your component tree, select one or more elements, and act upon them. We have a number of tests in our Caseflow code base that use Enzyme. If you see any references to `mount` or `shallow`, that's a good sign these tests utilize Enzyme.

In more recent times, the [official recommendation](https://reactjs.org/docs/testing.html#tools) of the React team is to utilize [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) for testing React components. The primary reason is a [difference in philosophy](https://testing-library.com/docs/react-testing-library/migrate-from-enzyme#why-should-i-use-the-react-testing-library) between the two libraries. 

While Enzyme focuses on testing the _implementation_ of components (e.g. selecting elements by their `id` or type, for instance), React Testing Library guides one to test components in ways that mimic how a _user_ might interact with them. So for instance, instead of selecting an element by its HTML tag, you might select it by its accessibility role.

Example:

```js
// Enzyme
test('has correct welcome text', () => {
  const wrapper = shallow(<Welcome firstName="John" lastName="Doe" />)
  expect(wrapper.find('h1').text()).to.equal('Welcome, John Doe')
})

// React Testing Library
test('has correct welcome text', () => {
  render(<Welcome firstName="John" lastName="Doe" />)
  expect(screen.getByRole('heading')).toHaveTextContent('Welcome, John Doe')
})
```

This ultimately encourages writing tests that ensure that the user experience is covered (even for users using screen reader), but the exact under-the-hood implementations aren't what is important (and in fact can be changed without changing the user experience or breaking your tests).

### Refactoring Jest tests written with Enzyme to use React Testing Library
* [React Testing Library docs](https://testing-library.com/docs/react-testing-library/migrate-from-enzyme/)
* [Medium article "How to use React Testing Library to rewrite an Enzyme Component test"](https://medium.com/flatiron-labs/refactoring-an-enzyme-component-test-to-use-react-testing-library-f5c36da6716f)

[< JS Testing Overview](Frontend-Jest-Testing)