<!-- Heading -->
# Elasticsearch
#### 성능
---
<!-- Content -->
키바나 그래프나 여러 query에서 주로 사용되는 aggs 중 하나는 terms aggs 일것이다.<br>
여기서 terms aggs에 사용되는 필드가 너무 데이터가 방대할 경우 burden이 될 수 있는데,<br>
eager_global_ordinals 을 통해 조금 더 나은 속도를 기대할 수 있다.<br>
Global Ordinal기능은 _최초 검색시 엘라스틱은 서수처리_ 를 진행하게 되는데, 이를 _reflash 시점에 서수처리_ 하는 방식이다.<br>
관련한 내용은 다음과 같다.<br>

[참고](https://www.elastic.co/guide/en/elasticsearch/reference/7.8/eager-global-ordinals.html)