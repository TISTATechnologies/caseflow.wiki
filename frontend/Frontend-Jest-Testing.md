While it is possible to test end-to-end user experience via RSpec feature tests, we can achieve better overall coverage (along with much better performance) by supplementing those with JS-specific tests using the [Jest](https://jestjs.io/) testing framework. 

These should include (but are not necessarily limited to):
- [Unit tests](Testing-Javascript-Functions) of utility or other functions
- [Component testing](Testing-React-Components) that covers how a component renders, how a user might interact with it, and more

## Basic Principles
- Tests should be written in files that closely mirror the file structure of the code that is being tested. They should be nested in the same folder structure, and mirror the file names of those being tested — simply switch to `.test.js` as the file extension.

## Replacing Karma Tests with Jest
There are approximately 50 remaining Karma tests to be phased out with Jest capture in the following [**spreadsheet**](https://docs.google.com/spreadsheets/d/1kssRKvecfLFMpKeJsNQKhZxsXTQPJehQ4J6Ty2n7Me8/edit#gid=0)

