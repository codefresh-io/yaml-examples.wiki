Complex commands should be places in a block that takes the string "as is"

```yml
commands:
  - >-
   very very long command
continuation of this command
```
[Example codefresh.yml](https://github.com/codefresh-io/yaml-examples/blob/master/codefresh-build-complex-command)