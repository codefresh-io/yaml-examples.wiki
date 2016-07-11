Yml format
```yml
unit-test-step:
  image: id-of-image
  working-directory: # Optional, by default root path
  composition-file: # path/to/compose.yml - Not implemented yet.
  environment:
    - key=value
  commands:
    - bash-command
```

[Example codefresh.yml](https://github.com/codefresh-io/yaml-examples/blob/master/codefresh-build-unit-test.yml)


