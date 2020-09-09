This class represents an AWS API Gateway

```
from sammy import API

a = API(StageName='dev',DefinitionUri='s3://your-bucket/your-swagger.yml',
    CacheClusterEnabled=False,CacheClusterSize=None,Variables={'SOME_VAR':'test'})
```

## Updated Properties:
* AutoPublishAlias: _String_
* AutoPublishCodeSha256: _String_
* DeploymentPreference: _DeploymentPreference_
* EventInvokeConfig: _EventInvokeConfiguration_
* FileSystemConfigs: _List_
* InlineCode: _String_
* PermissionsBoundary: _String_
* ProvisionedConcurrencyConfig: _ProvisionedConcurrencyConfig_
* VersionDescription: _String_