<!-- @generated with lune-cli -->

# task

Task scheduler & thread spawning

---

## Functions

### `cancel`

Stops a currently scheduled thread from resuming.

### `defer`

Defers a thread or function to run at the end of the current task queue.

### `delay`

Delays a thread or function to run after `duration` seconds.

### `spawn`

Instantly runs a thread or function.

If the spawned task yields, the thread that spawned the task
will resume, letting the spawned task run in the background.

### `wait`

Waits for the given duration, with a minimum wait time of 10 milliseconds.
