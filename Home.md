# Examples codefresh.yml 

## Using API for build service with codefresh.yml

Post request:  https://g.codefresh.io/api/workflow/{repoOwner}/{repoName}/file

Header: X-Access-Token, Content-Type:application/json

Body: 
```json
{
   "branch":"name of the branch",
   "revision":"revision of commit",
   "variables":{
       "KEY":"VALUE"
   }
}
```

