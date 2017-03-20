# 페이먼트 메소드와 recurring, one time payment 관계

- 테넌트 플러그인 설정 - 

```
curl -v \
     -X POST \
     -u admin:password \
     -H 'X-Killbill-ApiKey: sppark' \
     -H 'X-Killbill-ApiSecret: sppark' \
     -H 'X-Killbill-CreatedBy: admin' \
     -H 'Content-Type: text/plain' \
     -d ':paypal_express:
  :signature: "AFcWxV21C7fd0v3bYYYRCpSSRl31AMcE0Wek0G6Vp-SmFlXQb7CW1xmT"
  :login: "darkgodarkgo-facilitator_api1.gmail.com"
  :password: "KDAVR7W8W28AXL4F"' \
     http://127.0.0.1:8080/1.0/kb/tenants/uploadPluginConfig/killbill-paypal-express
```

- recurring -

1. paypal 플러그인 루비 코드중 /plugins/killbill-paypal-express/1.0/setup-checkout 는 플러그인의 http 로 다이렉트로 접근하는 경로이다. 이 경우는 플러그인이 billing agreement 를 요청하는 플로우로 인지하고 soap 를 통해 페이팔에 요청함.
2. return_url 을 비롯한 handshake 페이지 설정은 [https://developer.paypal.com/docs/classic/payflow/integration-guide/#configuring-hosted-checkout-pages](https://developer.paypal.com/docs/classic/payflow/integration-guide/#configuring-hosted-checkout-pages) 을 참조한다.

```
curl -v \
     -X POST \
     -u admin:password \
     -H 'X-Killbill-ApiKey: sppark' \
     -H 'X-Killbill-ApiSecret: sppark' \
     -H 'X-Killbill-CreatedBy: admin' \
     -H 'Content-Type: application/json' \
     -d '{
       "kb_account_id": "35fb0f48-d2c1-4631-ae34-0802f1e58cba",
       "currency": "USD",
       "options": {
         "return_url": "http://www.google.com/?q=SUCCESS",
         "cancel_return_url": "http://www.google.com/?q=FAILURE",
         "billing_agreement": {
           "description": "Your subscription"
         }
       }
     }' \
     http://127.0.0.1:8080/plugins/killbill-paypal-express/1.0/setup-checkout
```


1. 위의 리턴값의 Location 헤더에는 페이팔 체크아웃 유알엘이 있음. 사용자가 체크아웃 후 리턴될때 파라미터에 유알엘이 포함되었는 토큰이 리턴된다.
2. 리턴된 서블릿에서는 체크아웃 토큰으로 아래와 같이 호출해준다.
3. 킬빌이 페이먼트 메소드를 만드는데, 플러그인은 페이먼트 메소드의 플러그인 인포를 받아와서 token 키가 들어있으므로 페이팔과 billing agreement id 와 교환한다.

```
curl -v \
     -X POST \
     -u admin:password \
     -H 'X-Killbill-ApiKey: sppark' \
     -H 'X-Killbill-ApiSecret: sppark' \
     -H 'X-Killbill-CreatedBy: admin' \
     -H 'Content-Type: application/json' \
     -d '{
       "pluginName": "killbill-paypal-express",
       "pluginInfo": {
         "properties": [{
           "key": "token",
           "value": "EC-65A60870AD174950S"
         }]
       }
     }' \
     "http://127.0.0.1:8080/1.0/kb/accounts/35fb0f48-d2c1-4631-ae34-0802f1e58cba/paymentMethods"
```

-- one time--

//빈 페이먼트 메소드 생성(계속 재사용이므로 매번 만들 필요없음)

```
curl -v \
     -X POST \
     -u admin:password \
     -H 'X-Killbill-ApiKey: sppark' \
     -H 'X-Killbill-ApiSecret: sppark' \
     -H 'X-Killbill-CreatedBy: admin' \
     -H 'Content-Type: application/json' \
     -d '{
       "pluginName": "killbill-paypal-express",
       "pluginInfo": {}
     }' \
     "http://127.0.0.1:8080/1.0/kb/accounts/35fb0f48-d2c1-4631-ae34-0802f1e58cba/paymentMethods?isDefault=true"
```


//폼 디스크립터로 일회용 결제 요청. 이때 paypal_express_responses 테이블에 initiate_express_checkout 으로 토큰값과 레코드 생성.

```
curl -v \
     -X POST \
     -u admin:password \
     -H 'X-Killbill-ApiKey: sppark' \
     -H 'X-Killbill-ApiSecret: sppark' \
     -H 'X-Killbill-CreatedBy: admin' \
     -H 'Content-Type: application/json' \
     -d '{
       "formFields": [{
         "key": "amount",
         "value": 50
       },{
         "key": "currency",
         "value": "USD"
       }]
     }' \
     "http://127.0.0.1:8080/1.0/kb/paymentGateways/hosted/form/35fb0f48-d2c1-4631-ae34-0802f1e58cba"
```

```
{"kbAccountId":"35fb0f48-d2c1-4631-ae34-0802f1e58cba","formMethod":"GET","formUrl":"https://www.sandbox.paypal.com/cgi-bin/webscr?cmd=_express-checkout&token=EC-18G48074SP4179842","formFields":{"bn":"ActiveMerchant","amount":"50","cmd":"_ext-enter","no_note":"1","redirect_cmd":"_xclick","no_shipping":"1","item_name":"Store purchase","address_override":"0","charset":"utf-8","quantity":"1","currency_code":"USD"},"properties":{"token":"EC-18G48074SP4179842"},"auditLogs":null}
```

1. 생성 또는 기존 존재하는(baid 를 사용하면 안됨) 페이먼트 메소드로 결제 요청
2. 요청시 플러그인은 해당 어카운트의 가장 마지막 initiate_express_checkout 레코드의 토큰값으로 PG 에 요청
3. PG 는 전단계의 checkout 시의 currency 와 amount 가 틀릴경우 리젝트.

```
curl -v \
     -X POST \
     -u admin:password \
     -H 'X-Killbill-ApiKey: sppark' \
     -H 'X-Killbill-ApiSecret: sppark' \
     -H 'X-Killbill-CreatedBy: admin' \
     -H 'Content-Type: application/json' \
     -d '{
       "transactionType": "PURCHASE",
       "amount": "50",
       "currency": "USD"
     }' \
     "http://127.0.0.1:8080/1.0/kb/accounts/35fb0f48-d2c1-4631-ae34-0802f1e58cba/payments?paymentMethodId=68b77a3f-ce82-412e-adb7-210b4953005a"
```

-- one time more easy --

reference transaction 페이먼트 메소드로만 계속 사용하면 된다.


-- 서브스크립션 빌링, 일회성 payment, 페이먼트 메소드와의 관계.

1.서브스크립션 빌링은 인보이스가 생성되는 시기에 디폴트 페이먼트 메소드를 사용한다. (서브스크립션과 페이먼트 메소드는 직접적인 릴레이션이 없다)
2.일회성 payment (강제 페이먼트 발생)은 페이먼트 메소드를 지정할 수 있다.

-- 서비스 시 사용자에게 페이먼트 메소드의 자율성 부여 범위.

case1) 사용자는 구독 모델마다 페이먼트 메소드를 다르게 할 수 있다.
case2) 사용자는 리커링 구독을 위해서는 하나의 페이먼트 메소드만 사용할 수 있다.(디폴트 페이먼트 메소드)

-- 서비스 시 하나의 구독이 결제 실패가 났을 경우 관리자가 사용자에게 요청할 수 있는 시나리오

1. 페이먼트 메소드(빌링 어그리먼트 동의) 를 등록하는 PG 페이지의 링크를 담은 이메일을 사용자에게 발송하며, 양해를 구한다.
2. Invalid Time Zone Reject during paypal billing agreement checkout.  why? => UTC 이외에는 되지가 않고있음.