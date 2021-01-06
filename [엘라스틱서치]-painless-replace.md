<!-- Heading -->
# Elasticsearch
#### Painless 모음
---
<!-- Content -->
```
POST nerp_poc_new2/_update_by_query
{
  "script":{
    "source":"""
ctx._source.filename = ctx._source.filename.replace('Sample) ', '')
    """
  }
}
```