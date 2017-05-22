1) 페이팔 회원가입 후, [https://developer.paypal.com](https://developer.paypal.com) 로 이동한다.

2) 페이팔 개발자 사이트에서 판매자의 signature,login,password 를 발급받는다.

3) 빌링 서비스에서 테넌트를 생성한 후, 테넌트의 페이팔 판매자를 설정하도록 한다.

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

4) 빌링 서비스에서 어카운트와, 상품을 각각 한개씩 생성한다.

5) 어카운트의 페이팔 결제수단을 추가하기 위해, 어카운트를 위한 페이팔 결제 동의창을 생성한다.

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

6) 리턴받은 Response 의 Location 헤더 (페이팔 결제수락 URL) 로 접속한다.

7) 페이팔 결제동의창에서 테스트 구매계정으로 고르인 후, Agree 버튼을 클릭한다.

8) 5) 의 과정에서 입력한 return_url 로 리다이렉트될 때, 함께 넘어오는 token 파라메터를 사용하여 빌링 서비스에 다음의 api 를 호출한다.

 - POST /1.0/kb/accounts/{accountId}/paymentMethods  사용자의 결제수단을 추가한다.

```
"post": {
        "tags": [
          "1.0kbaccounts"
        ],
        "summary": "Add a payment method",
        "description": "",
        "operationId": "createPaymentMethod",
        "consumes": [
          "application/json"
        ],
        "produces": [
          "application/json"
        ],
        "parameters": [
          {
            "in": "body",
            "name": "body",
            "required": false,
            "schema": {
              "$ref": "#/definitions/PaymentMethodJson"
            }
          },
          {
            "name": "accountId",
            "in": "path",
            "required": true,
            "type": "string",
            "pattern": "\\w+-\\w+-\\w+-\\w+-\\w+"
          },
          {
            "name": "isDefault",
            "in": "query",
            "required": false,
            "type": "boolean",
            "default": false
          },
          {
            "name": "payAllUnpaidInvoices",
            "in": "query",
            "required": false,
            "type": "boolean",
            "default": false
          },
          {
            "name": "pluginProperty",
            "in": "query",
            "required": false,
            "type": "array",
            "items": {
              "type": "string"
            },
            "collectionFormat": "multi"
          },
          {
            "name": "X-Killbill-CreatedBy",
            "in": "header",
            "required": false,
            "type": "string"
          },
          {
            "name": "X-Killbill-Reason",
            "in": "header",
            "required": false,
            "type": "string"
          },
          {
            "name": "X-Killbill-Comment",
            "in": "header",
            "required": false,
            "type": "string"
          }
        ],
        "responses": {
          "400": {
            "description": "Invalid account id supplied"
          },
          "404": {
            "description": "Account not found"
          }
        }
      }
    },
```

9) 정상적으로 결제 수단이 생성되었는지 확인한다.

 - GET	/1.0/kb/accounts/{accountId}/paymentMethods 사용자의 결제수단을 조회한다.

```
"get": {
        "tags": [
          "1.0kbaccounts"
        ],
        "summary": "Retrieve account payment methods",
        "description": "",
        "operationId": "getPaymentMethods",
        "produces": [
          "application/json"
        ],
        "parameters": [
          {
            "name": "accountId",
            "in": "path",
            "required": true,
            "type": "string",
            "pattern": "\\w+-\\w+-\\w+-\\w+-\\w+"
          },
          {
            "name": "withPluginInfo",
            "in": "query",
            "required": false,
            "type": "boolean",
            "default": false
          },
          {
            "name": "pluginProperty",
            "in": "query",
            "required": false,
            "type": "array",
            "items": {
              "type": "string"
            },
            "collectionFormat": "multi"
          },
          {
            "name": "audit",
            "in": "query",
            "required": false,
            "type": "string",
            "default": "NONE"
          }
        ],
        "responses": {
          "200": {
            "description": "successful operation",
            "schema": {
              "type": "array",
              "items": {
                "$ref": "#/definitions/PaymentMethodJson"
              }
            }
          },
          "400": {
            "description": "Invalid account id supplied"
          },
          "404": {
            "description": "Account not found"
          }
        }
      },
```

10) 사용자 결제 수단 리프레쉬 테스트를 한다.

 - POST /1.0/kb/accounts/{accountId}/paymentMethods/refresh 사용자의 결제수단을 리프레쉬한다.

```
"post": {
        "tags": [
          "1.0kbaccounts"
        ],
        "summary": "Refresh account payment methods",
        "description": "",
        "operationId": "refreshPaymentMethods",
        "produces": [
          "application/json"
        ],
        "parameters": [
          {
            "name": "accountId",
            "in": "path",
            "required": true,
            "type": "string",
            "pattern": "\\w+-\\w+-\\w+-\\w+-\\w+"
          },
          {
            "name": "pluginName",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "pluginProperty",
            "in": "query",
            "required": false,
            "type": "array",
            "items": {
              "type": "string"
            },
            "collectionFormat": "multi"
          },
          {
            "name": "X-Killbill-CreatedBy",
            "in": "header",
            "required": false,
            "type": "string"
          },
          {
            "name": "X-Killbill-Reason",
            "in": "header",
            "required": false,
            "type": "string"
          },
          {
            "name": "X-Killbill-Comment",
            "in": "header",
            "required": false,
            "type": "string"
          }
        ],
        "responses": {
          "400": {
            "description": "Invalid account id supplied"
          },
          "404": {
            "description": "Account not found"
          }
        }
      }
```

11) 생성한 사용자의 결제 수단을 기본 결제수단으로 지정해본다. 구독 결제가 일어날 경우 기본 결제수단으로 결제가 진행되어야 한다.

 - PUT	/1.0/kb/accounts/{accountId}/paymentMethods/{paymentMethodId}/setDefault 주어진 결제수단을 사용자의 기본 결제수단으로 지정한다.

```
"put": {
        "tags": [
          "1.0kbaccounts"
        ],
        "summary": "Set the default payment method",
        "description": "",
        "operationId": "setDefaultPaymentMethod",
        "consumes": [
          "application/json"
        ],
        "produces": [
          "application/json"
        ],
        "parameters": [
          {
            "name": "accountId",
            "in": "path",
            "required": true,
            "type": "string",
            "pattern": "\\w+-\\w+-\\w+-\\w+-\\w+"
          },
          {
            "name": "paymentMethodId",
            "in": "path",
            "required": true,
            "type": "string",
            "pattern": "\\w+-\\w+-\\w+-\\w+-\\w+"
          },
          {
            "name": "payAllUnpaidInvoices",
            "in": "query",
            "required": false,
            "type": "boolean",
            "default": false
          },
          {
            "name": "pluginProperty",
            "in": "query",
            "required": false,
            "type": "array",
            "items": {
              "type": "string"
            },
            "collectionFormat": "multi"
          },
          {
            "name": "X-Killbill-CreatedBy",
            "in": "header",
            "required": false,
            "type": "string"
          },
          {
            "name": "X-Killbill-Reason",
            "in": "header",
            "required": false,
            "type": "string"
          },
          {
            "name": "X-Killbill-Comment",
            "in": "header",
            "required": false,
            "type": "string"
          }
        ],
        "responses": {
          "400": {
            "description": "Invalid account id or payment method id supplied"
          },
          "404": {
            "description": "Account not found"
          }
        }
      }
```

12) 사용자의 결제 수단이 만들어졌으므로, 실제 결제를 진행하여 본다. 결제는 chargeback, purchase, refund 를 테스트해본다.

 - POST /1.0/kb/accounts/{accountId}/payments 사용자의 결제수단으로 결제를 진행한다.

```
"post": {
        "tags": [
          "1.0kbaccounts"
        ],
        "summary": "Trigger a payment (authorization, purchase or credit)",
        "description": "",
        "operationId": "processPayment",
        "consumes": [
          "application/json"
        ],
        "produces": [
          "application/json"
        ],
        "parameters": [
          {
            "in": "body",
            "name": "body",
            "required": false,
            "schema": {
              "$ref": "#/definitions/PaymentTransactionJson"
            }
          },
          {
            "name": "accountId",
            "in": "path",
            "required": true,
            "type": "string",
            "pattern": "\\w+-\\w+-\\w+-\\w+-\\w+"
          },
          {
            "name": "paymentMethodId",
            "in": "query",
            "required": false,
            "type": "string"
          },
          {
            "name": "controlPluginName",
            "in": "query",
            "required": false,
            "type": "array",
            "items": {
              "type": "string"
            },
            "collectionFormat": "multi"
          },
          {
            "name": "pluginProperty",
            "in": "query",
            "required": false,
            "type": "array",
            "items": {
              "type": "string"
            },
            "collectionFormat": "multi"
          },
          {
            "name": "X-Killbill-CreatedBy",
            "in": "header",
            "required": false,
            "type": "string"
          },
          {
            "name": "X-Killbill-Reason",
            "in": "header",
            "required": false,
            "type": "string"
          },
          {
            "name": "X-Killbill-Comment",
            "in": "header",
            "required": false,
            "type": "string"
          }
        ],
        "responses": {
          "201": {
            "description": "Payment transaction created successfully"
          },
          "400": {
            "description": "Invalid account id supplied"
          },
          "402": {
            "description": "Transaction declined by gateway"
          },
          "404": {
            "description": "Account not found"
          },
          "422": {
            "description": "Payment is aborted by a control plugin"
          },
          "502": {
            "description": "Failed to submit payment transaction"
          },
          "503": {
            "description": "Payment in unknown status, failed to receive gateway response"
          },
          "504": {
            "description": "Payment operation timeout"
          }
        }
      }
```

13) 결제 내역을 조회해보도록 한다.

 - GET	/1.0/kb/accounts/{accountId}/payments 사용자의 결제내역을 가져온다.

```
"get": {
        "tags": [
          "1.0kbaccounts"
        ],
        "summary": "Retrieve account payments",
        "description": "",
        "operationId": "getPayments",
        "produces": [
          "application/json"
        ],
        "parameters": [
          {
            "name": "accountId",
            "in": "path",
            "required": true,
            "type": "string",
            "pattern": "\\w+-\\w+-\\w+-\\w+-\\w+"
          },
          {
            "name": "audit",
            "in": "query",
            "required": false,
            "type": "string",
            "default": "NONE"
          },
          {
            "name": "pluginProperty",
            "in": "query",
            "required": false,
            "type": "array",
            "items": {
              "type": "string"
            },
            "collectionFormat": "multi"
          },
          {
            "name": "withPluginInfo",
            "in": "query",
            "required": false,
            "type": "boolean",
            "default": false
          },
          {
            "name": "withAttempts",
            "in": "query",
            "required": false,
            "type": "boolean",
            "default": false
          }
        ],
        "responses": {
          "200": {
            "description": "successful operation",
            "schema": {
              "type": "array",
              "items": {
                "$ref": "#/definitions/PaymentJson"
              }
            }
          },
          "400": {
            "description": "Invalid account id supplied"
          }
        }
      },
```
