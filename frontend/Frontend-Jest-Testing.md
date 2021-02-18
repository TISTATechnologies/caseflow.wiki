## Testing JS Code Base
While it is possible to test end-to-end user experience via RSpec feature tests, we can achieve better overall coverage (along with much better performance) by supplementing those with JS-specific tests using the [Jest](https://jestjs.io/) testing framework. 

These should include (but are not necessarily limited to):
- Unit tests of utility or other functions
- Component testing that covers how a component renders, how a user might interact with it, and more

### Basic Principles
- Tests should be written in files that closely mirror the file structure of the code that is being tested. They should be nested in the same folder structure, and mirror the file names of those being tested — simply switch to `.test.js` as the file extension.

### Unit Tests
Writing utility functions is good. It allows separation of concerns, allows us to DRY out our code, and helps keeps component code lean and legible. Writing unit tests for every utility function is a way to ensure that things work as intended with the smallest, simplest footprint possible.

These tests should cover all possible use cases for a given function, and in doing so should help to encourage the writing of [pure functions](https://www.freecodecamp.org/news/what-is-a-pure-function-in-javascript-acb887375dfe/) that have a singular purpose.

Example:
```js
// app/path/to/utils.js

export const birdOnIt = (input) => `${input} with a bird`;
```

```js
// test/path/to/utils.test.js

import { birdOnIt } from 'app/path/to/utils';

describe('birdOnIt', () => {
    const input = 'foo bar';
    const output = 'foo bar with a bird';

    const result = birdOnIt(input);

    expect(result).toBe(output);
})
```

### React Component Tests
Writing tests for React components is more complicated. We need to ensure that, given a particular set of props, the component renders consistently and accessibly. We need to ensure that user interaction results in the intended changes, either internal to the component or by triggering the expected callbacks.

The [React docs](https://reactjs.org/docs/testing.html) give a good overview of basic principles and best practices.

#### Which Testing Library?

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