Each step is described with the format of:

Yml format
```yml
step-id:
  description: [Free-text description]
  working-directory: [ID of another step or a relative path] 
  environment:
    - key=value
  [step contents]
  on-fail:
    - command
  on-success:
    - command
  on-finish:
    - command
  fail-fast: false # default true
```

A step may be typed or untyped.

Each step is defined by an image. The step starts a container based on the specified image for the purpose of the defined operations; this container is killed once the step completes.
A typed step performs a specific task and expects a certain set of data within a certain working directory.
An untyped step runs bash commands within a certain working directory.

A working directory may be:

1. Empty - defaults to the cloned directory of the service.
2. ID of git clone step - will run the step within the cloned directory.
3. ID of any other step (option not available to git clone steps) - will run the step within the working directory of the specified.
4. Relative FS path.

Every step should support a boolean option named fail-fast (default true).
Setting the switch to false means that the step logs any error that's surfaced, but does not fail the build.

For example, providing the working directory of an untyped step with the ID of another git clone step means all the commands will run in the directory of that cloned repository.