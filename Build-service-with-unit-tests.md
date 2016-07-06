Yml format
```yml
unit-test-step:
  image: id-of-image
  working-directory: # Optional, by default root path
  composition-file: # Optional or path/to/compose.yml
  commands:
    - bash-command
```

[Example codefresh.yml](https://github.com/codefresh-io/yaml-examples/blob/master/codefresh-build-unit-test.yml)


