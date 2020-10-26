** abstactapi, 공공데이터 포털의 api key는 반드시 변경해서 사용해주세요. 기존 소스에 등록된 키는 개인적인 것으로 언제든 만료될 수 있습니다.**

# 한국어 가이드
## River otter 특징
river-otter는 국가 별 공휴일을 저장하고 이를 조회 하는 API 어플리케이션 입니다. 본 어플리케이션은 다음과 같은 특징을 가지고 있습니다.
* N개 국가에 대한 공휴일 지원
  * 현재는 한국(KR), 미국(US)만 지원하고 있으나 추가 예정
* Topic 단위로 공휴일을 커스터마이징 가능
  * 공휴일 조회 시 Topic의 공휴일을 추가해서 보여주는게 가능
  * 특정 국가 공휴일을 Topic의 작업일로 지정하여 조회 시 숨김이 가능

## 시스템 구성 
단일 Applicaion으로 구성되어 있으며 별도의 Admin page를 제공하지 않습니다. 

모든 것은 API를 이용해 관리하며 이를 위해 Swagger UI를 제공합니다.

### 개발 환경
Language: kotlin

Web framework: Springboot

Storage: mongodb

# 사용법
## 국가 공휴일 등록하기
각 국가 별로 공휴일 정보를 연도 별로 등록해야 합니다.

현재(2020년 기준) 공공데이터에서 지원하는 연도는 2022년도까지 입니다.

```js
POST {{host}}/holiday/calendar/crawling
content-type: application/json

{
  "year": {{year}},
  "country": "KR"
}
```

## 공휴일 조회 하기
### 국가 공휴일만 조회하기
Holiday calendar를 이용해 조회 합니다.

```
GET {{host}}/holiday/calendar/country/KR/year/{{year}}
content-type: application/json

```

### Topic을 이용한 공휴일 조회 하기
Topic은 공휴일을 관리하는 단위입니다. 

Topic key를 기준으로 공휴일을 추가하거나 업무일을 추가하여 공휴일을 별도로 관리 할 수 있습니다.

#### Topic 등록하기
먼저 사용 할 토픽을 1개 등록합니다.
```
POST {{host}}/topics
content-type: application/json

{
  "name": "Test topic"
}
```

등록한 Topic의 ID를 이용해 새로운 휴일을 등록 합니다.

```
POST {{host}}/topics/{{id}}/holidays/KR
content-type: application/json

{
  "date": "2020-11-18",
  "description": "party time!",
  "name": "Company holiday"
}
```

휴일이 정상적으로 등록되었다면 Topic ID를 이용해 Topic calendar를 조회해 봅시다.

```
GET {{host}}/topics/{{topicId}}/calendar/country/KR/year/{{year}}/month/11
content-type: application/json
```

등록된 휴일이 존재하는지 확인하면 됩니다.

이렇게 휴일을 등록할 수도, 특정 날짜의 공휴일을 업무일로 지정할 수도 있습니다.(Add workdays to calendar API 참조)

### 영업일 계산하기
영업일을 계산할 때 사용하는 캘린더는 공휴일만 가지고 계산을 하거나 토픽 기반 캘린더를 가지고 계산을 할 수 있습니다.

영업일 1일은 당일을 포함합니다. ex) 2020.10.12(평일) 영업일 1일인 경우 계산 시 2020.10.12일이 나옵니다.

#### 공휴일을 가지고 계산하기 
* 2020.10.12일을 기준으로 영업일 3일인 경우
  ```
  GET {{host}}/working-day/calendar/holiday/country/KR/working-day?businessDays=3&date=2020-10-12
  ```
  결과: 2020-10-14 (2020.10.12 당일 포함이기 때문)
* 2020.01.1일을 기준으로 영업일 3일인 경우
  ```
  GET {{host}}/working-day/calendar/holiday/country/KR/working-day?businessDays=3&date=2020-01-01
  ```
  결과: 2020-01-06 (2020.01.01 공휴일, 2020.01.04 토요일, 2020.01.05 일요일을 제외하고 3일이기 때문)
