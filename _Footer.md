x-pack 라이선스 활성화 때문에 고생을 좀 했는데, 위와 같이 설정했는데 
./bin/elasticsearch-setup-passwords interactive

로 실행시 아래와 같은 오류가 발생한다면, 라이선스 문제가 맞다.

Failed to determine the health of the cluster running at http://172.18.0.2:9200
Unexpected response code [503] from calling GET http://172.18.0.2:9200/_cluster/health?pretty
Cause: master_not_discovered_exception

즉, 키바나에서 라이선스를 먼저 활성화 시켜주고 나서 x-pack을 기동시켜야 순서가 맞다는 것이다.