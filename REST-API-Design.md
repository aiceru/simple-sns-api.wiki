### REST API Design
- Use Case
![use case](https://github.com/aiceru/simple-sns-api/blob/master/UseCase.png)

|Resources|Method|Definition|
|--------|----|-----|
|/users|POST|새로운 user를 생성|
||GET|전체 user목록을 리턴|
||PUT|ERR|
||DELETE|ERR|
|/users/{id}|POST|ERR|
||GET|유저{id} 정보를 리턴|
||PUT|유저{id}정보를 업데이트|
||DELETE|유저{id}를 삭제 (포스트도 같이 삭제)|
|/users/{id}/timeline|POST|ERR|
||GET|유저{id}의 타임라인 포스트 목록을 리턴|
||PUT|ERR|
||DELETE|ERR|
|/users/{id}/posts|POST|새로운 포스트를 생성|
||GET|유저{id}의 모든 포스트 목록을 리턴|
||PUT|ERR|
||DELETE|ERR|
|/users/{id}/posts/{postid}|POST|ERR|
||GET|유저{id}의 포스트{postid} 정보를 리턴|
||PUT|유저{id}의 특정 포스트{postid} 업데이트|
||DELETE|유저{id}의 특정 포스트{postid} 삭제|
|/users/{id}/followers|POST|ERR|
||GET|유저{id}의 팔로워 목록을 리턴|
||PUT|user{id} 에 새로운 팔로워를 추가|
||DELETE|user{id} 의 팔로워를 삭제|
|/users/{id}/followings|POST|ERR|
||GET|유저{id}의 팔로잉 목록을 리턴|
||PUT|user{id} 에 새로운 팔로잉을 추가|
||DELETE|user{id} 의 팔로잉 삭제|