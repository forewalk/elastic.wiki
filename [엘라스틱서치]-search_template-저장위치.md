<!-- Heading -->
# Elasticsearch
#### search
---
<!-- Content -->
search_template의 경우 따로 index가 없고 metadata에 쌓인다.<br>
아래의 명령어로 template script를 확인할 수 있다.<br>

`GET _cluster/state/metadata?pretty&filter_path=**.stored_scripts`
