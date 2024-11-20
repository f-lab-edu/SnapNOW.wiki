Enum을 쓰면 관련된 상수를 한번에 선언하여, 보다 가독성 좋은 코드를 작성하는 데 도움이 된다.

실제로 나는 enum을 많이 사용했는데, 대표적으로 
Response에 쓰이는 ResultCode,
각 타입 혹은 종류를 나타낼 때 언제나 enum을 사용했다.

다만 이 경우 언제나 습관적으로 상수와 상수를 설명하는 또는 나타내는 문자열을 함께 선언하는 방식을 사용했는데,

CONSTANT("constant")와 getValue(),
public static CustomEnum of(String value)와 같은 메서드를 선언하여
value값을 가지고 그에 맞는 enum 상수를 반환받는 형식이었다.
추가적으로 value에 맞지 않는 값이 들어오면 예외를 발생시키는.

ResultCode에서는 각 결과에 대한 코드와 메세지를 저장하는 데 사용했다.

이런 형식을 사용했던 이유는 다음과 같다.

- api 요청 시 소문자 형태로 전달해야한다고 생각해서
- json에서 어차피 String으로 받아올 테니 값을 변환해야한다고 생각해서
- 존재하지 않는 값을 전달받았을 때 예외처리를 하기 위해서

다만 의문이 든 것은,

- RESTFul API에서 URL에는 소문자가 들어가는 게 맞다. json에서도 그러한가? 왜?
- Json 역직렬화 시 Enum으로 매핑이 정말 불가했는가?
- 대문자를 그대로 소문자로 옮겨쓴 value가 정말 필요한걸까?

와 같은 의문들이 떠오르며 enum에 대해 찾아보기 시작했다.

그리고 내가 enum



카테고리 같은 것도 프론트에서 직접 값을 갖고 있는게 아니라 백에서 보내준다는 것. 이거는 정말 생각하지 못하고 있었다. 생각해보면 일일이 프론트를 업데이트하는 것보다 백에서 보내주는 걸 사용하는 게 맞는 것 같기도... 그러면 설정값도 모두 불러오는걸까?
어디까지 프론트에서 갖고 있는 데이터고, 어디까지 백에서 불러오는 걸까?

db에 저장하는 게 아니라 enum으로 관리하고 db에는 code(name()), 프론트 표시는 title(getTitle())을 보여준다는 것. 이 enum을 넣으면 해당 enum의 두 값을 갖는 리스트를 갖는 클래스를 따로 생성한 것.

https://techblog.woowahan.com/2527/
https://jojoldu.tistory.com/137
https://docs.oracle.com/javase/8/docs/technotes/guides/language/enums.html

어디까지가 상수인걸까?
지금 설정값에 들어갈 수 있는 것들을 모두 상수로 뺐는데,
컬럼과 상수의 다른 점은?
설정값에 있는 걸 그냥 사용했어야했던 건 아닐까?

하나로 묶이는 여러 값들이 있는 경우 상수로 분리하는 게 나은 것 같다.

나의 경우에는, 그러면 하나를 설정할 때
설정 카테고리와 설정값, 설정 옵션이 존재하는데
해당 dto랑 enum을 연결해볼까.
NotificationSetting은 NotificationSettingOption과 쓰여야하고
PrivacySetting은 PrivacySettingOption과 쓰여야하니까


오, 인스타의 경우에는 따로 save 버튼이 있는 게 아니라 설정 옵션 선택하자마자 바로 업데이트된다.

으악갹

정리해야하는데 머리에 때려넣기 바빠...

SettingType을 묶기 위해 interface를 선언, NotificationSetting과 PrivacySetting에서 구현
SettingOption도 마찬가지.
각 Type과 Option을 묶어서 정의한 SettingCategory enum도 존재.
여기서 각 type과 option이 잘 엮였는지 validate 메서드 제공


