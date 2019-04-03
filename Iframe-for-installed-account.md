# Fetching the installed account view
For getting the installed account view into the iframe you must fetch the login URL from Nosto using token `API_SSO`. This a token that is included in the response of [account creation](https://github.com/Nosto/self-service-demo/wiki/Creating-an-account).

The endpoint for fetching the URL is `http://my.nosto.com/hub/{platform}/load` where platform must be replaced with your e-commerce platform name. This endpoint must be called using POST method and API_SSO token.  

The mandatory payload fields are listed in the table below.

| Field   |      Type      |  Example Value    | Explanation  |
|----------|:-------------|:------------------|:-------------|
| first_name |  string | Test | First name of the logged in user|
| last_name |  string | Example | Last name of the logged in user|
| email |  string | test.example@examplestore.com | Email address of the logged in user|


This endpoint will return you the URL that should be placed as a the [iframe source URL](https://github.com/Nosto/self-service-demo/blob/master/views/index.handlebars#L3). This URL should not be saved anywhere as it can be used only once and after that you must request new URL from this endpoint. 

