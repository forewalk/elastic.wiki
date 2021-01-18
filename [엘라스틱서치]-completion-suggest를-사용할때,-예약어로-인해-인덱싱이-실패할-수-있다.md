<!-- Heading -->
# Elasticsearch
#### suggest
---
<!-- Content -->

completion suggest 매핑을 사용할 때,<br>

`This value cannot contain the following UTF-16 control characters: \u0000 (null) \u001f (information separator one) \u001e (information separator two)`<br>

위의 세가지는 예약어로 잡혀있어, 쿼리 인덱싱할 때, 해당의 코드가 있다면 인덱싱에 실패할 수 있다.<br>

[샘플] LS LOGs<br>
```
[2019-12-17T13:26:14,004][WARN ][logstash.outputs.elasticsearch][main] Could not index event to Elasticsearch. {:status=>400, :action=>["index", {:_id=>"49956", :_index=>"dmap_map_nation_datamap_open_20191217", :_type=>"_doc", :routing=>nil}, #<LogStash::Event:0x286dadf7>], :response=>{"index"=>{"_index"=>"dmap_map_nation_datamap_open_20191217", "_type"=>"_doc", "_id"=>"49956", "status"=>400, "error"=>{"type"=>"mapper_parsing_exception", "reason"=>"failed to parse", "caused_by"=>{"type"=>"illegal_argument_exception", "reason"=>"Illegal input [택배\u001EOPEN\u001EAPI\u001E제한정보] UTF-16 codepoint [0x1e] at position 2 is a reserved character"}}}}}
```
<br>

따라서, 전처리과정에서 해당의 내용을 filter mutate 처리 해주는 것이 좋으며,<br>
```
 mutate {
  gsub => ["doc_title", "\u001E", ""]
  gsub => ["doc_content", "\u001E", ""]
```
<br>
식의 처리로 특정어들을 삭제 후 인덱싱해야 한다.
<br><br>

[참고] ES 엔지니어 답변<br>

[Completion Suggester](https://www.elastic.co/guide/en/elasticsearch/reference/7.4/search-suggesters.html#indexing)를 사용하실 때 다음 세 개 문자열은 예약어로 지정되어 있으므로 전처리 단계에서 제거해주실 필요가 있습니다.
```
This value cannot contain the following UTF-16 control characters:
\u0000 (null)
\u001f (information separator one)
\u001e (information separator two)
```
해당 문자열을 [UTF-16 Decoder](https://www.browserling.com/tools/utf16-decode)와 같은 3rd party 도구를 사용해 디코딩해보면 라는 문자를 얻을 수 있는데, Logstash를 사용하실 경우 아래 예시와 같이 [mutate#gsub](https://www.elastic.co/guide/en/logstash/7.4/plugins-filters-mutate.html#plugins-filters-mutate-gsub) 필터를 사용해 해당 문자열을 대체할 수 있을 것입니다.<br>
```
mutate {
  gsub => [
    "doc_title", "", " ", # `doc_title` 필드에서 `` 문자를 ` `로 대체
    "doc_content", "", " "
  ]
}
```


 

