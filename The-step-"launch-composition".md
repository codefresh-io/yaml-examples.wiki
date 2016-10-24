```
step-name:
  type: launch-composition
  environmentName: [env-name]
  composition: [compose file contents]
               -or-
               path/to/compose.yml
               -or-
               composition-name
  composition-candidates:
    [composition service contents]
    main:
      [composition service contents]
  composition-variables:
    - key=value
```

[Example](https://github.com/codefresh-io/yaml-examples/blob/master/launch-composition.yml)