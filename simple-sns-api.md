### REST API Design

|Resources|Method|Definition|
|--------|----|-----|
|/users|POST|새로운 user를 생성|
|/users|GET|전체 user목록을 리턴|
|/users|PUT|ERR|
|/users|DELETE|ERR|
|/users/{id}|POST|ERR|
|/users/{id}|GET|유저{id} 정보를 리턴|
|/users/{id}|PUT|유저{id}정보를 업데이트|
|/users/{id}|DELETE|유저{id}를 삭제 (포스트도 같이 삭제)|
|/users/{id}/timeline|POST|ERR|
|/users/{id}/timeline|GET|유저{id}의 타임라인 포스트 목록을 리턴|
|/users/{id}/timeline|PUT|ERR|
|/users/{id}/timeline|DELETE|ERR|
|/users/{id}/posts|POST|새로운 포스트를 생성|
|/users/{id}/posts|GET|유저{id}의 모든 포스트 목록을 리턴|
|/users/{id}/posts|PUT|ERR|
|/users/{id}/posts|DELETE|ERR|
|/users/{id}/posts/{postid}|POST|ERR|
|/users/{id}/posts/{postid}|GET|유저{id}의 포스트{postid} 정보를 리턴|
|/users/{id}/posts/{postid}|PUT|유저{id}의 특정 포스트{postid} 업데이트|
|/users/{id}/posts/{postid}|DELETE|유저{id}의 특정 포스트{postid} 삭제|
|/users/{id}/followers|POST|ERR|
|/users/{id}/followers|GET|유저{id}의 팔로워 목록을 리턴|
|/users/{id}/followers|PUT|user{id} 에 새로운 팔로워를 추가|
|/users/{id}/followers|DELETE|user{id} 의 팔로워를 삭제|
|/users/{id}/followings|POST|ERR|
|/users/{id}/followings|GET|유저{id}의 팔로잉 목록을 리턴|
|/users/{id}/followings|PUT|user{id} 에 새로운 팔로잉을 추가|
|/users/{id}/followings|DELETE|user{id} 의 팔로잉 삭제|