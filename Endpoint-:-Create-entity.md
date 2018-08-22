## Api Base Url

 `https://realtime-api-builder.herokuapp.com/v1`  

## Endpoint

 `/{entityName}`

**entityName** could be anything imagined by you like /avenger /job /alien ...

## Method

  `POST`

## Request headers

Name		  |  Value
------------- | -------------
Content-Type  | application/json


## Body

Body json could be anything imagined by you:

```json
{
  "avengerName": "Tony Stark",
  "money": "10000000",
  "userName": "tstark@avengers.com",
}
```

## Response

```json
{
  "status": "200",
  "message": "success"
}
```