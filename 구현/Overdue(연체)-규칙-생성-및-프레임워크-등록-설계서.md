## 스키마

killbill 에 스키마 및 api 가 이미 존재하고, api get,post 가 json 문법이기 때문에 uengine-billing 을 통해 별도의 스키마 관리는 하지 않는다.

## overdue 프로퍼티

### basic

 - name : 오버듀 스테이터스 이름
 - isClearState : 클리어 스테이터스 유무. false 값을 두고 사용하여야 한다.
 - externalMessage : 플러그인에서 이벤트 캐치용으로 쓰이거나, 사용자 디스플레이 용도

### condition

지정된 연체 스테이터스 상태로 전환되기 위한 조건이다.

 - numberOfUnpaidInvoicesEqualsOrExceeds
 - totalUnpaidInvoiceBalanceEqualsOrExceeds
 - timeSinceEarliestUnpaidInvoiceEqualsOrExceeds
 - responseForLastFailedPayment : Specifies the state for the last payment
 - responseForLastFailedPaymentIn: (Not implemented)
 - controlTag : (Not implemented) 

위의 컨디션 모두 코드로는 존재하지만 test 코드와 validation 이 제대로 수행되고 있는 컨디션은 timeSinceEarliestUnpaidInvoiceEqualsOrExceeds 이므로 유엔진 빌링에서도 이 한가지만을 사용하도록 한다.

==> 수정. numberOfUnpaidInvoicesEqualsOrExceeds, totalUnpaidInvoiceBalanceEqualsOrExceeds 추가함.

 - timeSinceEarliestUnpaidInvoiceEqualsOrExceeds : 최초 미지불된 인보이스로부터 경과기간
 - numberOfUnpaidInvoicesEqualsOrExceeds : 미지급된 인보이스 개수
 - totalUnpaidInvoiceBalanceEqualsOrExceeds : 미지급된 인보이스의 총액수


```
다음과 같이 api overdue 업데이트에 timeSinceEarliestUnpaidInvoiceEqualsOrExceeds 만을 사용하도록 픽스되어 있다.
int prevTimeSinceEarliestUnpaidInvoice = -1;
        for (final OverdueStateConfigJson cur : input.getOverdueStates()) {

            Preconditions.checkNotNull(cur.getName());

            // We only support timeSinceEarliestUnpaidInvoiceEqualsOrExceeds condition (see #611)
            Preconditions.checkNotNull(cur.getCondition());
            Preconditions.checkNotNull(cur.getCondition().getTimeSinceEarliestUnpaidInvoiceEqualsOrExceeds());
            Preconditions.checkNotNull(cur.getCondition().getTimeSinceEarliestUnpaidInvoiceEqualsOrExceeds().getUnit());
            Preconditions.checkState(cur.getCondition().getTimeSinceEarliestUnpaidInvoiceEqualsOrExceeds().getUnit() == TimeUnit.DAYS);
            Preconditions.checkState(cur.getCondition().getTimeSinceEarliestUnpaidInvoiceEqualsOrExceeds().getNumber() > 0);
```

### resolve

condition 을 바탕으로 수행되야 될 지시어이다.

 - blockChanges : 구동 변경 허용 상태를 변경한다.
 - disableEntitlement : 이 상태를 true 로 할 경우 구독이 일시 중단되며, 결제 및 인보이스 발행도 중단된다. 연체금을 모두 상환할 경우 상환날짜로부터 구독이 재시작된다.
 - subscriptionCancellationPolicy : 이 지시어가 있다면 구독을 중단시키게 된다. (NONE, IMMEDIATE, END_OF_TERM)
 - autoReevaluationIntervalDays : 연체 상태 여부 재판단 인터벌 데이

#### autoReevaluationIntervalDays 더 자세히

마지막으로 시스템에서 아무 일도 일어나지 않을 때 상태를 재평가 할시기를 시스템에 알려주는 추가 속성.
계정이 overdue 상태로 전환되면 두 가지 상황이 있을 수 있다.

1. 사용자가 지불하거나 이전에 실패한 지불을 시스템에서 재 시도하는 경우.
2. 지불 시도가 이루어지지 않은 경우

첫 번째 경우 연체 시스템은 지불이 발생했음을 감지하고 필요한 경우 새 상태로 전환하여 상태를 다시 계산한다. 그러나 두 번째 경우에는 트리거가 없기 때문에 기한이 지나면 시스템을 자주 평가하여 필요한 경우 다음 상태로 진행할 수있는 방법이 필요하다. 이때 autoReevaluationIntervalDays 가 필요하다.

아래의 예제에서, OD1 은 연체기간 30일에,  OD2 는 연체기간 40일에 발생된다. OD1 에서 OD2 로의 10일동안 오버듀 시스템이 트리거 될 수 있는 지불이 발생하지 않는다면, autoReevaluationIntervalDays 설정값에 따라 트리거가 일어나야 한다. 아래 예제는 OD1 에 5일간견으로 설정되어 있으므로 2번의 인터벌을 거쳐 OD2로 상태변환이 가능하게 된다.  하지만 OD1 의 autoReevaluationIntervalDays 가 10을 초과하여 설정되었다면 OD2 로의 상태변환은 41일에 발생하게 될 것이므로 잘못된 설정이다.

Json 을 통한 문법에서는 다음과 같이 표현하도록 한다.

```
{
  "initialReevaluationInterval": 0,
  "overdueStates": [
        {
          "name": "OD3",
          "isClearState": false,
          "condition": {
            "timeSinceEarliestUnpaidInvoiceEqualsOrExceeds": {
              "unit": "DAYS",
              "number": "50"
            }
          },
          "externalMessage": "Reached OD3",
          "blockChanges": "true",
          "disableEntitlement": "true",
          "autoReevaluationIntervalDays": 5
        },
        {
          "name": "OD2",
          "isClearState": false,
          "condition": {
            "timeSinceEarliestUnpaidInvoiceEqualsOrExceeds": {
              "unit": "DAYS",
              "number": "40"
            }
          },
          "externalMessage": "Reached OD2",
          "blockChanges": "true",
          "disableEntitlement": "true",
          "autoReevaluationIntervalDays": 5
        },
        {
          "name": "OD1",
          "isClearState": false,
          "condition": {
            "timeSinceEarliestUnpaidInvoiceEqualsOrExceeds": {
              "unit": "DAYS",
              "number": "30"
            }
          },
          "externalMessage": "Reached OD1",
          "blockChanges": "true",
          "disableEntitlement": "false",
          "autoReevaluationIntervalDays": 5
        }
      ]
}
```

## state 순서

state 매칭 여부를 스캔할때, 위에서부터 조건이 맞는지 판별하며 내려오게 되어있다.

따라서 첫 번째 상태가 맨 아래에 있어야하고 마지막 상태가 제일 위로 있어야 한다.



## 연체 상환

연체 상황을 하기 위해서는 연체된 인보이스의 잔금을 납부해야 한다.

연체 인보이스 잔금 납부 방법은 오퍼레이팅 결과 다음의 것들이 있다.

1. 사용자의 credit 증가
2. 인보이스에 make a payment 요청
3. 인보이스의 태그를 WRITTEN_OFF 추가

1번의 경우 늘어난 credit 은 즉시 인보이스의 잔금으로 처리된다. 그리고 결제 이력에 매출로 존재하게 된다.

2번의 경우 사용자가 결제 수단을 지니고 있는 경우 해당된다.

3번의 경우 사용자의 결제 여부에 상관없이 운용자 임의로 잔금을 처리하고, 결제 이력에 매출로 잡지 않고자 할 경우에 사용된다.


# 연체 이메일 발송

참조 [http://docs.killbill.io/latest/overdue.html#_use_of_the_apis](http://docs.killbill.io/latest/overdue.html#_use_of_the_apis)

1. OVERDUE_CHANGE 버스 이벤트를 필터링 하는 플러그인을 만든다. (또는 email notification 플러그인을 확장한다.)
2. 이 플러그인은 연체상태의 변화에 따라 사용자와 사업주에게 이메일을 발송해야 한다.
3. 이 이메일은 독촉의 내용이 담겨져 있고, 지불할 수 있는 페이먼트 메소드를 요청하는 링크를 포함하여야 한다.
4. 이 이메일의 링크를 통해 페이먼트 메소드를 생성할 경우, 시스템은 새 페이먼트 메소드로 결제를 즉시 시도하도록 한다.