<!-- Heading -->
# Logstash
#### java heap
---
<!-- Content -->

사실 로그스태시의 java heap 메모리를 많이 올려줄 필요는 없다.<br>
이는 ETL 진행 중에 처리할 용량만 감당할 수 있는 정도의 수준이면 되는데,<br>
메모리를 무조껀 과다하게 높이기 보다, 모니터링 후에 성능체크를 하면서 조금씩 올려주는 편이 좋다<br>

모니터링 방법:<br>
1) LS 구동 중에, status를 확인한다.<br>
`192.168.0.85:9600/_node/stats/jvm?pretty`<br>

2) ES Monitering에서 봐도 된다.<br>

[참조](https://www.elastic.co/guide/en/logstash/7.4/logstash-monitoring-ui.html)

 