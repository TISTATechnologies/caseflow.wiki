Remedies for common pitfalls that can cause flakey tests.
Also check out [[Testing Best Practices]].

## find vs. find_all

In `spec/feature/queue/colocated_task_queue_spec.rb`:
```diff
-      page.find_all("table#case-timeline-table button", text: view_text).each(&:click)
+      page.find("table#case-timeline-table button", text: view_text).click
       expect(page).to have_content("INSTRUCTIONS FROM VLJ", wait: 15)
```

`find_all` will not fail if it finds no matching element. If it finds no matching element, it has nothing to click to open. So, if the page does not load right away, we won't actually open the task instructions, which is the reason we were seeing a flake. By changing this to `find`, we wait until the "View instructions" element is loaded, then click it.

## let vs. before

Prefer using `let` fixture to setup test data to `before` since `before` is always run.

```diff
before do
  organization.add_user(organization_user)
  User.authenticate!(user: organization_user)
-   create_list(:privacy_act_task, unassigned_count, :in_progress, assigned_to: organization)
-   create_list(:privacy_act_task, assigned_count, :on_hold, assigned_to: organization)
end

+ let!(:unassigned_tasks) do
+   privacy_tasks = create_list(
+     :privacy_act_task, unassigned_count / 2,
+     :in_progress,
+     assigned_to: organization
+   )
+   translation_tasks = create_list(
+     :translation_task,
+     translation_task_count,
+     :in_progress,
+     assigned_to: organization
+   )
+   privacy_tasks + translation_tasks
+ end
```
More details described in [this StackOverflow answer](https://stackoverflow.com/questions/5974360/rspec-what-is-the-difference-between-let-and-a-before-block) and [this article](https://dzone.com/articles/rspec-let-vs-before).

### Using `let!` outside context

We should be wary of `let!(:foo)` outside of any context scoping, particularly at the start of a file. That means the factory will _always_ be instantiated.

In this case, we need to define the before block before anything else, so that the time is frozen before any factories are called.

The bug was the order in which we declared let! vs before at the top of a file. The before was executing after the let!.
https://github.com/department-of-veterans-affairs/caseflow/pull/13085/files#diff-7de594cd05a73f5334aad3c44048c1f0R3-R14

```diff
describe Appeal, :all_dbs do
  include IntakeHelpers

-  let!(:appeal) { create(:appeal) }

  before do
    Timecop.freeze(Time.utc(2019, 1, 1, 12, 0, 0))
  end

+  let!(:appeal) { create(:appeal) } # must be *after* Timecop.freeze

  context "includes PrintsTaskTree concern" do
    context "#structure" do
      let!(:root_task) { create(:root_task, appeal: appeal) }
```
