### What is Storybook? Why is it useful?
[Storybook](https://storybook.js.org/) is an open source tool for developing UI components in isolation. It allows us to document and demo our frontend React components separate from their normal place within the Caseflow application. 

This means we can show both core UI components (such as buttons, tables, form fields, etc) as well as individual portions of a particular Caseflow page without needing to know the detailed steps to get to it in the application and without the need for a fully populated Redux store, for instance.

### How to run Storybook from development environment
First, ensure you have the latest dependencies by running `yarn install` from the caseflow/client folder. Then you can launch Storybook by running `yarn storybook`. This will compile the stories, start a local server, and open a browser window to the Caseflow Storybook page. This local process supports hot module reload (HMR) so changes that you make to stories (or other components) will be instantly reflected.

### Multiple ways to write a story
Storybook supports [writing stories](https://storybook.js.org/docs/basics/writing-stories/) in multiple formats:
- [Component Story Format](https://storybook.js.org/docs/formats/component-story-format/) (CSF)
- [MDX](https://storybook.js.org/docs/formats/mdx-syntax/), which mixes Markdown and JSX stories
- Legacy "storiesOf" format (many examples on the web use this, but the newer formats are now preferred)

The CSF format is written in pure JavaScript, and is pretty straightforward. The MDX format unlocks much richer and more customizable options for writing documentation. It is even possible to [use both for the same components](https://github.com/storybookjs/storybook/blob/next/addons/docs/docs/recipes.md#csf-stories-with-mdx-docs), writing basic stories in CSF and more complex documentation using MDX.

### Where to write the stories
For Caseflow, we have set up Storybook to look for stories in two places:
- inline alongside the component that is being documented (most cases)
- within the `client/stories` folder (certain special cases)

In either case, stories should generally be in the form of `ComponentName.stories.js` (for CSF) or `ComponentName.stories.mdx` (for MDX). It will ignore files without ".stories" in the filename.

While most stories should be written in the same folder as the component being documented, we use the `client/stories` folder for a few special cases where that would not make sense:
- documenting components from outside the main repo (such as those from `caseflow-frontend-toolkit`)
- pure documentation or stories that don't line up with a particular existing component (things like our introduction text, typography, colors, etc)