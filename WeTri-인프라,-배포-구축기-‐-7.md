# 최종적인 구축 모습

![Untitled](https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/f8a78f6c-ff2c-458e-a233-90642f0fdb85)

- WeTri는 사용자가 늘어나거나, 줄어들을 때 효과적으로 대응할 수 있고, 고가용성을 위해 이중화 선택했습니다.

# 상황에 맞는 인프라

- 그렇다면, 저 구조는 현재 WeTri의 구조에 알맞은 구조일까요? 저는 정답은 없다고 생각하지만, 아직은 위 그림을 고려할 단계는 절대 아니라고 생각합니다.
- 단순하게, 학습과 특수한 시나리오를 생각해내면서 인프라 아키텍처를 그리고, 실제로 직접 구현했습니다.
- 그렇다면 현재 앱스토어에도 배포되지 않은, WeTri는 어떤 인프라가 적당할까요? 저는 다음과 같다고 생각합니다..

![Untitled 1](https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/0c3727da-b7c1-4434-a424-1f9f9b9ae569)

- 만약, 이보다 더 상황이 안좋고 금전적인 문제가 있다면 다음의 인프라도 좋다고 생각합니다.

![Untitled 2](https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/c44412c3-a5ec-4cb4-b16c-f725c607c750)

- 하나의 인스턴스에 모든걸 넣고 서비스하는 것 입니다.

## 지금까지 WeTri 인프라, 배포 구축기였습니다.
- 이번 프로젝트를 통해 처음과 비교해서, 많이 성장했음을 느끼고 있습니다. 
- 틀린부분도 부족한 부분도 많음을 뼈져리게 인지하고 있습니다.
- 앞으로 계속해서 개선해나가면서 지속가능한 개발자로 성장겠습니다. 읽어주셔서 감사합니다.!

---

- 이전글
- [WeTri 인프라, 배포 구축기 ‐ 6](https://github.com/boostcampwm2023/iOS08-WeTri/wiki/WeTri-%EC%9D%B8%ED%94%84%EB%9D%BC,-%EB%B0%B0%ED%8F%AC-%EA%B5%AC%EC%B6%95%EA%B8%B0-%E2%80%90-6)

<br/>

- [WeTri 인프라, 배포 구축기 ‐ 1](https://github.com/boostcampwm2023/iOS08-WeTri/wiki/WeTri-%EC%9D%B8%ED%94%84%EB%9D%BC,-%EB%B0%B0%ED%8F%AC-%EA%B5%AC%EC%B6%95%EA%B8%B0-%E2%80%90-1)
- [WeTri 인프라, 배포 구축기 ‐ 2](https://github.com/boostcampwm2023/iOS08-WeTri/wiki/WeTri-%EC%9D%B8%ED%94%84%EB%9D%BC,-%EB%B0%B0%ED%8F%AC-%EA%B5%AC%EC%B6%95%EA%B8%B0-%E2%80%90-2)
- [WeTri 인프라, 배포 구축기 ‐ 3](https://github.com/boostcampwm2023/iOS08-WeTri/wiki/WeTri-%EC%9D%B8%ED%94%84%EB%9D%BC,-%EB%B0%B0%ED%8F%AC-%EA%B5%AC%EC%B6%95%EA%B8%B0-%E2%80%90-3)
- [WeTri 인프라, 배포 구축기 ‐ 4](https://github.com/boostcampwm2023/iOS08-WeTri/wiki/WeTri-%EC%9D%B8%ED%94%84%EB%9D%BC,-%EB%B0%B0%ED%8F%AC-%EA%B5%AC%EC%B6%95%EA%B8%B0-%E2%80%90-4)
- [WeTri 인프라, 배포 구축기 ‐ 5](https://github.com/boostcampwm2023/iOS08-WeTri/wiki/WeTri-%EC%9D%B8%ED%94%84%EB%9D%BC,-%EB%B0%B0%ED%8F%AC-%EA%B5%AC%EC%B6%95%EA%B8%B0-%E2%80%90-5)