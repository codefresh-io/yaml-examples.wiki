Yml format
```yml
integration-tests:
  type: composition
  image: alpine
  working-directory: ${{clone-step-name}} # Optional
  composition-file: path to composition.yml
  commands:
    - bash-command
```

[Example codefresh.yml](https://github.com/codefresh-io/yaml-examples/blob/master/codefresh-build-integration-test.yml)