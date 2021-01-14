<!-- Heading -->
# Elasticsearch
#### setting
---
<!-- Content -->
keyword 필드의 default 값 중, ignore_above 셋팅이 있는데,<br>
`ignore_above: 256`<br>

256자 이상의 데이터는 검색 가능한 인버티드 인덱스에 색인하지 않는다는 의미이다.<br>
!!잠깐 그러면 인버티드 인덱스는 필드데이터, 메모리에 올라가는건가???!!
원문 자체는 저장되긴 하지만, 검색이 되지 않는 것이고,
자르게 되면 자르는데까지만 잘려서 들어오는 것이 아니라, 해당의 docu.는 아에 들어오지 않게 된다.<br>

이건 keyword의 버퍼 사이즈에 대한 한계를 정의할 때도 좋지만,<br>
예를 들어, 로그스태시 등으로 어떠한 데이터를 크롤링하여 수집할때도 자르는게 효과적일 수 있다.<br>
해당의 데이터가 검색될 필요가 없다면, 리소스 확보 부분(메모리? 디스크?)에서도 생각할 수 있을 듯하다.<br>
또한 해당의 기능이 바이트가 아닌 길이라는 것을 확인하자. 영/한 모두 길이 적용<br>

테스트 시나리오는 다음과 같다.<br>
```인덱스 생성
PUT test_jh
{"mappings":{"properties":{"test":{"type":"keyword",**"ignore_above":3**}}}}
```

```색인
POST test_jh/_doc
{"test":"가가가가"}
```

```검색
GET test_jh/_search
{"query":{"term":{"test":{"value":"가가가가"}}}}
```

물론 여기서 "가가가가"가 아닌 "가가가"로 색인한다면 검색이 가능하다.

[참조](https://www.elastic.co/guide/en/elasticsearch/reference/current/ignore-above.html)