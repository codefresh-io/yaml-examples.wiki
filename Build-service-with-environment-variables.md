If you use API for building service with codefresh.yml you can specify necessary environment variables in the body request

Body request:
```json
{
   ...
   "variables":{
       "IMAGE_NAME":"image-name"
   }
}
``` 

Yml format
```yml
stepname:
  type: build
  description: Free text description
  dockerfile: path/to/Dockerfile
  image-name: owner/${{IMAGE_NAME}}
  tag: develop
  environment:
    - key=value
```
[Example codefresh.yml](https://github.com/codefresh-io/yaml-examples/blob/master/codefresh-build-2.yml)