When user clicks the “Get started” button a few questions are asked from the user in the sign-up wizard. 

![Nosto_self_service_sign-up](https://user-images.githubusercontent.com/15191701/55479415-b8c25400-5626-11e9-8acb-2c6cbb1a8731.png)

Once the wizard is completed and user clicks "Continue" the iframe will dispatch a window post message having value `[Nosto]{"type":"newAccount","params":{"email":"example@email.com"}}`

![Nosto_self_service_sign-up](https://user-images.githubusercontent.com/15191701/55479648-35edc900-5627-11e9-8326-eb9ddec3e542.png)

You must create a listener for this post message and parse the email address from the message. Our demo implementation has [an example](https://github.com/Nosto/self-service-demo/blob/master/views/layouts/main.handlebars#L10-L12) how to listen to these post messages.

Once the window post message has been received it must be parsed and sent to another controller in the platform via AJAX call. We have an example of parsing the data and making the AJAX call [here](https://github.com/Nosto/self-service-demo/blob/master/public/javascripts/iframeHandler.js). 

This controller receiving the AJAX call makes the actual API call again Nosto’s API to create a new account. The endpoint for creating Nosto account is `https://api.nosto.com/accounts/create`. You’ll find the mandatory payload (json) fields for this endpoint from the table below. You will also need to authenticate with specific token when calling this endpoint. An example of such controller and API call can be found [here](https://github.com/Nosto/self-service-demo/blob/master/routes/api.js#L10).

| Field   |      Type      |  Example Value    | Explanation  |
|----------|:-------------|:------------------|:-------------|
| name |  string | custom-platfrom-1234 | The name of the Nosto account to be created|
| front_page_url |  string | https://www.store.com/store/1| The front page URL of the store|
| platform |  string | custom-platfrom | The name of the e-commerce platforms. Must be pre-defined in Nosto|
| owner|  object | `{name: "Test user", email: "example@email.com"}` | The owner object who is opening the account|
| currency_code |  string | EUR | The default currency used for the store|
| tokens |  array | `["API_SSO", "API_PRODUCTS"]` | What API tokens should be created for the account. Ask Nosto for the available ones.|

The response from the account opening API contains the values of the requested API tokens. These tokens must be saved on the platform side along with the name of the Nosto account.

Once the account is created the API_SSO token can be used for fetching the iframe that shows the current account status.