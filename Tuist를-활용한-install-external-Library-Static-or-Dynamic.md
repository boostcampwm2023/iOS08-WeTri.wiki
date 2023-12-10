# Tuist를 활용한 install external Library Static or Dynamic

**Static** **Library**와 **Dynamic Library**는 서로 다른 부분들이 있습니다. 대표적인 것으로 용량이 커진다 라는 점 입니다. **Tuist**를 활용하여 **모듈화를** 진행 할 때 **외부 라이브러리가 중복** 참조되는 경우가 있습니다. 이럴 때 외부 라이브러리를 **Dynamic**으로 선언하는 방법에 대해서 공유하려고 합니다. 

### Step 1: external library 설치하기

- tuist를 통해서 어떤 식으로 라이브러리를 받아오는지 상세하게 명세
- tuist폴더 및에 다음과 같이 적으면 된다고 명세
    
    [Adding external dependencies | Tuist Documentation](https://docs.tuist.io/guides/third-party-dependencies/)
    
    ![image](https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/d5ed867e-1d75-49c7-9c03-c0ba0c50d7a7)
    

### Step 2: external Library를 static으로 혹은 dynamic으로 즐기기

- carthage, spm을 위한 생성자 파라미터에 배열을 넣을 수도 있지만, 따로 Dependencides를 넣을 수 있는 타입 존재
    
    ![image](https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/e938ad03-26b0-4a0f-b1bc-eeeb34dba048)
    
- 이 타입을 통해서 따로 선언하면 static or dynamic으로 선언 가능
     
    ![image](https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/834b792c-7aab-4f34-80e6-ebd2a112700e)


### Step 3: Project에 추가하기

![image](https://github.com/boostcampwm2023/iOS08-WeTri/assets/56383948/59ef47da-f574-44a0-94f5-c7e1fdd2d46e)
