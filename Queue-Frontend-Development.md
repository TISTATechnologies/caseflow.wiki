
### Definitions
* ["task actions"](Tasks#what-are-task-actions)

### Relevant files
* `task_action_repository.rb`
  - referenced by `func` of actions in TASK_ACTIONS.json 
  - defines a configuration used by QueueFlowModal.jsx
    + `modal_title`, `modal_body`
    + `type`: Task name
    + `options`: provided in dropdown menu in the modal
    + `selected`: initial selection in dropdown menu
    + `modal_selector_placeholder`: placeholder text for dropdown menu
    + `redirect_after`: redirect path after submit is pressed and there's no error 
    + `value`: used by QueueApp.jsx to route a URL to a modal component
    + custom configurations: `back_to_hearing_schedule`
* QueueFlowModal.jsx
  - modal window that pops up when a user selects a task action from the dropdown (in the Case Details page of an appeal)
  - Many modals simply feed `props` to QueueFlowModal in order to configure `submit`, `success`, `pathAfterSubmit`, `validateForm`, `button`, `reloadPageAfterSubmit` etc.
  - Some `props` also come from the Redux state, e.g., the `success` and `error` messages.
* QueueLoadingScreen.jsx
  - used to (potentially) load queues: `queueConfig`, `fetchAllAttorneys`, `fetchAmaTasksOfUser`, `loadAttorneys`
  - sets common Redux `state.ui` properties, e.g. `userId`, `userRole`
* app/controllers/tasks_controller.rb
  - Update `TASK_CLASSES_LOOKUP` if a new task type is to be created via the `TaskController`. These task types are sent to the frontend via TaskActionRepository's `type` or `options` parameters.
  - The controller calls `task.update_from_params` so the new task model should implement `update_from_params` or `update_with_instructions`. 

### Available actions
* An appeal's case detail pages shows available actions for the logged-in user.
* A task defines `available_actions` which references constants in TASK_ACTIONS.json.
* `TaskActionHelper` build a hash of available actions by returning the TASK_ACTIONS constants or [calling `func`](https://github.com/department-of-veterans-affairs/caseflow/blob/cfe6228b5050b2734d35d4b47ac4fe5fb70d9d58/app/helpers/task_action_helper.rb#L7).
* A task calls `TaskActionHelper.build_hash` [to create the list of available actions](https://github.com/department-of-veterans-affairs/caseflow/blob/761e76a628fb5b5a2ea322755d51133d8e33ffe8/app/models/task.rb#L268).
* The logic to determine available actions is sometimes defined in `task_action_repository.rb` and other times [in the task itself](https://github.com/department-of-veterans-affairs/caseflow/blob/a167f15862c8f20642d1e0f23192220eac6f3a0b/app/models/tasks/judge_decision_review_task.rb#L12).

### Redux state

Ever see this in React components: `export default (connect(mapStateToProps, mapDispatchToProps)(QueueLoadingScreen))`. Here's what it's used for:

* `mapStateToProps` maps Redux `state` to the component's `props`
  - it calls functions like `getTasks` and `taskById` (defined in `selectors.js`)
* `mapDispatchToProps` maps results of functions (defined in `uiActions.js`) to `props` and Redux `state`
  - functions like `setUserId` and `fetchAllAttorneys`
  - The functions can be called within the file to update the `state` and hence the page.
  - These functions return an object with `type` being the *Redux action* (defined in `uiConstants.js`) and `payload` being the thing to be added to `props`.

Reducers are defined in `uiReducer.js` and are keyed off *Redux action* `type` and do the actual update to the Redux `state`.
* When are these reducers called?

Selectors are defined in `selectors.js` and are what we use to read and filter through the Redux `state`.  Here's a [quick article](https://medium.com/@matthew.holman/what-is-a-redux-selector-a517acee1fe8) with more on what selectors are and why we use them.

### React Component Trees for reference

(Rough) React component tree for Case Details page
* Queue
  - ReduxBase
    * QueueApp.jsx
      - CaseDetailsLoadingScreen.jsx
        - SomeCustomModal.jsx (e.g., AssignToView.jsx)
          - QueueFlowModal.jsx

(Rough) React component tree for Judge Case Assignment page
* Queue
  - ReduxBase
    * QueueApp.jsx
      - QueueLoadingScreen.jsx
        + JudgeAssignTaskListView.jsx

### Routes

Let's track how `:user_id` is propagated to components:

Route [`/queue/:user_id(*rest)(.:format)`](https://github.com/department-of-veterans-affairs/caseflow/blob/dbd12673ccf72aea3b8f51af7e6e5440b273837e/config/routes.rb#L232) is handled by
* [`app/controllers/legacy_tasks_controller.rb`](https://github.com/department-of-veterans-affairs/caseflow/blob/0be2c8d52f1458db7b7ac56f0fe491bc67861378/app/controllers/legacy_tasks_controller.rb#L16)
  * which is an ApplicationController (which sets [`current_user`](https://github.com/department-of-veterans-affairs/caseflow/blob/25c78d144e79182c43c5d2d0eb21c1cd8e3b7093/app/controllers/application_controller.rb#L81) based on the authenticated logged-in user)

If the request is for `html`, then controller will [`render "queue/index"`](https://github.com/department-of-veterans-affairs/caseflow/blob/0be2c8d52f1458db7b7ac56f0fe491bc67861378/app/controllers/legacy_tasks_controller.rb#L24), which is provided by
* app/views/queue/index.html.erb which 
  * sets [`props.userId`](https://github.com/department-of-veterans-affairs/caseflow/blob/fb9fe5f54b392f28d54ec58274a0bd95a9f82211/app/views/queue/index.html.erb#L4) based on the `current_user`;
  * forwards the `props` to children React components, including `QueueApp.jsx`;
  * and loads React component generator called `Queue`, which:
    * is defined in [`client/app/queue/index.jsx`](https://github.com/department-of-veterans-affairs/caseflow/blob/5fc7d88144b0003e17daed97d1cacfd5977973e0/client/app/queue/index.jsx#L10)
    * and wraps `client/app/queue/QueueApp.jsx` in a `ReduxBase` that [sets up the Redux store](https://github.com/department-of-veterans-affairs/caseflow/blob/5fc7d88144b0003e17daed97d1cacfd5977973e0/client/app/queue/index.jsx#L9) with [`initialState`](https://github.com/department-of-veterans-affairs/caseflow/blob/c690d641ea4ca7f14757b5168b2e76aff3a78ec2/client/app/queue/reducers.js#L20)

`QueueApp.jsx` feeds the props (including `userId`) to other React components.

`QueueLoadingScreen.jsx` sets [`ui.loadedUserId`](https://github.com/department-of-veterans-affairs/caseflow/blob/8909999ce5c7cd133722d9cb3349ca9aca334bf2/client/app/queue/uiReducer/uiReducer.js#L153) in the Redux store based on `props.userId`.

### How are alerts displayed in Queue pages? 
(Or how to trigger the display of an alert there?)

Success messages are typically shown with the [showSuccessMessage](https://github.com/department-of-veterans-affairs/caseflow/blob/1b73b88bcc16369d848dae509d441e326d4ce030/client/app/queue/uiReducer/uiActions.js#L38-L43) ui action. Same for [errors](https://github.com/department-of-veterans-affairs/caseflow/blob/1b73b88bcc16369d848dae509d441e326d4ce030/client/app/queue/uiReducer/uiActions.js#L23-L28). Most components will [check the redux store](https://github.com/department-of-veterans-affairs/caseflow/blob/aea0b24b8e570af5b5548a1374d82cc2ca64f7ff/client/app/queue/AssignedCasesPage.jsx#L146-L164) to [show any error messages](https://github.com/department-of-veterans-affairs/caseflow/blob/aea0b24b8e570af5b5548a1374d82cc2ca64f7ff/client/app/queue/AssignedCasesPage.jsx#L87-L89) that are present. 
A lot of components will use the [requestSave](https://github.com/department-of-veterans-affairs/caseflow/blob/bc509ada6c1ad02896f30a29a5513eeb2e1add67/client/app/queue/AssignToView.jsx#L99) ui action which handles sending a request to the backend and [dispatching the success message](https://github.com/department-of-veterans-affairs/caseflow/blob/1b73b88bcc16369d848dae509d441e326d4ce030/client/app/queue/uiReducer/uiActions.js#L103) if it was provided, or an [error](https://github.com/department-of-veterans-affairs/caseflow/blob/1b73b88bcc16369d848dae509d441e326d4ce030/client/app/queue/uiReducer/uiActions.js#L106) if the request fails.

Error and success messages are stored in `state.ui.messages.error`  and `state.ui.messages.success` respectively.

You may also want to subsequently clear the alert from the redux state by using something like [resetSuccessMessages](https://github.com/department-of-veterans-affairs/caseflow/blob/fbaefa649964252d2c27311ae433440fd345f087/client/app/queue/uiReducer/uiActions.js#L34)


### Useful Links
Below are pages within the greater Caseflow wiki related to Frontend development

  * [Frontend Application State](https://github.com/department-of-veterans-affairs/caseflow/wiki/Frontend-Application-State)
  * [Frontend Basic Principles](https://github.com/department-of-veterans-affairs/caseflow/wiki/Frontend-Basic-Principles)
  * [Frontend Best Practices](https://github.com/department-of-veterans-affairs/caseflow/wiki/Frontend-Best-Practices)
  * [Frontend Directory Structure](https://github.com/department-of-veterans-affairs/caseflow/wiki/Frontend-Directory-Structure)
  * [Frontend Things to Avoid](https://github.com/department-of-veterans-affairs/caseflow/wiki/Frontend-Things-to-Avoid)