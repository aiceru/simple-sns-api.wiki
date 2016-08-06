### REST API Design
- Use Case
![use case](https://github.com/aiceru/simple-sns-api/blob/master/UseCase.png)

|Resources|Method|Definition|Search|Paging|
|--------|----|-----|---|---|
|/users|POST|새로운 User 를 생성한다.|||
||GET|전체 User 리스트를 요청한다.|?q=name%3d{name}|?offset={offset}&limit={limit}|
|/users/{userId}|GET|특정 User 의 정보를 요청한다.|||
||PUT|User 정보를 수정한다.|||
||DELETE|User 정보를 삭제한다. (해당 User 의 Post 들도 모두 함께 삭제함)|||
|/users/{userId}/followers|GET|User 의 follower 리스트를 요청한다.||?offset={offset}&limit={limit}|
||PUT|새로운 follower 를 추가한다.|||
|/users/{userId}/followers/{targetId}|DELETE|User 의 follower 목록에서 삭제(unfollow)한다.|||
|/users/{userId}/followings|GET|User 의 following 리스트를 요청한다.|?offset={offset}&limit={limit}||
||PUT|새로운 following 을 추가한다.|||
|/users/{userId}/followings/{targetId}|DELETE|User 의 following 목록에서 삭제(unfollow)한다.|||
|/users/{userId}/timeline|GET|User 의 타임라인에 표시할 Post 리스트를 요청한다.||?offset={offset}&limit={limit}|
|/users/{userid}/posts|POST|새로운 Post 를 생성한다.|||
||GET|User 의 모든 Post 리스트를 요청한다.||?offset={offset}&limit={limit}|
|/posts|GET|전체 Post 리스트를 요청한다.||?offset={offset}&limit={limit}|
|/posts/{postId}|GET|특정 Post 의 정보를 요청한다.|||
||PUT|Post 정보를 수정한다.|||
||DELETE|Post 정보를 삭제한다.|||
