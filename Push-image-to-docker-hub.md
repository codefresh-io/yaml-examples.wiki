## Push to Docker Registry

At the Docker registry section at the pipeline’s configuration page you can set your Docker image to be pushed to your Docker registry (private or public).
Please note, in order to push the image to your Docker registry, you shall set your Docker registry’s credential at the account management‘s integration page.

Yml format
```yml
step-name:
  type: push
  candidate: ${{build-step-name}}
  tag: latest
  registry: #Optional
  credentials: #Optional
    username: ${{username}}
    password: ${{password}}
  fail-fast: false # default true
```

[Example codefresh.yml](https://github.com/codefresh-io/yaml-examples/blob/master/codefresh-build-5.yml)