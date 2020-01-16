# Dependencies

Here are explained the dependencies between applications:

* **blocked/is blocked by**: A task can't  be developed until the end of another task. The development of the blocked task is stopped until the blocker task is merged in master.
   * A task to *"add a new plugin to a web text editor"* is blocked by another task to *"add a web text editor"*.

* **relates to**: Two tasks can be developed in parallel, but their code may interfere. Both tasks can be deployed but there must be an integration process.
   * A task to "change HTML classes from templates" relates to another task to "implement new HTML template"