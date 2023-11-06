### Folder Strategy

```
.
├── 📄 README.md
├── 📄 .gitignore
├── 📂 backend
│   └── 📄 ...
└── 📂 iOS
    └── 📄 ...
```

- 상위 폴더를 각각 분야별로 나눕니다.
- gitignore를 통합으로 관리합니다.

### Branch Strategy

![image.png](https://hackmd.io/_uploads/BkqiYQI7T.png)

- git flow를 사용합니다.
  - `main`: 배포 목적으로 사용하는 브랜치입니다.
  - `release`: 기능을 ...
  - `hotfixes`
  - `develop`
  - `feature`
  
- `develop`에서 `feature`를 분리할 때 **`feature/역할명/*`** 으로 작성합니다.
  - e.g. `feature/ios/*`, `feature/be/*`
- `feature`를 분리할 때 Notion Task 번호로 브랜치를 작성합니다.
  - e.g. `feature/ios/GWL-2`, `feature/be/GWL-124`


- merge 전략
`squash merge`
    - 선택한 이유?



<br/>

### 커밋 템플릿

#### 커밋 형식

```
feat: Implement A from B
```

| 타입 이름 |                내용                |
|--------|-----------------------------------|
| feat | 새로운 기능에 대한 커밋 |
| fix | 버그 수정에 대한 커밋 |
| build |빌드 관련 파일 수정 / 모듈 설치 또는 삭제에 대한 커밋 |
| chore | 그 외 자잘한 수정에 대한 커밋 |
| ci | ci관련 설정 수정에 대한 커밋 |
| docs | 문서 수정에 대한 커밋 |
| style | 코드 스타일 혹은 포맷 등에 관한 커밋 |
| refactor | 코드 리팩토링에 대한 커밋 |
| test | 테스트 코드 수정에 대한 커밋 |
| perf | 성능 개선에 대한 커밋 |

### 이슈 템플릿




<br/>