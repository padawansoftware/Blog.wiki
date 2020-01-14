# Dependencies

Here are explained the dependencies between applications:

* **blocked/is blocked by**: A task can't  be developed until the end of another task. The development of the blocked task is stopped until the blocker task is merged in master.
* **relates to**: Two tasks can be developed in parallel, but their code may interfere. Both tasks can be deployed but there must be an integration process.