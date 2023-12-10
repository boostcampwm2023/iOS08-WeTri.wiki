### 개요

CustomTimer를 구현하고자 했습니다. 어떻게 구현했는지 그리고 왜 그렇게 구현했는지 보여드리겠습니다.

### Combine을 통한 [Timer.publisher](https://developer.apple.com/documentation/foundation/timer/timerpublisher/3329520-init)

UIKit에서 제공하는 강력한 비동기 프레임워크 입니다. Timer라는 Type에 Publisher가 있는데 이는 매 몇 초 마다 값을 emit하는 것으로 custom 할 수 있습니다. Timer.Publisher를 통해 1초마다 그리고 miliseconds 마다 값을 전달하는 Publisher를 만들었습니다.

### 1초마다 값을 측정할 수 있는 타이머가 있는데, 뭐가 더 필요하지?

우리는 1초마다 화면이 갱신되는 것을 기획했습니다. 문제는 1초 타이머가 다양한 상황에 놓인다는 사실입니다. 앱이 forground나 background에 들어갔을 때 다시 앱으로 전환하게 된다면, 이전 sync에 맞게 작동하게 해야합니다. 

예를 들어 보겠습니다. 2시 2분 13초 53 에 타이머를 시작했다고 가정해보겠습니다. 그리고 우리가 잠깐 나갔다가 15초  80에 들어왔습니다. 1초마다 측정하는 타이머는 아쉽게도 우리가 다른 앱(백그라운드 진입 시)을 실행 시 값을 Emit하는 것을 멈추고 다시 foreground 진입 하고 다시 값을 emit합니다. 그렇기에 80에 들어와서 16초 80, 17초 80이라는 값을 얻게 됩니다. 물론 이것이 0.3초라는 사소한 값의 차이일수도 있지만, 이 것이 0.999초로 늘어나서 누군가는 불편하다고 할수도 있습니다.

### Sync했던 방법 (추가 예정)

1. 앱 재진입 시 seconds타이머 cancel
2. 앱 재진입 시 miliseconds타이머 가동 → 방출값은 date.now와 타이머 시작 시간의 차이(1초에 100번 값을 방출)
3. 방출값의 소숫점 두자리가 00이 되는지 확인
4. seconds타이머 가동
5. seconds타이머는 내부 currentValueSubject에 값을 방출 → date.now와 타이머 시작 시간의 차이
6. 방출 하자마자 sync를 위한 miliseconds타이머 cancel시킴

```swift
class CustomTimer {
  static let shared = CustomTimer()
  
  var subject = CurrentValueSubject<Double, Never>(0)
  var initTime: Date = .now
  var msTime: Int = 0
  var miliSecondsCancellable: AnyCancellable?
  var secondsCacncellable: AnyCancellable?
  
  init() {
    initTime = .now
  }
  
  func setTimer() {
    secondsCacncellable = nil // 1
    miliSecondsCancellable = milisecondsTimer() // 2
      .sink { doubleValue in
        let lastValue = Int(String(format: "%.3f", doubleValue).suffix(3).prefix(2))! // 3
        if self.msTime == lastValue && self.secondsCacncellable == nil { // 3
          self.subject.send(doubleValue)
          self.restartOneSecondsTimer() //4 
        }
      }
  }
  
  private func restartOneSecondsTimer() {
    secondsCacncellable = secondsTimer() // 5
      .sink { value in
        self.subject.send(value)
        self.miliSecondsCancellable?.cancel() //6
      }
  }
  
  private func milisecondsTimer() -> AnyPublisher<Double, Never> {
    return Timer.publish(every: 0.001, on: .main, in: .common)
      .autoconnect()
      .map{ date in
        let elapsedTime = date.timeIntervalSince(self.initTime)
        return elapsedTime
      }.eraseToAnyPublisher()
  }
  
  func secondsTimer() -> AnyPublisher<Double, Never> {
    return Timer.publish(every: 1, on: .main, in: .common)
      .autoconnect()
      .map{ date in
        let elapsedTime = date.timeIntervalSince(self.initTime)
        return elapsedTime
      }.eraseToAnyPublisher()
  }
}
```

### 0.001초 타이머는 너무 빠르게 값을 방출해서, 값이 누락되는 경우 발생

밀리 세컨즈 초 타이머는 너무 빠르게 값을 방출해서 그런지 값이 누락되는 경우가 발생했습니다.
