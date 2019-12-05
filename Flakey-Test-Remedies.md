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
