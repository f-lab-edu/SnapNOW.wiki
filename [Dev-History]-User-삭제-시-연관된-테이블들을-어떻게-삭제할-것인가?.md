# User Table
현재 User Id를 FK이자 PK로 갖는 테이블들은 다음과 같다.
- UserInfo
- UserProfile
- UserSetting
- UserCredential
- UserDevice

그리고 복합키 중 하나로 User Id로 갖는 테이블들은 다음과 같다.
- Follow
- DeviceSetting
- DeviceCredential

또한 User가 삭제되었을 때 함께 삭제되어야하는 테이블은 다음과 같다.
- Post, Post 삭제 시 연관된 Like, Comment

Comment, Like의 경우 상대 Post의 기록으로 남기고 지우지 않는다. 이 때문에 UserProfile도 지우지 않는다.

이것들을 삭제할 수 있는 방안은 다음과 같다.
- CASCADE.ALL
- 비동기 이벤트 처리
- 배치 처리

## CASCADE.ALL
CASCADE.ALL로 설정하면 한 튜플이 삭제되었을 때 연관된 다른 테이블들의 튜플들도 모두 삭제된다.
삭제는 하나의 트랜잭션으로 처리되며, 한번에 삭제하는 양이 많아지면 성능 이슈가 발생할 수 있다.
-> User에 대한 직접적인 정보를 갖고있고 삭제의 대상인 테이블은 UserInfo, UserCredential, UserDevice, UserSetting, DeviceSetting, DeviceCredential이며 각 테이블별 연관된 튜플 수는 많지 않다.
-> 해당 테이블들은 CASCADE.ALL로 처리하자

## 비동기 이벤트 처리
User 탈퇴 시 비동기로 연관된 Follow, Post를 삭제하도록 처리한다.

## 배치 처리
위의 비동기 이벤트 처리가 실패할 수 있기 때문에 배치를 사용하여 주기적으로 삭제할 튜플이 없는지 검사 후 재수행한다.

또한 삭제할 튜플 수가 매우 많은 경우 (influencer) 양을 나눠서 배치로 처리한다. 