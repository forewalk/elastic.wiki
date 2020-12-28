<!-- Heading -->
# Elasticsearch
#### ILM
---
<!-- Content -->
ES 7.9? 7.10? 이정도 부터 _data_stream이라는 API가 관련내용을 대체하는 듯 하면서<br>
분리가 된 듯한 느낌인데, current 버전에서도 이게 되는지는 테스트를 한번 더 해볼 필요는 있을 듯하다.<br>
시나리오는 다음과 같다.<br>
ilm 정책을 생성한 후 > ilm정책을 셋팅한 template를 생성한다 > 템플릿 패턴에 맞는 인덱스를 생성한 후(알리아스를 함께 생성) > 데이터를 색인 > 데이터를 확인한다<br>
##### ilm 정책 생성
```elasticsearch
PUT _ilm/policy/testilm
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_age": "10m",
            "max_docs": 100
          }
        }
      }
    }
  }
}
```

#####

<!-- Link -->
참조

[ES 듀토리얼](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started-index-lifecycle-management.html)


