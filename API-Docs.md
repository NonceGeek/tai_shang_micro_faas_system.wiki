## Get all codes
GET https://faas.noncegeek.com/api/v1/get_codes

GET https://faas.noncegeek.com/api/v1/get_codes?without_content=true

## Get Code

POST https://faas.noncegeek.com/api/v1/get_code?name=[code_name]

POST https://faas.noncegeek.com/api/v1/get_code?tx_id=[code_name]

## Run Code

POST https://faas.noncegeek.com/api/v1/run?name=EndpointProvider&func_name=get_endpoints

BODY:
```
{
    "params": [params_list]
}
```