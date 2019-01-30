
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
    
## infomation


### room_entered
누군가가 방에 들어왔을때


#### Request (Server to Client)

##### context

| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| type| room_entered|  | True|
| user| *username*|  유저 정보| True|
    
##### example

```json
{}
```
    
<!-- End of request -->
    


#### Response (Client to Server)
없음

<!-- End of response -->
    

<!-- End of room_entered -->
    
### room_exit
누군가가 방에 나갔을 때


#### Request (Server to Client)

##### context

| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| type| room_exit|  | True|
| user| *username*|  유저 정보| True|
    
##### example

```json
{}
```
    
<!-- End of request -->
    


#### Response (Client to Server)
없음

<!-- End of response -->
    

<!-- End of room_exit -->
    
# In the Lobby

## infomation


### room_discard
현재 생성되어 있는 방의 정보를 조회한다


#### Request (Server to Client)

##### context

| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| type| room_discard|  | True|
| room_id| *room_id*|  | True|
    
##### example

```json
{}
```
    
<!-- End of request -->
    


#### Response (Client to Server)

##### example

```json
{}
```
    
<!-- End of response -->
    

<!-- End of room_discard -->
    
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


### error
alert 를 발생시킵니다


#### Request (Server to Client)

##### context

| key     | value    | description | required|
|:--------|:--------:|:------------| :-------|
| type| error|  | True|
| alert| *alert_message*|  alert 에 들어갈 text| True|
| alert_type| *alert_type*|  alert type| True|
| redirect| *redirect_url*|  alert 후에 리다이렉트 할 url| False|
| action| *action*|  alert 후에 할 행동| False|
    
##### Notes

* alert_type
  * **1** : ok
  * **default** : 1 과 동일
    

* action
  * **back** : 뒤로가기 호출
  * **close** : 페이지 닫기 호출
  * **back/close** : 뒤로가기 시도 후 실패하면 닫기
    
    
##### example

```json
{}
```
    
<!-- End of request -->
    


#### Response (Client to Server)
없음

<!-- End of response -->
    

<!-- End of error -->
    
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
    
<!-- End of response -->
    

<!-- End of ping -->
    