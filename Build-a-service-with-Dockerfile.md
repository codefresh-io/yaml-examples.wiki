### Build a Docker image.
Described with the format of:
```yml
stepname:
  type: build
  description: Free text description
  dockerfile: path/to/Dockerfile
  image-name: owner/new-image-name
  tag: develop
```

[Example codefresh.yml](https://github.com/codefresh-io/yaml-examples/blob/master/codefresh-build-1.yml)