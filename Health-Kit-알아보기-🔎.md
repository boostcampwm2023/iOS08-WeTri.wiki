# HealthKit Type

## HKObjectType

HealthKit의 기본적인 타입. 심박수나 걸음수, 수면 분석 등의 여러 데이터 타입이 이 타입을 상속받습니다.

최상위 타입이다보니 별 기능이 존재하지 않습니다. 저는 단순히 NSObject같은 녀석이구나 라고 이해했습니다.

![Untitled](https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/40110d41-473d-4797-8c78-4b60b583af53)

## HKSampleType

`HKObjectType`의 추상 서브클래스(abstract subclass)입니다. data sample을 표현하는 녀석이며, 추상 클래스로 만들어졌다보니 직접 **이니셜라이저로 생성하는 것을 피하라**고 지시합니다.

HKSampleType을 상속받은 concrete type으로는`HKCategoryType`, `HKCorrelationType`, `HKQuantityType`, `HKWorkoutType`가 있습니다.

### HKQuantityType


심박수, 걷거나 뛴 거리, 사이클링 거리, 체중, 소모한 칼로리 등과 같이 **`수량 데이터(QuantityType)`**을 나타내는 데 사용하는 타입입니다.

```swift
let distanceType = HKQuantityType(.distanceWalkingRunning)
let caloriesType = HKQuantityType(.activeEnergyBurned)
```

# HealthKit Query

---

## 사용법

```swift
healthStore?.requestAuthorization(toShare: [HKQuantityType(.distanceWalkingRunning)], read: nil) { success, error in
  // 여기서 success는 사용자가 데이터 타입 설정 권한을 허용했다는 뜻이 아니라, 단순히 인가 요청에 성공했다는 뜻입니다.
  if success {

  } else {
    // 만약 실패했다면 다시 시도할 수 있습니다.
  }
}

```

[Creating a workout route | Apple Developer Documentation](https://developer.apple.com/documentation/healthkit/workouts_and_activity_rings/creating_a_workout_route)

[HKWorkoutRouteQuery | Apple Developer Documentation](https://developer.apple.com/documentation/healthkit/hkworkoutroutequery)

[Building a multidevice workout app | Apple Developer Documentation](https://developer.apple.com/documentation/healthkit/workouts_and_activity_rings/building_a_multidevice_workout_app)

[Getting started with HealthKit - WWDC20 - Videos - Apple Developer](https://developer.apple.com/wwdc20/10664)

[Authorizing access to health data | Apple Developer Documentation](https://developer.apple.com/documentation/healthkit/authorizing_access_to_health_data)

[Creating a Mobility Health App | Apple Developer Documentation](https://developer.apple.com/documentation/healthkit/creating_a_mobility_health_app)
