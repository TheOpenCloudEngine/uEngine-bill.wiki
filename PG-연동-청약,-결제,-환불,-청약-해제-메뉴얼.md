# Swagger Spec Test

## paymentMethod	

### GET	/1.0/kb/accounts/{accountId}/paymentMethods	

사용자의 결제수단을 조회한다.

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

### POST /1.0/kb/accounts/{accountId}/paymentMethods	

사용자의 결제수단을 추가한다.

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

### POST /1.0/kb/accounts/{accountId}/paymentMethods/refresh	

사용자의 결제수단을 리프레쉬한다.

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

### PUT	/1.0/kb/accounts/{accountId}/paymentMethods/{paymentMethodId}/setDefault	

주어진 결제수단을 사용자의 기본 결제수단으로 지정한다.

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

## payment	

### GET	/1.0/kb/accounts/{accountId}/payments	

사용자의 결제내역을 가져온다.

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

### POST /1.0/kb/accounts/{accountId}/payments	

사용자의 결제수단으로 결제를 진행한다.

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

# Swagger Spec Test - Response Definition

## PaymentMethodJson

```
[
  {
    "paymentMethodId": "ba894c1f-634b-4664-81e5-db0699e1adfe",
    "externalKey": "ba894c1f-634b-4664-81e5-db0699e1adfe",
    "accountId": "94d360e1-985c-48b1-b784-9a4fe8fadcd4",
    "isDefault": true,
    "pluginName": "__EXTERNAL_PAYMENT__",
    "pluginInfo": {
      "externalPaymentMethodId": "unknown",
      "isDefaultPaymentMethod": false,
      "properties": []
    },
    "auditLogs": [
      {
        "changeType": "INSERT",
        "changeDate": "2017-02-25T13:38:12.000Z",
        "changedBy": "admin",
        "reasonCode": null,
        "comments": null,
        "userToken": "859f429b-1f3c-4e1a-8cb0-839e6c97afbe"
      }
    ]
  }
]
```

## PaymentJson

```
[
  {
    "accountId": "94d360e1-985c-48b1-b784-9a4fe8fadcd4",
    "paymentId": "b35b9c2e-0206-423f-ba31-ebdc8db015a4",
    "paymentNumber": "230",
    "paymentExternalKey": "628c2d20-feb1-4bd0-ae43-6b5fc96526f1",
    "authAmount": 0,
    "capturedAmount": 0,
    "purchasedAmount": 0.19,
    "refundedAmount": 0,
    "creditedAmount": 0,
    "currency": "USD",
    "paymentMethodId": "ba894c1f-634b-4664-81e5-db0699e1adfe",
    "transactions": [
      {
        "transactionId": "51a31dc3-c60f-4c84-b610-089b1a81863d",
        "transactionExternalKey": "db7b0f5d-f403-4d39-88ff-d924b7184dc1",
        "paymentId": "b35b9c2e-0206-423f-ba31-ebdc8db015a4",
        "paymentExternalKey": "628c2d20-feb1-4bd0-ae43-6b5fc96526f1",
        "transactionType": "PURCHASE",
        "amount": 0.19,
        "currency": "USD",
        "effectiveDate": "2017-02-25T13:39:56.000Z",
        "processedAmount": 0.19,
        "processedCurrency": "USD",
        "status": "SUCCESS",
        "gatewayErrorCode": null,
        "gatewayErrorMsg": null,
        "firstPaymentReferenceId": null,
        "secondPaymentReferenceId": null,
        "properties": null,
        "auditLogs": [
          {
            "changeType": "INSERT",
            "changeDate": "2017-02-25T13:39:56.000Z",
            "changedBy": "admin",
            "reasonCode": null,
            "comments": null,
            "userToken": "c3fb5084-1457-4e82-a2db-190dcb631b88"
          },
          {
            "changeType": "UPDATE",
            "changeDate": "2017-02-25T13:39:56.000Z",
            "changedBy": "admin",
            "reasonCode": null,
            "comments": null,
            "userToken": "c3fb5084-1457-4e82-a2db-190dcb631b88"
          }
        ]
      }
    ],
    "paymentAttempts": [
      {
        "accountId": "94d360e1-985c-48b1-b784-9a4fe8fadcd4",
        "paymentMethodId": "ba894c1f-634b-4664-81e5-db0699e1adfe",
        "paymentExternalKey": "628c2d20-feb1-4bd0-ae43-6b5fc96526f1",
        "transactionId": "51a31dc3-c60f-4c84-b610-089b1a81863d",
        "transactionExternalKey": "db7b0f5d-f403-4d39-88ff-d924b7184dc1",
        "transactionType": "PURCHASE",
        "effectiveDate": "2017-02-25T13:39:56.000Z",
        "stateName": "SUCCESS",
        "amount": 0.19,
        "currency": "USD",
        "pluginName": "__INVOICE_PAYMENT_CONTROL_PLUGIN__",
        "pluginProperties": [
          {
            "key": "IPCD_INVOICE_ID",
            "value": "076bc7f4-559e-41a7-b549-e4cd1eb29549",
            "isUpdatable": false
          }
        ],
        "auditLogs": [
          {
            "changeType": "INSERT",
            "changeDate": "2017-02-25T13:39:56.000Z",
            "changedBy": "admin",
            "reasonCode": null,
            "comments": null,
            "userToken": "c3fb5084-1457-4e82-a2db-190dcb631b88"
          },
          {
            "changeType": "UPDATE",
            "changeDate": "2017-02-25T13:39:56.000Z",
            "changedBy": "admin",
            "reasonCode": null,
            "comments": null,
            "userToken": "c3fb5084-1457-4e82-a2db-190dcb631b88"
          }
        ]
      }
    ],
    "auditLogs": [
      {
        "changeType": "INSERT",
        "changeDate": "2017-02-25T13:39:56.000Z",
        "changedBy": "admin",
        "reasonCode": null,
        "comments": null,
        "userToken": "c3fb5084-1457-4e82-a2db-190dcb631b88"
      },
      {
        "changeType": "UPDATE",
        "changeDate": "2017-02-25T13:39:56.000Z",
        "changedBy": "admin",
        "reasonCode": null,
        "comments": null,
        "userToken": "c3fb5084-1457-4e82-a2db-190dcb631b88"
      }
    ]
  },
  {
    "accountId": "94d360e1-985c-48b1-b784-9a4fe8fadcd4",
    "paymentId": "c2afeaf8-b1b0-4908-995c-6d4e5911af15",
    "paymentNumber": "231",
    "paymentExternalKey": "932c32e1-ccfd-4246-9e38-aba5f67d0588",
    "authAmount": 0,
    "capturedAmount": 0,
    "purchasedAmount": 2.95,
    "refundedAmount": 0,
    "creditedAmount": 0,
    "currency": "USD",
    "paymentMethodId": "ba894c1f-634b-4664-81e5-db0699e1adfe",
    "transactions": [
      {
        "transactionId": "b30579fd-285c-48ab-b6e5-6d467eb93127",
        "transactionExternalKey": "256943b7-4562-4c2c-9f2a-e8dc2f150043",
        "paymentId": "c2afeaf8-b1b0-4908-995c-6d4e5911af15",
        "paymentExternalKey": "932c32e1-ccfd-4246-9e38-aba5f67d0588",
        "transactionType": "PURCHASE",
        "amount": 2.95,
        "currency": "USD",
        "effectiveDate": "2017-02-25T13:39:56.000Z",
        "processedAmount": 2.95,
        "processedCurrency": "USD",
        "status": "SUCCESS",
        "gatewayErrorCode": null,
        "gatewayErrorMsg": null,
        "firstPaymentReferenceId": null,
        "secondPaymentReferenceId": null,
        "properties": null,
        "auditLogs": [
          {
            "changeType": "INSERT",
            "changeDate": "2017-02-25T13:39:56.000Z",
            "changedBy": "admin",
            "reasonCode": null,
            "comments": null,
            "userToken": "c3fb5084-1457-4e82-a2db-190dcb631b88"
          },
          {
            "changeType": "UPDATE",
            "changeDate": "2017-02-25T13:39:56.000Z",
            "changedBy": "admin",
            "reasonCode": null,
            "comments": null,
            "userToken": "c3fb5084-1457-4e82-a2db-190dcb631b88"
          }
        ]
      }
    ],
    "paymentAttempts": [
      {
        "accountId": "94d360e1-985c-48b1-b784-9a4fe8fadcd4",
        "paymentMethodId": "ba894c1f-634b-4664-81e5-db0699e1adfe",
        "paymentExternalKey": "932c32e1-ccfd-4246-9e38-aba5f67d0588",
        "transactionId": "b30579fd-285c-48ab-b6e5-6d467eb93127",
        "transactionExternalKey": "256943b7-4562-4c2c-9f2a-e8dc2f150043",
        "transactionType": "PURCHASE",
        "effectiveDate": "2017-02-25T13:39:56.000Z",
        "stateName": "SUCCESS",
        "amount": 2.95,
        "currency": "USD",
        "pluginName": "__INVOICE_PAYMENT_CONTROL_PLUGIN__",
        "pluginProperties": [
          {
            "key": "IPCD_INVOICE_ID",
            "value": "c009b669-359a-479c-b4ad-895a69634637",
            "isUpdatable": false
          }
        ],
        "auditLogs": [
          {
            "changeType": "INSERT",
            "changeDate": "2017-02-25T13:39:56.000Z",
            "changedBy": "admin",
            "reasonCode": null,
            "comments": null,
            "userToken": "c3fb5084-1457-4e82-a2db-190dcb631b88"
          },
          {
            "changeType": "UPDATE",
            "changeDate": "2017-02-25T13:39:56.000Z",
            "changedBy": "admin",
            "reasonCode": null,
            "comments": null,
            "userToken": "c3fb5084-1457-4e82-a2db-190dcb631b88"
          }
        ]
      }
    ],
    "auditLogs": [
      {
        "changeType": "INSERT",
        "changeDate": "2017-02-25T13:39:56.000Z",
        "changedBy": "admin",
        "reasonCode": null,
        "comments": null,
        "userToken": "c3fb5084-1457-4e82-a2db-190dcb631b88"
      },
      {
        "changeType": "UPDATE",
        "changeDate": "2017-02-25T13:39:56.000Z",
        "changedBy": "admin",
        "reasonCode": null,
        "comments": null,
        "userToken": "c3fb5084-1457-4e82-a2db-190dcb631b88"
      }
    ]
  }
]
```