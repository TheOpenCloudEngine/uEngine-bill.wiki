1) IAM 에 uEngineSubscriptions/subscriptionsapi 스코프를 생성하고, trust 클라이언트를 생성한다.

2) 생성된 클라이언트에 uEngineSubscriptions/subscriptionsapi 스코프를 배정한다.

3) sppark / gosu23546 으로 IAM 에 유저를 생성한다.

4) 유엔진 빌링에서 아이디, 패스워드로 로그인하여 토큰을 받아온다.

# Auth
## POST /rest/v1/access_token

아이디, 패스워드로 로그인하여 토큰을 받아온다.

- Request
```
curl -X POST -H "Content-Type: application/x-www-form-urlencoded" -H "Cache-Control: no-cache" -H "Postman-Token: 7bddd9f8-c560-14ca-af3f-2df329be1be5" -d 'username=sppark&password=gosu23546&scope=uEngineSubscriptions/subscriptionsapi' "http://localhost:18080/rest/v1/access_token"
```

- Response

```
{
  "expires_in": 360000,
  "token_type": "JWT",
  "refresh_token": "b2e2b5aa-1cef-48d9-9536-701170615044",
  "access_token": "eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE0ODgyMTc1MzUsImNvbnRleHQiOnsic2NvcGVzIjoidUVuZ2luZVN1YnNjcmlwdGlvbnNcL3N1YnNjcmlwdGlvbnNhcGkiLCJ1c2VySWQiOiJmZmRmOTRjOTJmN2U0OGRhYjQxMzdlZjY2YjM3Y2VhMCIsImNsaWVudEtleSI6ImU3NGE5NTA1LWE4MTEtNDA3Zi1iNGY2LTEyOWI3YWYxYzcwMyIsInVzZXJOYW1lIjoic3BwYXJrIiwibWFuYWdlbWVudElkIjoiZGRmZWZlYzA3ODliNGRiZmIwMGM3MjU2MTFiYjY5NWUiLCJyZWZyZXNoVG9rZW4iOiJiMmUyYjVhYS0xY2VmLTQ4ZDktOTUzNi03MDExNzA2MTUwNDQiLCJ0eXBlIjoidXNlciIsImNsaWVudElkIjoiMmNlZTkwMjMxNjMyNGNkNGJiMmQ5NjQ4NzM5MDFlZWIifSwiaXNzIjoib2NlLmlhbSIsImNsYWltIjp7fSwiaWF0IjoxNDg3ODU3NTM1fQ.PJhCfsIme3dy9GJlW3W_rPWtdCt4JXR6vcX0tGUvSow",
  "status": 200
}
```

5) 발급받은 토큰의 정보가 잘 나오는지 테스트해본다.
 
## GET	/rest/v1/token_info	

토큰 정보를 알아낸다

- Request

```
curl -X GET -H "Content-Type: application/json" -H "Cache-Control: no-cache" -H "Postman-Token: 0b3b9011-3dd6-ce04-0265-faea542cf217" "http://localhost:18080/rest/v1/token_info?authorization=eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE0ODgyMTc1MzUsImNvbnRleHQiOnsic2NvcGVzIjoidUVuZ2luZVN1YnNjcmlwdGlvbnNcL3N1YnNjcmlwdGlvbnNhcGkiLCJ1c2VySWQiOiJmZmRmOTRjOTJmN2U0OGRhYjQxMzdlZjY2YjM3Y2VhMCIsImNsaWVudEtleSI6ImU3NGE5NTA1LWE4MTEtNDA3Zi1iNGY2LTEyOWI3YWYxYzcwMyIsInVzZXJOYW1lIjoic3BwYXJrIiwibWFuYWdlbWVudElkIjoiZGRmZWZlYzA3ODliNGRiZmIwMGM3MjU2MTFiYjY5NWUiLCJyZWZyZXNoVG9rZW4iOiJiMmUyYjVhYS0xY2VmLTQ4ZDktOTUzNi03MDExNzA2MTUwNDQiLCJ0eXBlIjoidXNlciIsImNsaWVudElkIjoiMmNlZTkwMjMxNjMyNGNkNGJiMmQ5NjQ4NzM5MDFlZWIifSwiaXNzIjoib2NlLmlhbSIsImNsYWltIjp7fSwiaWF0IjoxNDg3ODU3NTM1fQ.PJhCfsIme3dy9GJlW3W_rPWtdCt4JXR6vcX0tGUvSow"
```

- Response

```
{
  "level": 0,
  "docType": "oauth_user",
  "enable": true,
  "managementId": "ddfefec0789b4dbfb00c725611bb695e",
  "_rev": "6-b21e93548e8407ed02c2e7f1d90a4adf",
  "regDate": 1482836952675,
  "_id": "ffdf94c92f7e48dab4137ef66b37cea0",
  "userName": "sppark",
  "email": "sppark@uengine.org",
  "updDate": 1482839403504
}
```

6) test2 이름의 빌링 서비스 조직을 생성한다.

# organization	

## POST	/rest/v1/organization	

조직을 생성한다

- Request

```
curl -X POST -H "Authorization: eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE0ODgyMTc3NjgsImNvbnRleHQiOnsic2NvcGVzIjoidUVuZ2luZVN1YnNjcmlwdGlvbnNcL3N1YnNjcmlwdGlvbnNhcGkiLCJ1c2VySWQiOiJmZmRmOTRjOTJmN2U0OGRhYjQxMzdlZjY2YjM3Y2VhMCIsImNsaWVudEtleSI6ImU3NGE5NTA1LWE4MTEtNDA3Zi1iNGY2LTEyOWI3YWYxYzcwMyIsInVzZXJOYW1lIjoic3BwYXJrIiwibWFuYWdlbWVudElkIjoiZGRmZWZlYzA3ODliNGRiZmIwMGM3MjU2MTFiYjY5NWUiLCJyZWZyZXNoVG9rZW4iOiIzNDQwZjUzNC1iMzQ1LTRhNzUtYmIxYy0xZmNiYjJkODdiODQiLCJ0eXBlIjoidXNlciIsImNsaWVudElkIjoiMmNlZTkwMjMxNjMyNGNkNGJiMmQ5NjQ4NzM5MDFlZWIifSwiaXNzIjoib2NlLmlhbSIsImNsYWltIjp7fSwiaWF0IjoxNDg3ODU3NzY4fQ.Zov7zJSbbyBVk7eGGckfvAC0o6TESYzmVQ7kxG_ZyHI" -H "Content-Type: application/json" -H "Cache-Control: no-cache" -H "Postman-Token: b9c5c70d-e635-5b3d-ac61-275122a74883" -d '{
    "name": "test2",
    "fax": null,
    "website": null,
    "language_code": "en",
    "time_zone": "+00:00",
    "date_format": null,
    "currency": "USD",
    "is_active": "Y",
    "address1": null,
    "address2": null,
    "company_name": null,
    "city": null,
    "state_or_province": null,
    "country": "US",
    "postal_code": null,
    "phone": null,
    "notes": null
}' "http://localhost:18080/rest/v1/organization"
```

- Response

```
201 Created
```

7) 테넌트가 생성되었는지 확인하기 위해 사용자의 테넌트 리스트를 불러온다. 사용자의 정보는 토큰에 포함되어있다.

## GET	/rest/v1/organization	

조직 리스트를 가져온다

- Request

```
curl -X GET -H "Authorization: eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE0ODgyMTc3NjgsImNvbnRleHQiOnsic2NvcGVzIjoidUVuZ2luZVN1YnNjcmlwdGlvbnNcL3N1YnNjcmlwdGlvbnNhcGkiLCJ1c2VySWQiOiJmZmRmOTRjOTJmN2U0OGRhYjQxMzdlZjY2YjM3Y2VhMCIsImNsaWVudEtleSI6ImU3NGE5NTA1LWE4MTEtNDA3Zi1iNGY2LTEyOWI3YWYxYzcwMyIsInVzZXJOYW1lIjoic3BwYXJrIiwibWFuYWdlbWVudElkIjoiZGRmZWZlYzA3ODliNGRiZmIwMGM3MjU2MTFiYjY5NWUiLCJyZWZyZXNoVG9rZW4iOiIzNDQwZjUzNC1iMzQ1LTRhNzUtYmIxYy0xZmNiYjJkODdiODQiLCJ0eXBlIjoidXNlciIsImNsaWVudElkIjoiMmNlZTkwMjMxNjMyNGNkNGJiMmQ5NjQ4NzM5MDFlZWIifSwiaXNzIjoib2NlLmlhbSIsImNsYWltIjp7fSwiaWF0IjoxNDg3ODU3NzY4fQ.Zov7zJSbbyBVk7eGGckfvAC0o6TESYzmVQ7kxG_ZyHI" -H "Content-Type: application/json" -H "Cache-Control: no-cache" -H "Postman-Token: 2255064e-1b3b-e226-99bf-e9e526b6f1a8" "http://localhost:18080/rest/v1/organization"
```

- Response

```
[
  {
    "id": "3035ad7a-1810-447d-a17e-57fa4d98e85a",
    "name": "test2",
    "tenant_id": "06d4e0eb-abd9-497f-8f49-479ab76b619d",
    "tenant_external_key": "dd936bdf-7c94-417c-8ff7-ddc66fb985f5",
    "tenant_api_key": "dd936bdf-7c94-417c-8ff7-ddc66fb985f5",
    "tenant_api_secret": "dd936bdf-7c94-417c-8ff7-ddc66fb985f5",
    "tenant_api_salt": null,
    "fax": null,
    "website": null,
    "language_code": "en",
    "time_zone": "+00:00",
    "date_format": null,
    "currency": "USD",
    "is_active": "Y",
    "address1": null,
    "address2": null,
    "company_name": null,
    "city": null,
    "state_or_province": null,
    "country": "US",
    "postal_code": null,
    "phone": null,
    "notes": null,
    "reg_dt": "2017-01-30"
  },
  {
    "id": "39d2d99e-bab9-470b-aef7-abc1f964c8a5",
    "name": "test3",
    "tenant_id": "ff17e95f-2684-43be-81c4-3a8e0ab8bf13",
    "tenant_external_key": "5b1dadfc-ae44-45c3-80c0-ab659f30de0f",
    "tenant_api_key": "5b1dadfc-ae44-45c3-80c0-ab659f30de0f",
    "tenant_api_secret": "5b1dadfc-ae44-45c3-80c0-ab659f30de0f",
    "tenant_api_salt": null,
    "fax": null,
    "website": null,
    "language_code": "en",
    "time_zone": "+00:00",
    "date_format": null,
    "currency": "USD",
    "is_active": "Y",
    "address1": null,
    "address2": null,
    "company_name": null,
    "city": null,
    "state_or_province": null,
    "country": "US",
    "postal_code": null,
    "phone": null,
    "notes": null,
    "reg_dt": "2017-01-31"
  },
  {
    "id": "63268d61-d22f-470b-86fc-0594e5a52abe",
    "name": "forcs",
    "tenant_id": "d4d6ce0d-7894-4315-8e63-ac1609c341dd",
    "tenant_external_key": "e64ae145-1dc8-42a4-a8dc-aa08479a27aa",
    "tenant_api_key": "e64ae145-1dc8-42a4-a8dc-aa08479a27aa",
    "tenant_api_secret": "e64ae145-1dc8-42a4-a8dc-aa08479a27aa",
    "tenant_api_salt": null,
    "fax": "+82100000000",
    "website": "",
    "language_code": "en",
    "time_zone": "+00:00",
    "date_format": null,
    "currency": "USD",
    "is_active": null,
    "address1": "inovally C dong",
    "address2": null,
    "company_name": "FORCS co.",
    "city": "sungnam",
    "state_or_province": "AL",
    "country": "KR",
    "postal_code": "000-000",
    "phone": "+82100000000",
    "notes": null,
    "reg_dt": "2017-02-06"
  },
  {
    "id": "683a5435-7d79-4654-bf57-e40d84232d8f",
    "name": "uengine",
    "tenant_id": "b4b5f801-f510-4507-b018-a6a30e721eb9",
    "tenant_external_key": "3068e11c-de32-488b-bb37-b57698d8dd06",
    "tenant_api_key": "3068e11c-de32-488b-bb37-b57698d8dd06",
    "tenant_api_secret": "3068e11c-de32-488b-bb37-b57698d8dd06",
    "tenant_api_salt": null,
    "fax": null,
    "website": null,
    "language_code": "en",
    "time_zone": "+00:00",
    "date_format": null,
    "currency": "USD",
    "is_active": "Y",
    "address1": null,
    "address2": null,
    "company_name": null,
    "city": null,
    "state_or_province": null,
    "country": "US",
    "postal_code": null,
    "phone": null,
    "notes": null,
    "reg_dt": "2017-01-30"
  },
  {
    "id": "9ca979a5-81a4-4f58-a5b2-18f61bca7b30",
    "name": "test-organization",
    "tenant_id": "748c3148-6597-4707-9c76-ddc2eade5ab1",
    "tenant_external_key": "acd7e8eb-2c52-45d7-8512-54610134632e",
    "tenant_api_key": "acd7e8eb-2c52-45d7-8512-54610134632e",
    "tenant_api_secret": "acd7e8eb-2c52-45d7-8512-54610134632e",
    "tenant_api_salt": null,
    "fax": "+821040341807",
    "website": "http://naver.com",
    "language_code": "en",
    "time_zone": "+00:00",
    "date_format": null,
    "currency": "USD",
    "is_active": null,
    "address1": "학동역 7번 출구",
    "address2": null,
    "company_name": "uEngine solutions",
    "city": "안양시",
    "state_or_province": "안양9동",
    "country": "KR",
    "postal_code": "430-019",
    "phone": "+821040341807",
    "notes": null,
    "reg_dt": "2017-01-19"
  }
]
```

8) 조직 한건의 정보를 가져오도록 한다.

## GET	/rest/v1/organization{id}	

조직 한건의 정보를 가져온다

- Request

```
curl -X GET -H "Authorization: eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE0ODgyMTc5OTMsImNvbnRleHQiOnsic2NvcGVzIjoidUVuZ2luZVN1YnNjcmlwdGlvbnNcL3N1YnNjcmlwdGlvbnNhcGkiLCJ1c2VySWQiOiIxYTBiOTA5NTk3YzU0NjRiYjllN2FiMWMzYWVjMzFlNiIsImNsaWVudEtleSI6ImU3NGE5NTA1LWE4MTEtNDA3Zi1iNGY2LTEyOWI3YWYxYzcwMyIsInVzZXJOYW1lIjoic3BwYXJrMiIsIm1hbmFnZW1lbnRJZCI6ImRkZmVmZWMwNzg5YjRkYmZiMDBjNzI1NjExYmI2OTVlIiwicmVmcmVzaFRva2VuIjoiMjA3NjU4MmQtYzU3NS00YzA4LWI3ZWUtMWRhMWEwYWU4Nzc2IiwidHlwZSI6InVzZXIiLCJjbGllbnRJZCI6IjJjZWU5MDIzMTYzMjRjZDRiYjJkOTY0ODczOTAxZWViIn0sImlzcyI6Im9jZS5pYW0iLCJjbGFpbSI6e30sImlhdCI6MTQ4Nzg1Nzk5M30.kdkDeHy_IbhaOp2tv2Qp4qLb9P1omEjLrGZlu8zzbuc" -H "Content-Type: application/json" -H "Cache-Control: no-cache" -H "Postman-Token: fd818bff-6d5b-946b-dbaa-16758d3b1261" "http://localhost:18080/rest/v1/organization/d915682d-2e9f-4122-8a63-888ff2f48fdc"
```

- Response

```
{
  "id": "d915682d-2e9f-4122-8a63-888ff2f48fdc",
  "name": "forcs-test",
  "tenant_id": "cc057a83-3e6b-4499-942f-1205c390647b",
  "tenant_external_key": "c01f20dd-a7cf-4deb-bc13-05aae5eb1698",
  "tenant_api_key": "c01f20dd-a7cf-4deb-bc13-05aae5eb1698",
  "tenant_api_secret": "c01f20dd-a7cf-4deb-bc13-05aae5eb1698",
  "tenant_api_salt": null,
  "fax": "+82100000000",
  "website": "",
  "language_code": "en",
  "time_zone": "+00:00",
  "date_format": null,
  "currency": "USD",
  "is_active": null,
  "address1": "inovally C dong",
  "address2": null,
  "company_name": "unionnec",
  "city": "sungnam",
  "state_or_province": "AL",
  "country": "KR",
  "postal_code": "000-000",
  "phone": "+82100000000",
  "notes": null,
  "reg_dt": "2017-02-13"
}
```

9) 조직 한건의 정보를 수정해본다. test124 이름으로 변경하도록 해본다.

## PUT	/rest/v1/organization{id}	

조직 한건을 업데이트한다.

- Request

```
curl -X PUT -H "Authorization: eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE0ODgyMTc5OTMsImNvbnRleHQiOnsic2NvcGVzIjoidUVuZ2luZVN1YnNjcmlwdGlvbnNcL3N1YnNjcmlwdGlvbnNhcGkiLCJ1c2VySWQiOiIxYTBiOTA5NTk3YzU0NjRiYjllN2FiMWMzYWVjMzFlNiIsImNsaWVudEtleSI6ImU3NGE5NTA1LWE4MTEtNDA3Zi1iNGY2LTEyOWI3YWYxYzcwMyIsInVzZXJOYW1lIjoic3BwYXJrMiIsIm1hbmFnZW1lbnRJZCI6ImRkZmVmZWMwNzg5YjRkYmZiMDBjNzI1NjExYmI2OTVlIiwicmVmcmVzaFRva2VuIjoiMjA3NjU4MmQtYzU3NS00YzA4LWI3ZWUtMWRhMWEwYWU4Nzc2IiwidHlwZSI6InVzZXIiLCJjbGllbnRJZCI6IjJjZWU5MDIzMTYzMjRjZDRiYjJkOTY0ODczOTAxZWViIn0sImlzcyI6Im9jZS5pYW0iLCJjbGFpbSI6e30sImlhdCI6MTQ4Nzg1Nzk5M30.kdkDeHy_IbhaOp2tv2Qp4qLb9P1omEjLrGZlu8zzbuc" -H "Content-Type: application/json" -H "Cache-Control: no-cache" -H "Postman-Token: 9cc1f7c1-a8cb-4584-02b0-6fee28673b2a" -d '{
  "name": "test124"
}' "http://localhost:18080/rest/v1/organization/9ca979a5-81a4-4f58-a5b2-18f61bca7b30"
```

- Response

```
200 OK
{
  "id": "d915682d-2e9f-4122-8a63-888ff2f48fdc",
  "name": "forcs-test1",
  "tenant_id": "cc057a83-3e6b-4499-942f-1205c390647b",
  "tenant_external_key": "c01f20dd-a7cf-4deb-bc13-05aae5eb1698",
  "tenant_api_key": "c01f20dd-a7cf-4deb-bc13-05aae5eb1698",
  "tenant_api_secret": "c01f20dd-a7cf-4deb-bc13-05aae5eb1698",
  "tenant_api_salt": null,
  "fax": null,
  "website": null,
  "language_code": null,
  "time_zone": "+00:00",
  "date_format": null,
  "currency": "USD",
  "is_active": null,
  "address1": null,
  "address2": null,
  "company_name": null,
  "city": null,
  "state_or_province": null,
  "country": null,
  "postal_code": null,
  "phone": null,
  "notes": null,
  "reg_dt": "2017-02-13"
}
```

10) 조직을 삭제해보도록 한다.

## DELETE  /rest/v1/organization{id}	

조직을 삭제한다.

- Request

```
curl -X DELETE -H "Authorization: eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE0ODUxMDMyODYsImNvbnRleHQiOnsic2NvcGVzIjoidUVuZ2luZVN1YnNjcmlwdGlvbnNcL3N1YnNjcmlwdGlvbnNhcGkiLCJ1c2VySWQiOiJmZmRmOTRjOTJmN2U0OGRhYjQxMzdlZjY2YjM3Y2VhMCIsImNsaWVudEtleSI6ImU3NGE5NTA1LWE4MTEtNDA3Zi1iNGY2LTEyOWI3YWYxYzcwMyIsInVzZXJOYW1lIjoic3BwYXJrIiwibWFuYWdlbWVudElkIjoiZGRmZWZlYzA3ODliNGRiZmIwMGM3MjU2MTFiYjY5NWUiLCJyZWZyZXNoVG9rZW4iOiI5MzhiZmRkOC1jZTE3LTQwYzMtYTk0OC1hODIzMGQ0NmMyYzciLCJ0eXBlIjoidXNlciIsImNsaWVudElkIjoiMmNlZTkwMjMxNjMyNGNkNGJiMmQ5NjQ4NzM5MDFlZWIifSwiaXNzIjoib2NlLmlhbSIsImNsYWltIjp7fSwiaWF0IjoxNDg0NzQzMjg2fQ.kEsOgNXlRWDOuQSyY7ZljdESirSaxUIUBd1n4zcfrX4" -H "Content-Type: application/json" -H "Cache-Control: no-cache" -H "Postman-Token: 981460b4-72ac-7085-1ea8-7a59d61bd13b" -d '' "http://localhost:18080/rest/v1/organization/2524d1ae-320b-40d0-8226-71a91009ed4a"
```

- Response

```
204 No Content
```

11) 조직의 이메일 리스트를 추가하도록 한다. 조직의 이메일 리스트는 결제 관련 Notification 에 CC 로 발송되는 목적이다.

# organizationEmail

## POST	/rest/v1/organizationEmail	

조직 이메일을 추가한다.

```
curl -X POST -H "Authorization: eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE0ODUxMDMyODYsImNvbnRleHQiOnsic2NvcGVzIjoidUVuZ2luZVN1YnNjcmlwdGlvbnNcL3N1YnNjcmlwdGlvbnNhcGkiLCJ1c2VySWQiOiJmZmRmOTRjOTJmN2U0OGRhYjQxMzdlZjY2YjM3Y2VhMCIsImNsaWVudEtleSI6ImU3NGE5NTA1LWE4MTEtNDA3Zi1iNGY2LTEyOWI3YWYxYzcwMyIsInVzZXJOYW1lIjoic3BwYXJrIiwibWFuYWdlbWVudElkIjoiZGRmZWZlYzA3ODliNGRiZmIwMGM3MjU2MTFiYjY5NWUiLCJyZWZyZXNoVG9rZW4iOiI5MzhiZmRkOC1jZTE3LTQwYzMtYTk0OC1hODIzMGQ0NmMyYzciLCJ0eXBlIjoidXNlciIsImNsaWVudElkIjoiMmNlZTkwMjMxNjMyNGNkNGJiMmQ5NjQ4NzM5MDFlZWIifSwiaXNzIjoib2NlLmlhbSIsImNsYWltIjp7fSwiaWF0IjoxNDg0NzQzMjg2fQ.kEsOgNXlRWDOuQSyY7ZljdESirSaxUIUBd1n4zcfrX4" -H "X-organization-id: 9ca979a5-81a4-4f58-a5b2-18f61bca7b30" -H "Content-Type: application/json" -H "Cache-Control: no-cache" -H "Postman-Token: 83e24aa6-982e-d530-42ce-d38c2e593968" -d '{
  "email": "sppark2@uengine.org",
  "is_default": "Y"
}' "http://localhost:18080/rest/v1/organizationEmail"
```

- Response

```
201 Created
```

12) 조직 이메일 리스트를 불러와 잘 생성되었는지 확인해본다.

## GET	/rest/v1/organizationEmail	

조직 이메일 리스트를 가져온다.

- Request

```
curl -X GET -H "Authorization: eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE0ODgyMTc5OTMsImNvbnRleHQiOnsic2NvcGVzIjoidUVuZ2luZVN1YnNjcmlwdGlvbnNcL3N1YnNjcmlwdGlvbnNhcGkiLCJ1c2VySWQiOiIxYTBiOTA5NTk3YzU0NjRiYjllN2FiMWMzYWVjMzFlNiIsImNsaWVudEtleSI6ImU3NGE5NTA1LWE4MTEtNDA3Zi1iNGY2LTEyOWI3YWYxYzcwMyIsInVzZXJOYW1lIjoic3BwYXJrMiIsIm1hbmFnZW1lbnRJZCI6ImRkZmVmZWMwNzg5YjRkYmZiMDBjNzI1NjExYmI2OTVlIiwicmVmcmVzaFRva2VuIjoiMjA3NjU4MmQtYzU3NS00YzA4LWI3ZWUtMWRhMWEwYWU4Nzc2IiwidHlwZSI6InVzZXIiLCJjbGllbnRJZCI6IjJjZWU5MDIzMTYzMjRjZDRiYjJkOTY0ODczOTAxZWViIn0sImlzcyI6Im9jZS5pYW0iLCJjbGFpbSI6e30sImlhdCI6MTQ4Nzg1Nzk5M30.kdkDeHy_IbhaOp2tv2Qp4qLb9P1omEjLrGZlu8zzbuc" -H "X-organization-id: d915682d-2e9f-4122-8a63-888ff2f48fdc" -H "Content-Type: application/json" -H "Cache-Control: no-cache" -H "Postman-Token: 84d22b2d-8bb4-3104-5955-1e571d035277" "http://localhost:18080/rest/v1/organizationEmail"
```

- Response

```
[
  {
    "id": "9889d1bf-af0d-4024-b372-8e5c5bc6f7bd",
    "organization_id": "d915682d-2e9f-4122-8a63-888ff2f48fdc",
    "email": "darkgodarkgo@gmail.com",
    "is_active": "Y",
    "is_default": "Y",
    "reg_dt": "2017-02-13"
  }
]
```

13) 조직 이메일을 삭제하도록 한다.

##  DELETE	/rest/v1/organizationEmail{id}	

조직 이메일을 삭제한다.

- Request

```
curl -X DELETE -H "Authorization: eyJhbGciOiJIUzI1NiJ9.eyJleHAiOjE0ODUxMDMyODYsImNvbnRleHQiOnsic2NvcGVzIjoidUVuZ2luZVN1YnNjcmlwdGlvbnNcL3N1YnNjcmlwdGlvbnNhcGkiLCJ1c2VySWQiOiJmZmRmOTRjOTJmN2U0OGRhYjQxMzdlZjY2YjM3Y2VhMCIsImNsaWVudEtleSI6ImU3NGE5NTA1LWE4MTEtNDA3Zi1iNGY2LTEyOWI3YWYxYzcwMyIsInVzZXJOYW1lIjoic3BwYXJrIiwibWFuYWdlbWVudElkIjoiZGRmZWZlYzA3ODliNGRiZmIwMGM3MjU2MTFiYjY5NWUiLCJyZWZyZXNoVG9rZW4iOiI5MzhiZmRkOC1jZTE3LTQwYzMtYTk0OC1hODIzMGQ0NmMyYzciLCJ0eXBlIjoidXNlciIsImNsaWVudElkIjoiMmNlZTkwMjMxNjMyNGNkNGJiMmQ5NjQ4NzM5MDFlZWIifSwiaXNzIjoib2NlLmlhbSIsImNsYWltIjp7fSwiaWF0IjoxNDg0NzQzMjg2fQ.kEsOgNXlRWDOuQSyY7ZljdESirSaxUIUBd1n4zcfrX4" -H "X-organization-id: 9ca979a5-81a4-4f58-a5b2-18f61bca7b30" -H "Content-Type: application/json" -H "Cache-Control: no-cache" -H "Postman-Token: ef8c6fc6-dac7-c1f3-f40f-7e39a77dca4a" -d '' "http://localhost:18080/rest/v1/organizationEmail/bb1354a4-36ad-417c-b007-2b87cd9bb327"
```

- Response

```
204 No Content
```