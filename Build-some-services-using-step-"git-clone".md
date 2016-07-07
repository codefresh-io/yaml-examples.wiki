  Clones a git repository to the root of the shared file system. Cloning a repo named `repo` will result in a directory `/repo` on the shared file system. This directory will from that point onwards be accessible to all following steps.  

Yml format
```yml
clone-step-name:
  working-directory: #Optional. Defaults to the root 
  type: git-clone
  repo: github.com/owner/repo
  revision: #revision of commit
  credentials: #Optional. fallback to user token
    username: subject
    password: credentials

stepname:
  type: build
  description: Free text description
  dockerfile: path/to/Dockerfile
  image-name: owner/new-image-name
  tag: develop
  working-directory: ${{clone-step-name}}

```

[Example codefresh.yml](https://github.com/codefresh-io/yaml-examples/blob/master/codefresh-build-4.yml)