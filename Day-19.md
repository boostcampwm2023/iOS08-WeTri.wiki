# 📋 데일리 스크럼

## BackEnd

### 어제 한 일

- [ ]  Object Storage Api 구현 (서버 리스)
- [x]  Records API 수정, Records API 테스트 코드 작성, Records id도 id로
- [x]  Matches API에서 매칭 후, Image컬럼 수정
- [x]  Workouts API 수정, workoutImage
- [x]  Redis pub/sub 구현 → 다른 서버의 같은 룸 브로드캐스트 및 검증
- [x]  CDN으로 이미지 제공

### 오늘 할 일

- [ ]  Object Storage API 구현 - Images API
- [ ]  Code Deploy를 통한 자동 배포
- [ ]  Apple OAuth
- [ ]  Profile API 구현
- [x]  발표 자료 준비 → 8 ~ 10시

## iOS

### 어제 한 일

- [x]  서버와 API 구조 맞추기
    
    ```json
    {
    	"event": "workout_session",
    	"data": {
    		"roomId": "대충 해시값",
    		"id": "대충 사용자 아이디값",
    		"nickname": "NickName",
    		"healthData": {
    				"calories": 230,
    				"heart_rate": 78,
    				"distance": 1200
    		}
    	}
    }
    ```
    
- [x]  어제 했던 타이머 및 코디네이팅 PR 작성
    - [x]  승현님 health Kit 화면 까지 연결
- [x]  온보딩 화면 구현
- [x]  TNInterceptor 구현
- [ ]  회원가입 화면 구현
- [x]  로그인 비즈니스로직 구성

### 오늘 할 일

- 로그인 서버에 테스트
- 여러 모듈에서 쓸 수 있는 TNInterceptor Shared를 생성
- 회원가입 뷰 및 기능 구현
    - 토큰 값 받는것을 우선적으로
- 내일 발표자료 준비
- 운동 세션 화면
    - HealthKit과 Socket 연결하기
        - 참여자 Mock Data 만들어서 연결하기
    - 폴링 보내기
    - 사용자 위치 정보 → ****HKWorkoutRouteQuery**** 알아보기
- 홈 뷰 UI 구성

---