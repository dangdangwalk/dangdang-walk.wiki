<p align="center">
  <img src="https://github.com/jihwooon/dangdang-walk/assets/68071599/0426836a-8b79-453d-b57e-6dcc1d23f8d6">
</p>

<p align="center"> 견주와 반려견이 함께 산책을 통해 건강을 관리하자 “DangDangWalk App” ​입니다. <p/>
<br><br>

# **프로젝트 소개**

### 구성원

|이름|포지션|Github|
|------|------|------|
|이길영|FrontEnd|https://github.com/supremgy/|
|이준형|FrontEnd|https://github.com/goddls123|
|이민철|FrontEnd|https://github.com/autroshot|
|조안나|BackEnd|https://github.com/opehn|
|황재경|BackEnd|https://github.com/do0ori|
|안지환|BackEnd|https://github.com/jihwooon|


### 핵심 키워드

1. 무중단 배포
    - RestAPI는 1요청 1응답이라는 수동적인 한계가 있음
    - 전투 로그 등 서버의 처리 경과를 수시로 출력해야하기 때문에
      서버가 능동적으로 통신을 할 수 있는 웹소켓 기반의 서버 구축
    - 쉬운 WS 구현 및 자체적인 테스트 환경 제공하는 Socket.io
2. Auth 인증/인가
    - 트래픽이 몰리는 서버의 부분만 유연하게 스케일링하기 위해 Microservice 도입
    - EKS&K8S vs EC2&ASG
    - 프로젝트 기간의 시간적 한계로 EC2 인스턴스 단위의 오토스케일링 적용
    - ASG, ELB, Route53, CloudWatch 등 AWS 서비스를 함께 사용하여 유지관리
3. Worker Thread
    - 전투연산 등 IO대비 CPU연산의 비중이 큰 작업들이 존재하며
      해당 작업들에 트래픽이 치중되는 상황이 예상
    - 따라서 멀티스레드 환경을 구성하여 메인 스레드에서는 IO처리에만 집중하고,
      전투연산 등의 작업은 Worker Thread에 할당하여 처리 
<br><br>



# 아키텍쳐

![아키텍처](https://github.com/jihwooon/dangdang-walk/assets/68071599/96568db5-1ea5-4f4d-a2df-b5eaa432a250)

<br><br>

# 기술스택
![기술스택](https://github.com/jihwooon/dangdang-walk/assets/68071599/ed253a68-0050-4589-8e58-125c09cd3d12)

<br><br><br>

# ERD
<img width="1143" alt="ERD" src="https://github.com/jihwooon/dangdang-walk/assets/68071599/fd0fa903-af82-422d-98d6-33bce77e276d">

<br><br><br>
# **기술적인 도전 및 트러블 슈팅**

### Docker Multi-stage 빌드 최적화 하기
```
💥 문제 상황

✅ 해결 방안
```

<br>

### 배포 환경에서 Cookie 사용하기
```
💥 문제 상황

✅ 해결 방안
```
<br>

### 로그인 상태 관리 캐싱 문제
```
💥 문제 상황

✅ 해결 방안
```

<br>

### 공통 컴포넌트 Button에서 프롭에 color 사용하기

```
💥 문제 상황

✅ 해결 방안
```
  
<br>

### 🔹 Redis를 활용한 전투정보 캐싱

      -  서비스의 규모가 커짐에 따라 사용자 정보를 불러올 때 매번 DB에 접속하는 방식에서 성능적인 이슈 발생 가능성 ↑

      -  업데이트가 자주 일어나지 않고 반복적으로 동일한 결과를 출력하는 경우가 많음
         → 메모리에 저장(캐싱)해두면 DB의 부하는 감소하고 속도는 향상

<br>

### 🔹 유저 랜덤 테스트 시나리오 작성

      -  문제:
         복합적인 부하 테스트를 위해 사용자가 서비스내에서 경험할 수 있는 다양한 시나리오가 필요
         
      -  각각의 액션을 테스트 유닛으로 먼저 정의하고,
         게임 내 각 단계에서 이어질 수 있는 액션별로 정리
         
      - 유닛 테스트의 결과가 다음 유닛 테스트의 매개변수에 그대로 들어가는 순환식 코드
      
      - 빈도가 잦은 액션들도 반영하여 가능한 있을법한 시나리오 유도


<br><br>


