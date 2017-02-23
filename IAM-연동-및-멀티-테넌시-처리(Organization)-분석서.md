# IAM 연동

1. 빌링 서비스로 로그인시, IAM 인증서버로부터 토큰을 발급받아 전달해주어야 한다.
2. 발급받은 토큰으로 빌링 서비스 API 를 사용할 수 있어야 한다.
3. 빌링 서비스 내에 토큰 캐쉬 메모리 DB 를 구현하여 응답처리에 걸리는 시간을 최소화하도록 한다.

# 멀티테넌시(Organization)

1. 한명의 빌링 서비스 유저가 여러가지의 Organization 를 운영할 수 있도록 한다.
2. 각 Organization 은 다음과 같은 self-service 요소가 있다.

 - Company address for billing information and invoice template.
 - Timezone and Base currency setting
 - Organization email (primary, cc) setting

3. Organization 은 다수의 이메일을 등록할 수 있어야 한다. 등록된 이메일 중 primary 로 Notification 을 발송하되, 그 외 이메일계정으로 CC 로 추가한다.

 - Organization emails used to send notification event.
 - Primary email and CC email.
 - Rest apis for organization emails.



