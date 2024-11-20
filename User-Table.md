# user

## user에게 필요한 정보는 뭐가 있을까?

### 계정 정보: sns 계정에 대한 정보

- user_name // account name
- full_name // known name
- profile
- biography


### 개인 정보: 외부로 유출되면 안되는 개인 신상 정보.

- 개인을 식별하기 위한 정보
    - 전화번호 or email // 본인인증
    - id
    - pw
    - platform type
- 개인을 설명하는 정보
    - 사는 곳 (optional)
    - Etc

### 설정 정보

- 알림 설정: off / from follow / from everyone
    - like
    - comment
    - **Likes and comments on photos of you**
    - new follower
- 비공개 설정

## OAuth vs Email

회원가입을 하는 방식으로 무엇을 제공할까?
- OAuth와 Email 둘 중 하나?
- OAuth와 Email 둘 다?

둘을 혼용하는 경우, Platform에서 얻은 유저 정보를 따로 저장을 해야할까?
각 플랫폼에서 제공하는 데이터는 무엇이 있을까?
각 플랫폼에서 제공하는 데이터가 많이 다른 경우, 각 플랫폼별 따로 테이블을 생성해야할까?

### Google

항상 제공되는 정보
- sub: Google 고유 사용자 ID (String)
- email: 이메일 (기본 제공, 단 유저가 이메일 제공을 동의해야 함)
- verified_email: 이메일 인증 여부

유저가 동의한 경우에만 받을 수 있는 정보
- name: 사용자 이름
- given_name: 이름(이름 부분)
- family_name: 성(성 부분)
- picture: 프로필 사진 url
- locale: 언어 및 지역 설정
주의: 사용자가 동의하지 않으면 선택적 정보는 받을 수 없습니다. 이 경우 필수 정보만 제공됩니다.

### Apple

항상 제공되는 정보
- sub: Apple 고유 사용자 ID (String)

유저가 동의한 경우에만 받을 수 있는 정보 (최초 로그인 시)
- email: 사용자 이메일
- name: 사용자 이름

`주의: Apple은 사용자 개인정보 보호를 위해 최초 로그인 시점에만 이메일과 이름을 제공하며, 이후 로그인 시에는 제공하지 않는다`

### Kakao

항상 제공되는 정보
- id: 카카오 고유 사용자 ID (Long. but API 호출 시 String으로 받을 수 있다)

유저가 동의한 경우에만 받을 수 있는 정보
- kakao_account.email: 이메일.
- kakao_account.profile: 프로필 정보 (이름, 프로필 이미지).
- kakao_account.gender: 성별.
- kakao_account.birthday: 생일.
- kakao_account.age_range: 나이대.

`주의: 동의하지 않은 정보는 null로 반환된다`

### Naver

필수로 받을 수 있는 정보
- id: 네이버 고유 사용자 ID (String)

유저가 동의한 경우에만 받을 수 있는 정보
- email: 이메일
- name: 사용자 이름
- nickname: 닉네임
- profile_image: 프로필 사진
- gender: 성별
- birthday: 생일
- age: 나이대

### 결론

id는 SNS 로그인 시 필수로 저장하고, 나머지 필드에 대해서는 모두 optional하게 받는다.

### 고민

이때 profile url을 갖는 경우 어떻게 처리할까?
유저 프로필은 빈번하게 조회되고, file을 조인하는 게 아니라 profile url만을 보내도 될 듯하다.
다만 이 경우 프로필 파일에 대한 정보를 db에 어떻게 저장할까?
width, height, mimetype을 어떻게 저장할지 고민해봐야할 것 같다.


# 테이블 설계

사용되는 용도에 따라 테이블을 크게 3개로 분리한다.

## user_accounts

사용자의 계정에 한 정보이다. 남에게는 비공개되며, 사용자의 개인 신상 정보 및 식별자를 갖고있다.

### OAuth는 어떻게 할까?

당장 구현은 email이나 OAuth 중 더 개발하기 편리한 쪽으로 진행한다.
다만 apple의 경우 email이 optional한 데이터이므로 본인인증을 위한 이메일 인증 기능이 필요하다.
어차피 이메일 인증이 들어가야한다면, OAuth와 Email을 모두 고려하기로 하였다.

- auth_provider: EMAIL, GOOGLE, APPLE 등 Auth 방식을 정의한 enum이다.
- providerId: OAuth에서 해당 유저를 고유하게 식별하기 위해 플랫폼에서 제공하는 고유식별자이다. kakao를 제외하곤 모두 String으로 주고, 숫자를 문자열로 바꾸는 것이 더 용이하다는 판단 하에 String으로 선언했다.
- name, gender, locale, birthday, phoneNumber: 플랫폼에서 optional하게 제공할 수 있는 컬럼을 모두 넣었다. 추가되거나 변동되지 않을 가능성이 높다고 생각하여 개별 컬럼으로 구성하였고, 추후 변동사항이 많아지면 json으로의 변환을 고려할 것이다.
- verifiedEmail: 추후 본인인증이 되어야만 사용 가능한 서비스가 존재할 때, OAuth 로그인 유저의 본인 인증 유무를 가리기 위해 만든 컬럼이다. OAuth에서 이메일 정보를 제공할 시에 인증이 되었다고 판단, true로 설정된다.
- password: email 로그인 시에만 사용된다. authProvider이 EMAIL인 경우 NonNull이어야하고, 그렇지 않은 경우 null이다.


## user_profiles

유저 프로필 조회 시 뜨는 정보들을 담는다. sns 상에서 유저에 대해 보여지는 default 정보라고 생각하면 된다.

- user_name: 계정 이름이다. 영어와 숫자, _만 사용 가능하다.
- full_name: 사람들에게 알려진 이름이다.
- biography
- profile_image_url: 프로필 이미지의 url이다. 프로필 조회 시 편의성을 위해 직접 컬럼으로 갖는다. 단 이에 대한 정합성을 지키기 위한 로직이 필요하다.


## user_settings

전체에 적용되는 사용자 설정값이다.
개별로 적용되는 설정 (팔로워별 알림 설정, 채팅)은 여기에 포함되지 않는다.

- notification: Like, Comment, new follower, Mention 알림을 설정한다. 변경이 많이 될 듯 하여 json 형식으로 저장한다.
- privacy: 당장은 public 고정이다. 추후 공개여부에 따른 정책이 확정되면 기능을 확장할 예정이다.
