# Lambda Function

How to invoke lambda functrion usig API gateway

First create a Lambda function with following python code

```
import json

def lambda_handler(event, context):
    # TODO implement
    print (event)
    return 'Hello from ' + event['Country']

```

![1757078861935](image/Readme/1757078861935.png)

Second create a REST API gateway with post method

![1757078793739](image/Readme/1757078793739.png)

Now using the API URL you can invoke the Lambda function using postman where in body you give the input as following:

![1757078949082](image/Readme/1757078949082.png)
