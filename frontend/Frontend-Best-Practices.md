## Frontend (React) Best Practices
There is no single "correct" way to do React development. Over the years, the community has adopted a series of best practices. We've seen the rise and fall of HOCs (Higher Order Components), the introduction of multiple versions of a context API, the rise of hooks, and more. The overall trajectory, however, is towards giving developers more tools to build more powerful, performant applications while minimizing boilerplate and effort.

The Caseflow code base itself shows a swath of this history. Most components were written to the best practices of their day, and still should be fully functional. There is no need to immediately go through and update all the old components, but one should adopt current best practices as much as possible when building new components or when refactoring/rewriting old ones.

## Contents
* [Basic Principles](Frontend-Basic-Principles)
  * [Build Concise, Readable Components that are Function-Specific](Frontend-Basic-Principles--Concise-Components)
  * [Separate Data-Related Logic from Presentation Logic](Frontend-Basic-Principles--Separate-Data-Presentation)
  * [Maximize Reusability](Frontend-Basic-Principles--Maximize-Reusability)
* [Functional vs Class Components](Functional-vs-Class-Components)
* [Directory Structure](Frontend-Directory-Structure)
* [Styling](Styling)
* [Application State](Frontend-Application-State)
* [Form Management](Frontend-Form-Management)
* [Storybook](Documenting-React-Components-with-Storybook)
* [Testing](./Frontend-Jest-Testing)
* [Things to Avoid](Frontend-Things-to-Avoid)
* [Accessibility](../Accessibility)

### Other Links
* 🗂 [Frontend Working Group Folder](https://drive.google.com/drive/folders/1JFPk89OlrvL2uPMRiAV-TPZUIj1EEwg2)
* 📌 [Caseflow Style Guide](https://www.caseflowdemo.com/styleguide)
* 📌 [Storybook](https://www.caseflowdemo.com/storybook/?path=/story/commons-introduction--page)
* 📌 [Outdated Dependencies](https://docs.google.com/spreadsheets/d/1vvFosIUqEf4ekdhUq7aV4e_h7-gTmGn1cNjKWJe_KUQ/edit?pli=1#gid=0&fvid=625855751)
