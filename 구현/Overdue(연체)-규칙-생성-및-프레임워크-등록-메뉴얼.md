## 연체 발생 테스트 플러그인

1. 결제 테스트 플러그인 설치

```
curl -v \
-u admin:password \
-H "Content-Type: application/json" \
-H 'X-Killbill-CreatedBy: stephane' \
-X POST \
--data-binary '{"systemCommandType":"true","nodeCommandType":"INSTALL_PLUGIN","nodeCommandProperties":[{"key":"pluginKey", "value":"payment-test"},{"key":"pluginArtifactId", "value": "payment-test-plugin"},{"key":"pluginGroupId", "value": "org.kill-bill.billing.plugin.ruby"}, {"key": "pluginType", "value": "ruby"} ]}' \
"http://127.0.0.1:8080/1.0/kb/nodesInfo"
```

2. 플러그인 재시작

```
curl -v \
-u admin:password \
-H "Content-Type: application/json" \
-H 'X-Killbill-CreatedBy: stephane' \
-X POST \
--data-binary '{"systemCommandType":true,"nodeCommandType":"RESTART_PLUGIN","nodeCommandProperties":[{"key":"pluginKey","value":"payment-test"}]}' \
"http://127.0.0.1:8080/1.0/kb/nodesInfo"
```

3. 테스트 플러그인의 결제 트랜잭션을 실패로 전송하도록 설정

```
curl -v \
-u'admin:password' \
-H "X-Killbill-ApiKey: sppark" \
-H "X-Killbill-ApiSecret: sppark" \
-H "Content-Type: application/json" \
-H 'X-Killbill-CreatedBy: demo' \
-X POST \
--data-binary '{"CONFIGURE_ACTION":"ACTION_RETURN_PLUGIN_STATUS_ERROR", "METHODS":"purchase_payment"}' \
 -v 'http://127.0.0.1:8080/plugins/killbill-payment-test/configure'
```

# 결제 재시도 설정

## 시스템의 디폴트 결제 재시도 설정

```
org.killbill.payment.retry.days=1,1,1
```

뒤의 1,1,1 은 하루단위로 세번에 걸쳐 결제 재시도를 한다는 의미이다.

## 테넌트별 결제 재시도 설정

```
curl -v \
-u admin:password \
-H "X-Killbill-ApiKey: sppark" \
-H 'X-Killbill-ApiSecret: sppark' \
-H "Content-Type: text/plain" \
-H 'X-Killbill-CreatedBy: stephane' \
-X POST \
--data-binary '{"org.killbill.payment.retry.days":"1,1,1"}' \
"http://127.0.0.1:8080/1.0/kb/tenants/uploadPerTenantConfig"
```

## 유엔진 빌링 api 와 연계

리트라이 세팅 get

```
유엔진 빌링
GET /rest/v1/retry

킬빌
curl -X GET 
--header 'Accept: application/json' 
--header 'X-Killbill-ApiKey: sppark' 
--header 'X-Killbill-ApiSecret: sppark' 
--header 'Authorization: Basic YWRtaW46cGFzc3dvcmQ=' 'http://localhost:8080/1.0/kb/tenants/uploadPerTenantConfig/PER_TENANT_CONFIG/search'

[
  {
    "key": "PER_TENANT_CONFIG",
    "values": [
      "{\"org.killbill.payment.retry.days\":\"1,1,1\"}"
    ]
  }
]

response 의 array 중 key 가 PER_TENANT_CONFIG 인 오브젝트의 values 중 org.killbill.payment.retry.days 키 값을

{
   retry : 1,1,1
}
으로 반환한다.
```

리트라이 세팅 post

```
유엔진 빌링
POST /rest/v1/retry
body
{
    retry: 1,1,1
}

킬빌
 curl -v \
-u admin:password \
-H "X-Killbill-ApiKey: sppark" \
-H 'X-Killbill-ApiSecret: sppark' \
-H "Content-Type: text/plain" \
-H 'X-Killbill-CreatedBy: stephane' \
-X POST \
--data-binary '{"org.killbill.payment.retry.days":"1,1,1"}' \
"http://127.0.0.1:8080/1.0/kb/tenants/uploadPerTenantConfig"
```





