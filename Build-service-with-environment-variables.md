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

[Example codefresh.yml](https://github.com/codefresh-io/yaml-examples/blob/master/codefresh-build-2.yml)