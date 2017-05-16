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

### Mediation
* 들어온 API 호출에 대해서 변형을 가하는 것
* 예) 원래 API가 주문 API였다면, 나중에, 주문 API에 포인트 적립 API를 추가해준다거나 API version에 따라서 라우팅을 해주거나

#### Mediation 패턴
##### Routing
* 들어온 메세지에 대해서 라우팅 작업
* 예) 
  * 결재 시나리오에서 API request 필드에 국가 필드가 나뉘어져 있으면, 국가 필드에 따라서 API를 그 국가의 서버로 라우팅
  * 헤더에 정의된 API버전에 따라서 구 API서버나 새로운 버전의 API서버로 라우팅 하는 시나리오

##### Function adding
* 기존에 있던 API 기능에 새로운 기능을 추가
* 기존의 클라이언트나 서버의 구현의 변동없이 새로운 기능을 추가
* 예) 기존 구매 프로세스에서 포인트 적립 기능을 추가

##### Message Transformation
* 메세지 변경은 들어온 메세지를 다른 포맷으로 변경
* 단순하게는 JSON을 XML로 변경해준다거나 필드가 틀린것을 맵핑 해준다거나 
* 두 필드를 한필드로 합친다거나 
* 반대로 한필드를 여러 필드로 나눈다거나

### Monitoring
* API의 사용량
* 어떤 API가 많이 사용되는지
* 국가별, APP별 통계량
* 평균 응답 시간
* 서비스의 정상적인 상태 체크
* 예시
<br/>![API Traffic 모니터링](http://cfile3.uf.tistory.com/image/265AA543526FDBF6271BA1)

### Monetization(유료화 모델)
* API의 과금 정책 월단위, 사용자 단위, 호출 단말건,호출 건수별 등 다양한 정책을 적용할 수 있다.

#### Charging
* 이벤트 가격 적용, 또는 사용자 수나, API 호출 수를 구간 별로 나눠서 금액을 책정
* Charging을 하기 위해서는 누가? 어떤 디바이스가 언제? 어떤 API를 호출했는지 등의 Charging을 하기 위한 기초 로그 데이타를 수집하고, Charging이 끝난후에, 신용카드등을 통해서 Payment를 하게 되면, 서비스 국가에 따라서 세금을 내는 Taxation 그리고 세금을 땐 수익을 다시 API 제공자에게 분배 하는 정산 (Pay out)등의 인프라를 제공

### Portal
* API 사용자가 로그인을 한 후, API에 대한 사용법이나 샘플 또는 테스트 등을 할 수 있는 기능등을 제공
* API를 만드는 것도 중요하지만 편이성을 제공해서 API사용자가 잘 사용할 수 있데 하는 것이 중요
* [Swagger](https://github.com/wordnik/swagger-core) : API에 대한 메뉴얼 자동 생성 및 테스트 사이트 생성 기능을 제공(오픈소스)

## API Governance
* 여러 부서가 일을하는 경우, API 의 메세지 포맷이나 API URL의 Naming convention이 다른 일이 발생
* REST/JSON의 경우 WSDL과 같은 메세지 포맷에 대한 표준 자체가 없기 때문에 자유도가 증가하여 표준화가 매우 어렵다.
* API플랫폼을 사용하면 API 표준 준수를 강요할 수 있는 강제성을 통한 통제성을 확보함으로써 API를 중앙에서 집중 관리할 수 있는 장점


출처 : http://bcho.tistory.com/808 2013.10.30