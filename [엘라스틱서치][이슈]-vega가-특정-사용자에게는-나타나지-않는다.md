<!-- Heading -->
# Elasticsearch
#### vega
---
<!-- Content -->
LGU+ 프로젝트 이슈 중, 특이했던 사항이었다.<br>
샌키 베가를 만들었는데, 특정 사용자에게는 나오고 특정 사용자에게는 나오지 않는 현상이 발생하였다.<br>
vega를 라이트로 변환도 해보고 다시 코딩해보고 했지만, 결과적으로는<br>
참조하고 있는 인덱스를 index-pattern과 맞춰주니 모든 사용자에게 잘 나타나게 되었다.<br>
asis에서는 'vr서비스사용로그-*' 부분을 인덱스패턴에 맞추지 않고, 와일드카드나 alias가 자동으로 맞춰지는 줄 알고 vr서비스사용로그 << 이렇게 작성했었다.<br>
문제는 이렇게 작성해도 나와 몇몇 사용자들에게 잘 나타났다는 사실인데, 희안한 경험이었다.<br>

![vega](https://github.com/forewalk/elastic/blob/main/Image%203.png)