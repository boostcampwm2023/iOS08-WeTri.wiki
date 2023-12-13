# 행복한 자동 배포

- 수동 배포를 계속해서 해나가면서 자동화에 대한 갈망이 깊어져 갔습니다.
- NCP를 인터넷 검색하는 것도 지쳤기에 NCP를 사용했고, 프로젝트를 배포했던 경험이 있는 6 ~ 7기의 Github Repogitory를 찾아다녔습니다.
- 부스트 캠프 7기의 PRV 프로젝트에서 저와 같은 문제를 격고 해결한 글을 발견할 수 있었습니다.

[NCP Container Registry를 활용하여 CI·CD 환경 구축하기](https://sungbin.dev/post/NCP%20Container%20Registry%EB%A5%BC%20%ED%99%9C%EC%9A%A9%ED%95%98%EC%97%AC%20CI%C2%B7CD%20%ED%99%98%EA%B2%BD%20%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0)

![Untitled](https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/24a8618e-a409-414f-b9eb-cd769af5d0b4)

- 7기 성빈님이 작성한 글을 보며, 제가 생각했던 것과 일치하고, 쉽게 풀어서 설명해 주셨습니다.

![Untitled 1](https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/7f3097ac-ec65-4367-89a6-9d6ab88e18ba)

- 작성하셨던 배포 흐름대로, 구현해보고 나만의 스타일대로 바꾸자고 생각했습니다.

- 성빈님과 저의 배포 환경은 살짝 달랐습니다.
- 성빈님은 웹 서버를 배포하는 환경이고, Public Subnet에 위치한 것 같았습니다.
- 저는 웹 서버가 없고, Private Subnet에 위치에 있었습니다.
- 결국에는 Push를 완료하고, 다음 단계에서 Pull하기 위해선 Public Subnet을 거쳐서 Private Subnet으로 가고,
- 거기서 pull, stop, rm, run, image prune -f 를 수행하야한다는 점 입니다.
- github actions 배포 yml 파일에 appleboy로 bastion-host에 접속하고, private subnet으로 들어가서 명령을 수행하는 스크립트를 짰습니다.

- 여기서 다른 문제가 발생했습니다.
- Bastion-host의 목적은 허용된 사람만 private에 접근할 수 있게 하는 중간다리 역할입니다. 하지만 저는 Github actions가 수행하는게 어떤 IP인지 알 수 없었습니다.
- 결국에는 Bastion-host를 `0.0.0.0/0` 22로 열어놓고 배포를 수행하게 되었습니다. (일단 배포는 해야했습니다..)

# 내가 해킹당한건 아니지만..

<img width="771" alt="Untitled 2" src="https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/bbf9bfb7-339d-4029-a71b-1fa9592fb0af">

- Slack을 보면서 캠퍼가 당했던 사례를 공유해 주면서.. 다른 일을 제쳐두고 보안을 1순위로 두게 되었습니다.
- Private에 있는 DB 서버와 API 서버가 Bastion-host의 IP와 22번 포트를 개방하고 있는 상황에서 Bastion-host를 0.0.0.0/0 22로 열어놓고 있는건 현관문을 열고 생활하는 것과 같다고 생각했습니다. VPC 구축한 이유가 없는 VPC 환경, 홍철 없는 홍철팀

- 곰곰히 생각해 보다가, 해결하는 방법을 2가지 찾았습니다.
1. Github이 Actions를 사용하는 서버의 IP를 제공해줄 것이다.
2. Github Actions IP를 한개로 고정 시키자
- 1번의 경우, 실제 [github-meta-information](https://docs.github.com/ko/rest/meta?apiVersion=2022-11-28#get-github-meta-information) 를 보면 Github Actions가 제공하는 IP 범위를 볼 수 있었습니다. 
- 이 방법으로 하려고 했으나.. 문제는 너무 많습니다. 이걸 ACG에 다 등록하기에는 너무 길고 많았습니다.
- 2번의 경우 1번을 알려다가 발견했습니다.

![Untitled 3](https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/08b896e3-f2ec-48bf-9957-9963a6eed613)

- 바로 Self hosted 였습니다. 내 컴퓨터에 Self hosted를 위해 명령어를 입력하면, 등록된 레포지토리에는 제 컴퓨터가 Actions를 실행하는 주체가 됩니다.
- 내가 실행한다 → 내 IP로 배포를 시행한다. → Bastion-host에 내 IP만 등록하면 된다.
- Self-hosted를 등록해서, 배포를 실행하면 잘 될줄 알았지만 도중 오류를 발견합니다.
- 바로 ssh 접속을 위해 사용했던 appleboy가 제 컴퓨터 환경인 mac arm64에서 동작하지 않는 다는 점입니다.
- 이는 ssh 접속을 apple boy가 아닌 스크립트로 작성해서 해결했습니다.
- 또 다른 문제는 도커이미지를 빌드할 때, 아키텍처가 서로 다르다는 점 입니다. 제 컴퓨터는 ARM64 서버 컴퓨터는 AMD 64 였습니다.
- 이 부분은 docker buildx로 멀티 아키텍처 플랫폼 이미지를 빌드했습니다. - [19.03 버전 부터 가능합니다. 주의]

- 물론 self-hosted를 이용한 자동 배포가 정답은 아닐지라도.. 정용님 혼자 API 구현하는데 힘들어 하시고, 일정도 빡빡했기에 최선의 방법이라 생각하고, 마무리를 지었습니다.

![Untitled 4](https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/8adfb99e-580b-4a71-9122-29916be4bc71)

![Untitled 5](https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/805b62d6-53d0-4d19-a84d-b6341fa6716f)

바로 실패!

---

- 이전 글
- [WeTri 인프라, 배포 구축기 ‐ 3](https://github.com/boostcampwm2023/iOS08-WeTri/wiki/WeTri-%EC%9D%B8%ED%94%84%EB%9D%BC,-%EB%B0%B0%ED%8F%AC-%EA%B5%AC%EC%B6%95%EA%B8%B0-%E2%80%90-3)

<br/>

- 다음 글
- [WeTri 인프라, 배포 구축기 ‐ 5](https://github.com/boostcampwm2023/iOS08-WeTri/wiki/WeTri-%EC%9D%B8%ED%94%84%EB%9D%BC,-%EB%B0%B0%ED%8F%AC-%EA%B5%AC%EC%B6%95%EA%B8%B0-%E2%80%90-5)

<br/>

- [WeTri 인프라, 배포 구축기 ‐ 1](https://github.com/boostcampwm2023/iOS08-WeTri/wiki/WeTri-%EC%9D%B8%ED%94%84%EB%9D%BC,-%EB%B0%B0%ED%8F%AC-%EA%B5%AC%EC%B6%95%EA%B8%B0-%E2%80%90-1)
- [WeTri 인프라, 배포 구축기 ‐ 2](https://github.com/boostcampwm2023/iOS08-WeTri/wiki/WeTri-%EC%9D%B8%ED%94%84%EB%9D%BC,-%EB%B0%B0%ED%8F%AC-%EA%B5%AC%EC%B6%95%EA%B8%B0-%E2%80%90-2)
- [WeTri 인프라, 배포 구축기 ‐ 6](https://github.com/boostcampwm2023/iOS08-WeTri/wiki/WeTri-%EC%9D%B8%ED%94%84%EB%9D%BC,-%EB%B0%B0%ED%8F%AC-%EA%B5%AC%EC%B6%95%EA%B8%B0-%E2%80%90-6)
- [WeTri 인프라, 배포 구축기 ‐ 7](https://github.com/boostcampwm2023/iOS08-WeTri/wiki/WeTri-%EC%9D%B8%ED%94%84%EB%9D%BC,-%EB%B0%B0%ED%8F%AC-%EA%B5%AC%EC%B6%95%EA%B8%B0-%E2%80%90-7)