# Tuist에서 Project를 정상 작성했는데, Source 폴더가 안보인다면?

### Project.swift 에서 Source, Resource 폴더를 바르게 잡았는데 xcworkspace 에서 안보일 때

- 다음과 같이 Project.swift 설정
    
![Untitled](https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/ee556fe9-4114-428e-abea-917a37dcb438)
    
![Untitled 1](https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/67bcf34e-0a5d-4fc0-a6c6-5bb25b73f236)

    
    

- tuist geneate 을 통해서 .xcworkspace 을 만들면 폴더가 안보이는 현상이 있을 수 있음
    
![Untitled 2](https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/b9a01415-1de7-4898-b122-8d246b919050)

### 해결 방법

- 폴더를 제대로 잡았지만, Soruces와 Resources의 폴더가 비어 있기 때문
- 폴더에 아무 파일이나 넣어주면 해결

![Untitled 3](https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/dd75f833-5cec-4e4b-8e26-b284d8e703af)

