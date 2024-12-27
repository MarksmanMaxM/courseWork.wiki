openapi: 3.0.1
servers:
- url: http://localhost:8080
  description: Generated server url
paths:
  /rule:
    post:
      tags:
      - rules-edit
      operationId: addRule
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/DynamicRules"
        required: true
      responses:
        "200":
          description: OK
  /management/info:
    post:
      tags:
      - management
      operationId: getInfo
      responses:
        "200":
          description: OK
          content:
            '*/*':
              schema:
                type: string
  /management/clear-caches:
    post:
      tags:
      - management
      operationId: clearCache
      responses:
        "200":
          description: OK
  /user/{id}:
    get:
      tags:
      - rules-controller
      operationId: getUser
      parameters:
      - name: id
        in: path
        required: true
        schema:
          type: string
          format: uuid
      responses:
        "200":
          description: OK
          content:
            '*/*':
              schema:
                $ref: "#/components/schemas/UserRecom"
  /rule/stats:
    get:
      tags:
      - rules-edit
      operationId: getStats
      responses:
        "200":
          description: OK
          content:
            '*/*':
              schema:
                type: string
  /rule/all:
    get:
      tags:
      - rules-edit
      operationId: getAll
      responses:
        "200":
          description: OK
          content:
            '*/*':
              schema:
                type: array
                items:
                  $ref: "#/components/schemas/DynamicRules"
components:
  schemas:
    DynamicRules:
      type: object
      properties:
        id:
          type: integer
          format: int64
        product_name:
          type: string
        product_id:
          type: string
        product_text:
          type: string
        rule:
          type: array
          items:
            $ref: "#/components/schemas/Query"
    Query:
      type: object
      properties:
        query:
          type: string
          enum:
          - USER_OF
          - ACTIVE_USER_OF
          - TRANSACTION_SUM_COMPARE
          - TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW
        arguments:
          type: array
          items:
            type: string
        negate:
          type: boolean
    Recommendations:
      type: object
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
        text:
          type: string
    UserRecom:
      type: object
      properties:
        userId:
          type: string
          format: uuid
        recomed:
          type: array
          items:
            $ref: "#/components/schemas/Recommendations"
