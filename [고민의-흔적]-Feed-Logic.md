# 기존 계획

## 1. 매번 쿼리로 조회
요청을 보낸 유저의 팔로워들의 최신 피드 리스트들을 조회하여 가져와 정렬한 후 반환해야한다.
이때 '최신'의 기준은 요청을 보낼 당시 가장 최근 피드의 createdAt 데이터를 받아와 기준으로 삼는다.

쿼리 요청은 크게 2번 수행되는데, 다음과 같다.
1. user table에서 해당 user를 찾고, join된 follower 테이블에서 follower user를 찾고, 해당 follower user을 기준으로 user table과 join된 post table에서 포스트를 조회한다.
2. 반환할 post 데이터를 조회할 때, comment table, join_user table, file table, post_like table, user_profile table과 조인한다.

요청 한번에 거의 모든 테이블이 조인된다고 보면 된다. 즉, 성능이 좋지 않다.

## 2. Push & Pull Model
위에서 언급한 것처럼, 요청을 보낼 때마다 매번 수많은 조인이 들어간 쿼리를 보내면 db에 부담이 간다.
오랜 시간이 필요하게 되고, 이는 좋지 않은 UX를 제공한다.
이에 따라, 미리 수행할 수 있는 부분을 해놓도록 설계하는 것이 바로 Push & Pull Model이다.

### Push Model
follower과 follower의 최신 post를 매번 조회해서 정렬하는 게 아니라,
follower가 post을 올릴 때 불러올 post 리스트에 자동으로 해당 post가 추가되면 어떨까?
해당 리스트에 있는 post 데이터만 불러오면 될 것이다.

follower의 new post를, follow하는 유저의 feed list에 push한다고 하여 Push 모델이 탄생하였다.
다만 이 경우는 보편적인 경우, 즉 follower가 특수하게 많지 않은 경우를 가정하여 설계되었다.
왜냐하면 follower 수가 엄청나게 많다면, push를 하는 것 자체가 큰 비용이 들기 때문이다.

### Pull Model
이러한 특수 케이스, 일명 influencer에 대해서는 다른 방식을 적용한다.
기존의 쿼리 방식처럼 요청이 왔을 때 조인하여 데이터들을 가져오는 것이다.
하지만 이전과 다른 점은, 모든 follower에 대해서 찾아보는 게 아니라 follow하는 influencer의 최신 post만 조회하면 되고, influencer의 비율은 상대적으로 매우 작다는 것이다.

### Cache & Message Queue
위에서 언급한 Push Model에서 사용하는 user별 feed list는 어디에 저장될까?
오랫동안 저장될 필요가 없고, 읽는 속도를 향상시키기 위한다는 조건을 만족하기에 Cache만큼 적절한 것이 없다.

또한 새로운 post가 생성될 때마다 cache에 push를 할텐데, follower의 수만큼 push를 해야하며, 또한 push를 다 마칠 때까지 기다려야할 필요가 없다.
그렇기 때문에 비동기로 cache에 push하게 되고, 이때 Message Queue를 사용하게 된다.

# 구체적인 방식을 생각해보지 않았다

## 무슨 데이터를 불러올 지 어떻게 알까? 페이지네이션?


### 현재 데이터가 어디까지 불러와진 것인지 어떻게 알까?

### offset 방식? cursor 방식?

### 캐시에서의 페이지네이션의 한계


## 새로고침 시에는?

### 새로고침 사이에 텀이 길다면, 그 사이 모든 피드를 조회하는가?

### 일부만 조회한다면, 그 기준은 어떻게 되며 나머지는 어떻게 할 것인가?


## 밑으로 스크롤 시에는?

### 캐시에 저장된 것보다 오래된 기록으로 가는 경우 어떻게 할 것인가?

### 인스타는 이전에 봤던 기록을 그대로 제공한다. 봤던 기록을 저장해야하는가?

### 어디까지 제공할 것인가? 기한 제약 없이 제공할 수 있는 모든 기록?

## 모든 데이터를 제공하지 않는다면, 
