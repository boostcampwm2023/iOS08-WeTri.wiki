
# 개요

운동에서 제일 중요한 시간초를 사용자에게 보여주고자 CustomTimer를 구현했습니다. 글에서는 어떻게 구현했는지 그리고 왜 그렇게 구현했는지 보여드리겠습니다.

### Combine을 통한 [Timer.publisher](https://developer.apple.com/documentation/foundation/timer/timerpublisher/3329520-init)

UIKit에서 제공하는 강력한 비동기 프레임워크 입니다. Timer라는 Type에 Publisher가 있는데 이는 매 몇 초 마다 값을 emit하는 것으로 custom 할 수 있습니다. Timer.Publisher를 통해 1초마다 그리고 miliseconds 마다 값을 전달하는 Publisher를 만들었습니다.

![Untitled](https://github.com/boostcampwm2023/iOS08-WeTri/assets/103064352/c1e03674-ed63-4f33-93b5-f16446796039)

### 이미 애플에서 제공하는 1초마다 값을 측정할 수 있는 타이머가 있는데, 뭐가 더 필요하지?

**우리는 1초마다 화면이 갱신되는 것을 기획했습니다.** 문제는 1초 타이머가 다양한 상황에 놓인다는 사실입니다. **여기서 중요한 점은 매칭된 사용자들은 시간을 공유해야 한다는 사실입니다.**  이 같은 시점에 타이머를 시작하는 것은 특정 시간에 동시에 타이머 Publisher를 사용해야한다는 것 입니다. 만약 같은 시점에 정확하게 타이머가 시작하지 않을 경우를 가정해 보겠습니다.

### 매칭이 잡히면 서버가 클라이언트들에게 매칭이 잡혔다는 사실을 전달

이런식으로 매칭이 잡힌다면 서버측에서 클라이언트로 시작하라고 메시지를 줍니다. 인터넷 환경이 고르지 않기 때문에 다음과 같이 API를 받는 시점에서 오차가 나게 됩니다. 만약 이렇게 시작하게 된다면 인터넷 환경이 오차의 주 원인이 되어 앱에서 **sync되지 않은 시간을 볼 수 있습니다. 주황색이 오차 입니다.**

보시는 것과 같이 파랑색과 보라색이 오차가 나는 것을 확인할 수 있습니다.

![Untitled 1](https://github.com/boostcampwm2023/iOS08-WeTri/assets/103064352/5fd31895-4ca1-47d2-96ac-023cded9d4f7)

### 그러면 어떻게 하지? → 정확하게 xx분 xx초 00을 맞추는 타이머

그래서 고안한 방법은, “**각자 시간을 sync할 수 있는 Timer를 만들자”** 와 “서버로 시작시간을 받아서 **“1초마다 값을 Emit하는 타이머를 시작하자”** 로 생각했습니다. 그렇게 이제 정확한 시간을 통해서 타이머를 시작하는 로직을 만들었습니다.

일단 API를 받는 시간에 관계없이 똑딱이는 0.001초 마다 값을 emit하는 타이머를 제작했습니다. 그 이후에 그렇게 된다면 1초에 약 1000번의 값을 받게 됩니다. 그리고 xx분 xx초 00에 0.001초 타이머를 껐습니다. 이를 통해서, 타이머는 miliseconds가 딱 00일때까지 값을 방출 합니다.

만약 **4초 50**에 타이머를 시작하면 **5초 00** 까지 약 500개의 값을 Emit합니다.

![Untitled 2](https://github.com/boostcampwm2023/iOS08-WeTri/assets/103064352/0d85a0e1-b19d-4f4d-8c86-bbefcdadad59)

그 이후에는 1초 마다 값을 방출하는 타이머 Publisher를 생성해서 Emit된 값을 관찰했습니다.

![Untitled 3](https://github.com/boostcampwm2023/iOS08-WeTri/assets/103064352/5b991071-efa7-4453-b17d-73c8386040e2)


이를 코드를 통해서 보여드리겠습니다.

```swift
func startMiliSecondsTimer() {
  miliSecondsTimer = Timer.publish(every: 0.001, on: .main, in: .common)
    .autoconnect()
    .sink { [weak self] currentDate in
      guard let self else {
        return
      }
      let timeInterval = initDate.timeIntervalSince(currentDate)
      let currentMillisecondsString = String(format: "%.2f", timeInterval)
      if Int(currentMillisecondsString.suffix(2)) == 0 { 
        startPeriodTimer() // ㅅ1초 타이머를 시작합니다.
        stopMillisecondsTimer() // 밀리세컨즈 타이머를 종료시킵니다.
      }
    }
}

func startPeriodTimer() {
  periodTimer = Timer.publish(every: timerPeriod, on: RunLoop.main, in: .common)
    .autoconnect()
    .sink { [weak self] currentDate in
      guard let self else {
        return
      }
      let timeInterval = initDate.timeIntervalSince(currentDate)
      timeIntervalAtEachPeriodPublisher.send(Int(timeInterval.rounded(.toNearestOrAwayFromZero)))
    }
}
```

## 플러스 : 오차를 0.009999 까지 상정한 이유

몇번의 시행착오를 겪었는데요 정확도를 높히는 시도를 하였습니다. 하지만 실제 방출되는 00초를 sync하기 위한 