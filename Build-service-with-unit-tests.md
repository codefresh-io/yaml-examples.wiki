Yml format
```yml
untyped-step:
  image: id-of-image
  working-directory: # Optional, by default root path
  environment:
    - key=value
  commands:
    - bash-command
```

[Example codefresh.yml](https://github.com/codefresh-io/yaml-examples/blob/master/codefresh-build-unit-test.yml)


