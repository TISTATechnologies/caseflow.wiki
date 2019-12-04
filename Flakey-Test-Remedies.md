Remedies for common pitfalls that can cause flakey tests.

## find vs. find_all

In `spec/feature/queue/colocated_task_queue_spec.rb`:
```diff
-      page.find_all("table#case-timeline-table button", text: view_text).each(&:click)
+      page.find("table#case-timeline-table button", text: view_text).click
```

`find_all` will not fail if it finds no matching element. If the page does not load right away, we won't actually open the task instructions, which I believe was causing the flake on the line below. By changing this to `find`, we wait until the "View instructions" element is loaded, then click it.
