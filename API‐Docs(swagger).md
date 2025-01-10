사용법 
1. [swagger-editor](https://editor.swagger.io/) 에 들어간다
2. 아래 코드를 복사에 붙여넣는다.


``` 
openapi: 3.0.1
info:
  title: OpenAPI definition
  version: v0
servers:
  - url: http://localhost:8080
    description: Generated server url
paths:
  /token:
    post:
      tags:
        - queue-controller
      summary: 토큰 발급 API
      operationId: generateToken
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                type: object
                additionalProperties:
                  type: string
  /payment:
    post:
      tags:
        - reservation-controller
      summary: 결제 API
      operationId: makePayment
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/PaymentRequest'
        required: true
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                type: object
                additionalProperties:
                  type: object
  /payment/charge:
    post:
      tags:
        - user-controller
      summary: 잔액 충전 API
      operationId: chargeBalance
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ChargeRequest'
        required: true
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                type: object
                additionalProperties:
                  type: object
  /concert/reserve:
    post:
      tags:
        - reservation-controller
      summary: 좌석 예약 요청 API
      operationId: reserveSeat
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/ReserveSeatRequest'
        required: true
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                type: object
                additionalProperties:
                  type: object
  /token/status:
    get:
      tags:
        - queue-controller
      summary: 대기열 상태 확인 API
      operationId: getQueueStatus
      parameters:
        - name: arg0
          in: query
          required: true
          schema:
            type: string
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                type: object
                additionalProperties:
                  type: object
  /payment/balance/{userId}:
    get:
      tags:
        - user-controller
      summary: 잔액 조회 API
      operationId: getBalance
      parameters:
        - name: userId
          in: path
          required: true
          schema:
            type: integer
            format: int64
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                type: object
                additionalProperties:
                  type: object
  /concert/available-seats/{concertScheduleId}:
    get:
      tags:
        - concert-controller
      summary: 예약 가능한 좌석 조회 API
      operationId: getAvailableSeats
      parameters:
        - name: concertScheduleId
          in: path
          required: true
          schema:
            type: integer
            format: int64
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                type: object
                additionalProperties:
                  type: array
                  items:
                    type: integer
                    format: int32
  /concert/available-dates/{concertId}:
    get:
      tags:
        - concert-controller
      summary: 예약 가능 날짜 조회 API
      operationId: getAvailableDates
      parameters:
        - name: concertId
          in: path
          required: true
          schema:
            type: integer
            format: int64
      responses:
        '200':
          description: OK
          content:
            '*/*':
              schema:
                type: object
                additionalProperties:
                  type: array
                  items:
                    type: string
components:
  schemas:
    PaymentRequest:
      required:
        - amount
        - userId
      type: object
      properties:
        userId:
          type: integer
          description: 사용자 ID
          format: int64
          example: 1
        amount:
          type: integer
          description: 결제 금액
          format: int32
          example: 30000
      description: 결제 요청 데이터
    ChargeRequest:
      required:
        - amount
        - userId
      type: object
      properties:
        userId:
          type: integer
          description: 사용자의 ID
          format: int64
          example: 1
        amount:
          type: integer
          description: 충전할 금액
          format: int64
          example: 30000
    ReserveSeatRequest:
      required:
        - concertDate
        - seatNumber
      type: object
      properties:
        concertDate:
          type: string
          description: '공연 날짜 (예: 2024-01-01)'
          example: '2024-01-01'
        seatNumber:
          type: string
          description: 좌석 번호
          example: '12'
      description: 좌석 예약 요청 데이터

```