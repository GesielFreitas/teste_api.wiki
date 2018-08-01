h1. api-cnae-teste Api para parsear e disponobilizar dados de transações financeiras

*Version:* 1.0.0

----

{toc:printable=true|style=square|minLevel=2|maxLevel=3|type=list|outline=false|include=.*}

h2. Endpoints

    h3. transactionsGet
    {status:colour=Yellow|title=get|subtle=false}
    {code}
    get /transactions
    {code}
    *Summary:* show transactions in databases
    *Description:*  list transactions in databases of params


    h4. Parameters


        h5. Header Parameters
        ||Name||Description||Required||Default||Pattern||
        




    h4. Responses
        *Status Code:* 200
        *Message:*     return list of transactions
        {code:title=Response Type}
array[Transaction]
        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "return list of transactions",
  "schema" : {
    "type" : "array",
    "items" : {
      "$ref" : "#/definitions/Transaction"
    }
  }
}
        {code}
        *Status Code:* 406
        *Message:*     Error not Authorization
        {code:title=Response Type}

        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "Error not Authorization"
}
        {code}
    ----

    h3. transactionsGet_1
    {status:colour=Yellow|title=get|subtle=false}
    {code}
    get /transactions/
    {code}
    *Summary:* show transactions in databases per credit card
    *Description:*  list transactions in databases of param credit card


    h4. Parameters


        h5. Header Parameters
        ||Name||Description||Required||Default||Pattern||
        
        h5. Query Parameters
        ||Name||Description||Required||Default||Pattern||
        |typeTransaction |type transaction of transaction |(x) | |  |

|value |Value of transaction |(x) | |  |

|cpf |cpf of transaction |(x) | |  |

|dateTime |date_time of transaction |(x) | |  |

|creditCard |credit card of transaction |(x) | |  |





    h4. Responses
        *Status Code:* 200
        *Message:*     return list of transactions filtered of combination of parameters specificate in requisicion
        {code:title=Response Type}
array[Transaction]
        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "return list of transactions filtered of combination of parameters specificate in requisicion",
  "schema" : {
    "type" : "array",
    "items" : {
      "$ref" : "#/definitions/Transaction"
    }
  }
}
        {code}
        *Status Code:* 404
        *Message:*     Error not Authorization
        {code:title=Response Type}

        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "Error not Authorization"
}
        {code}
    ----

    h3. usersGet
    {status:colour=Yellow|title=get|subtle=false}
    {code}
    get /users
    {code}
    *Summary:* show token for user
    *Description:* show token user


    h4. Parameters
        h5. Path Parameters
        ||Name||Description||Required||Default||Pattern||
        |email |email user |(/) | |  |








    h4. Responses
        *Status Code:* 200
        *Message:*     return token user
        {code:title=Response Type}

        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "return token user"
}
        {code}
        *Status Code:* 0
        *Message:*     user note found
        {code:title=Response Type}

        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "user note found"
}
        {code}
    ----

    h3. usersPost
    {status:colour=Yellow|title=post|subtle=false}
    {code}
    post /users
    {code}
    *Summary:* Create user
    *Description:* create user of use api


    h4. Parameters



        h5. Query Parameters
        ||Name||Description||Required||Default||Pattern||
        |name |name user of created |(/) | |  |

|email |email user |(/) | |  |





    h4. Responses
        *Status Code:* 200
        *Message:*     return user token created
        {code:title=Response Type}

        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "return user token created"
}
        {code}
    ----

    h3. usersPut
    {status:colour=Yellow|title=put|subtle=false}
    {code}
    put /users
    {code}
    *Summary:* Updated user
    *Description:* This operation is update data of user.


    h4. Parameters
        h5. Path Parameters
        ||Name||Description||Required||Default||Pattern||
        |email |email para update and find user |(/) | |  |


        h5. Body Parameter
        ||Name||Description||Required||Default||Pattern||
        |name |name user |(/) | |  |







    h4. Responses
        *Status Code:* 200
        *Message:*     user update of success
        {code:title=Response Type}

        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "user update of success"
}
        {code}
        *Status Code:* 404
        *Message:*     User not found
        {code:title=Response Type}

        {code}
        See [#models]



        {code:title=Response Schema |collapse=true}
{
  "description" : "User not found"
}
        {code}
    ----

h2. Models

        h3. Transaction
        ||Field Name||Required||Type||Description||
         |id | |Long | |
 |type_transaction | |Long | |
 |date_time | |String | |
 |value | |String | |
 |cpf | |String | |
 |credit_card | |String | |
        h3. User
        ||Field Name||Required||Type||Description||
         |id | |Long | |
 |name | |String | |
 |email | |String | |
 |secret | |String | |
 |token | |String | |