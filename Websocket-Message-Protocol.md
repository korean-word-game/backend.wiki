
# In a Room
## chatting


### message
채팅 메세지


#### Request (Client to Server)

##### context

| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| type| message|  | True|
| message| *text*|  채팅 메시지| True|
| style| *style number*|  텍스트 스타일| False|
    
##### Notes

* style
  * **1** : 단어 외침
  * **2** : 틀린 단어 외침
  * **default** : 일반 채팅 메시지
    
    
##### example

```json
{}
```
    
<!-- End of request -->
    


#### Response (Server to Client)
없음

<!-- End of response -->
    

<!-- End of message -->
    
# In the Lobby
## Query


### get_rooms
현재 생성되어 있는 방의 정보를 조회한다


#### Request (Client to Server)

##### context

| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| type| query|  | True|
| query| get_rooms|  | True|
| callback| *random string*|  response message를 구분 하기 위한 random 문자열| True|
| filter| `classic` / `mission`|  필터링 조건| False|
    
##### Notes

* filter
  * **classic** : 클래식 모드만
  * **mission** : 미션 모드만
  * **default** : 모든 모드 포함
    
    
##### example

```json
{
  "query": "get_rooms",
  "type": "query",
  "callback": "e8dbef1f-6d3f-46ca-8ad4-9b87d830d3a1",
  "filter": "classic"
}
```
    
<!-- End of request -->
    


#### Response (Server to Client)

##### example

```json
{
  "type": "query",
  "query": "get_rooms",
  "callback": "e8dbef1f-6d3f-46ca-8ad4-9b87d830d3a1",
  "result": "[]"
}
```
    
<!-- End of response -->
    

<!-- End of get_rooms -->
    
# Lobby & Room 공용
## 


### ping
서버에서 보내는 ping 신호


#### Request (Server to Client)

##### context

| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| type| ping|  | True|
| callback| *random string*|  response message를 구분 하기 위한 random 문자열| True|

##### example

```json
{
  "type": "ping",
  "callback": "e8dbef1f-6d3f-46ca-8ad4-9b87d830d3a1"
}
```
    
    
<!-- End of request -->
    


#### Response (Client to Server)

##### context

| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| type| pong|  | True|
| callback| *random string*|  서버에서 보낸 callback 문자열| True|

##### example

```json
{
  "type": "pong",
  "callback": "e8dbef1f-6d3f-46ca-8ad4-9b87d830d3a1"
}
```
    
    
##### example

```json
{
  "type": "pong",
  "callback": "e8dbef1f-6d3f-46ca-8ad4-9b87d830d3a1"
}
```
    
<!-- End of response -->
    

<!-- End of ping -->
    