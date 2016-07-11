Yml format
```yml
step-name:
  type: build
  description: Free text description
  dockerfile: path/to/Dockerfile
  image-name: owner/new-image-name
  tag: develop
  base-image: owner/image-name
```

[Example codefresh.yml](https://github.com/codefresh-io/yaml-examples/blob/master/codefresh-build-base-image.yml)