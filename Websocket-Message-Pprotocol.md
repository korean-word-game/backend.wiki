# In the Lobby

## Lobby & Room 공용

### ping
서버에서 보내는 ping 신호

#### Request (Server to Client)

##### context:

| key | value | description | required|
|:--------|:--------:|:--------| :-|
| type | ping|  |y
|callback| *random string* | response message를 구분 하기 위한 random 문자열| y

##### *example*

```
{
  "type": "ping"
  "callback": "1234"
}
```
<!-- End of ping request -->

#### Response (Client to Server)

##### context:

| key | value | description | required|
|:--------|:--------:|:--------| :-|
| type | pong|  |y
|callback| *request callback* | 서버에서 보낸 callback 문자열| y

##### *example*

```
{
  "type": "pong"
  "callback": "1234"
}
```
<!-- End of ping response -->

## Query

### get_rooms
현재 생성되어 있는 방의 정보를 조회한다

#### Request (Client to Server)
##### context:

| key | value | description | required|
|:--------|:--------:|:--------| :-|
| type | query  |  |y
| query | get_rooms |  |y
|callback| *random string* | response message 를 구분 하기 위한 random 문자열| y
|filter| `classic` / `mission` | 필터링 조건|

##### Notes
* filter
  * **classic** : 클래식 모드만
  * **mission** : 미션 모드만
  * **default** : 모든 모드 포함

##### *example*

```
{
  "type": "query"
  "query": "get_rooms"
}
```


#### Response (Server to Client)
##### context:

| key | value | description | required|
|:--------|:--------:|:--------| :-|
| type | query  |  |y
| query | get_rooms |  |y
|callback| *random string* | response message 를 구분 하기 위한 random 문자열| y
|filter| `classic` / `mission` | 필터링 조건|

##### Notes
* filter
  * **classic** : 클래식 모드만
  * **mission** : 미션 모드만
  * **default** : 모든 모드 포함

##### *example*

```
{
  "type": "query"
  "query": "get_rooms"
}
```


## chatting

### text
##### description:
채팅 메세지

##### context:

| key | value | description | required|
|:--------|:--------:|:--------| :-|
| type | message|  |y
| message| *text*| 채팅 메시지|y
|style| *style number* | 텍스트 스타일|

##### Notes
* style
  * **1** : 단어 외침
  * **2** : 틀린 단어 외침
  * **default** : 일반 채팅 메시지

##### *example*

```
```







# In a game room