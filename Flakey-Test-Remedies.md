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