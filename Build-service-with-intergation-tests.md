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

[Example codefresh.yml]()