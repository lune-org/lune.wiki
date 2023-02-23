<!-- @generated with lune-cli -->

# process

Current process & child processes

---

## Properties

### `arch`

The architecture of the processor currently being used.

Possible values:

* `"x86_64"`
* `"aarch64"`

### `cwd`

The current working directory in which the Lune script is running.

### `os`

The current operating system being used.

Possible values:

* `"linux"`
* `"macos"`
* `"windows"`

---

## Functions

### `exit`

Exits the currently running script as soon as possible with the given exit code.

Exit code 0 is treated as a successful exit, any other value is treated as an error.

Setting the exit code using this function will override any otherwise automatic exit code.

### `spawn`

Spawns a child process that will run the program `program`, and returns a dictionary that describes the final status and ouput of the child process.

The second argument, `params`, can be passed as a list of string parameters to give to the program.

The third argument, `options`, can be passed as a dictionary of options to give to the child process.
Refer to the documentation for `ProcessSpawnOptions` for specific option keys and their values.
