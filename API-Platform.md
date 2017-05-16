# API 플랫폼
API에 대한 쉬운 관리, 모니터링 및 유료화 그리고, API에 대한 편리한 사용법, 샘플 코드 및 메뉴얼 제공하는 시나리오가 필요하게 되었는데, 이를 하나의 플랫폼 형태로 묶어 놓은 것

* API에 대한 단일 진입 포인트 역할을 하는 게이트 웨이
* API 문서나 샘플 코드들을 제공하는 API 포탈
* API 서비스 상황을 모니터링할 수 있는 관리 모니터링 기능

## 제품군
### SOA(Service Oriented Architecture) 진영
#### 특징
* ESB(Enterprise Service Bus) 기반
* API에 대한 워크 플로우 기능이 매우 강력

<br/>※ 워크 플로우 기능 : 메세지를 변경하거나 라우팅 또는 다른 기능을 추가하는 부분이 매우 강력

#### 제품군
* MuleSoft
* WSO2의 API 플랫폼

### 기타
#### 특징
* 워크 플로우 기능은 약한 반면, 유료화 모델이나 다양한 사용자 계층 지원 그리고 무엇보다 포탈이 매우 강력

#### 제품군
* apigee : 클라우드 형 서비스
* 3scale
* Mashery : 클라우드 형 서비스
* Layer 7(CA)

<br/>※ 클라우드 형 서비스 : 
개발사나 개발자가 API를 개발하고, API 서비스는 클라우드에 설치된 이 API 플랫폼을 통해서 하면, 이 플랫폼이 중간에 Gateway 역할로써 API에 대한 워크플로우 기능 및 모니터링 기능등을 제공하면서 함께, 포탈등의 부가 기능을 제공

## 주요 기능
![API 플랫폼 주요 기능](http://cfile2.uf.tistory.com/image/21178642526FDBDF246466)

### API 인증
* API Key를 발급
* 주로 OAuth 기반

### SLA(Service Level Agreement) management
* 서비스에 대해서 약속한 수준의 비기능 요건을 만족해주는 것
* 예) API 사용자별로 하루에 1000건의 call을 제공