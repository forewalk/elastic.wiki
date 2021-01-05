<!-- Heading -->
# Kibana
#### url
---
<!-- Content -->
kibana에서 사용하는 여러 APIs의 url 정보<br>

1. filter 처리 url 예시<br>
```
_a=(filters:!(('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'464a6ee0-d612-11ea-8cd4-439fdd3a20c8',key:source,negate:!f,params:(query:개인),type:phrase),query:(match_phrase:(source:개인))),('$state':(store:appState),meta:(alias:!n,disabled:!f,index:'464a6ee0-d612-11ea-8cd4-439fdd3a20c8',key:target,negate:!f,params:(query:'내 가입정보'),type:phrase),query:(match_phrase:(target:'내 가입정보')))))
```
 
```
_a=
(filters:!
((
'$state':(store:appState),
meta:(alias:!n,disabled:!f,index:'464a6ee0-d612-11ea-8cd4-439fdd3a20c8',key:source,negate:!f,params:(query:개인),type:phrase),
query:(match_phrase:(source:개인)
)),
```
```
(
'$state':(store:appState),
meta:(alias:!n,disabled:!f,index:'464a6ee0-d612-11ea-8cd4-439fdd3a20c8',key:target,negate:!f,params:(query:'내 가입정보'),type:phrase),
query:(match_phrase:(target:'내 가입정보')
)
))
)
```

2. 탑메뉴와 space 메뉴 보이는 설정<br>
`embed=true`<br>

3. 시간 설정
`_g=(time:(from:now-30d,to:now))`<br>

예를들면, 아래와 같습니다.<br>
`http://localhost:15601/app/kibana#/discover?_g=(time:(from:now-30d,to:now))&_a=(columns:!(_source),index:'12b5ba30-c659-11ea-b0bc-e5472a1a1150',interval:auto)&embed=true`<br>

desc. {kibana_url}/s/{space이름}/kibana#/discover?{index_pattern_id}+embed=true&_g=(time:(from:now-30d,to:now)) 옵션의 경우 시간 from~t
