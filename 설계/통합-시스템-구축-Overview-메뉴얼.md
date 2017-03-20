# 통합 시스템 구축

## 아키텍쳐 설계

- 마켓플레이스 recurring 구매 플로우

![](https://github.com/TheOpenCloudEngine/uEngine-bill/blob/master/document/images/wiki/overview-recurring.png)

- 마켓플레이스 one-time 구매 플로우

![](https://github.com/TheOpenCloudEngine/uEngine-bill/blob/master/document/images/wiki/overview-onetime.png)

- 환불 플로우

![](https://github.com/TheOpenCloudEngine/uEngine-bill/blob/master/document/images/wiki/refund-001.png)

![](https://github.com/TheOpenCloudEngine/uEngine-bill/blob/master/document/images/wiki/refund-002.png)

- 클라우드 환경 구축

![](https://github.com/TheOpenCloudEngine/uEngine-bill/blob/master/document/images/wiki/billing-pass.png)

- Payment flow case list

![](https://github.com/TheOpenCloudEngine/uEngine-bill/blob/master/document/images/wiki/pg-003.png)

![](https://github.com/TheOpenCloudEngine/uEngine-bill/blob/master/document/images/wiki/pg-004.png)

![](https://github.com/TheOpenCloudEngine/uEngine-bill/blob/master/document/images/wiki/pg-005.png)

![](https://github.com/TheOpenCloudEngine/uEngine-bill/blob/master/document/images/wiki/pg-006.png)

![](https://github.com/TheOpenCloudEngine/uEngine-bill/blob/master/document/images/wiki/pg-007.png)

![](https://github.com/TheOpenCloudEngine/uEngine-bill/blob/master/document/images/wiki/pg-008.png)

![](https://github.com/TheOpenCloudEngine/uEngine-bill/blob/master/document/images/wiki/pg-009.png)

## 기존 시스템 사용과 개발 영역 구분

- 기존 시스템 사용
  - 킬빌 서버
    - 페이팔 익스프레스 플러그인
    - 아날리틱스 플러그인
    - 이메일 노티피케이션 플러그인
    - 서브스크립션
    - 인보이스
    - 페이먼트

- 개발 영역
  - uEnegine bill
    - 서비스 프로바이더 & 수익분배
    - 카달로그 플러그인
    - UI