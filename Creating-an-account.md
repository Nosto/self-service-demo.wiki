When user clicks the “Get started” button a few questions are asked from the user in the sign-up wizard. 

![Nosto_self_service_sign-up](https://user-images.githubusercontent.com/15191701/55479415-b8c25400-5626-11e9-8acb-2c6cbb1a8731.png)

Once the wizard is completed and user clicks "Continue" the iframe will dispatch a window post message having value `[Nosto]{"type":"newAccount","params":{"email":"example@email.com"}}`

![Nosto_self_service_sign-up](https://user-images.githubusercontent.com/15191701/55479648-35edc900-5627-11e9-8326-eb9ddec3e542.png)

You must create a listener for this post message and parse the email address from the message. Our demo implementation has [an example](https://github.com/Nosto/self-service-demo/blob/master/views/layouts/main.handlebars#L10-L12) how to listen to these post messages.

Once the window post message has been received it must be parsed and sent to another controller in the platform via AJAX call. We have an example of parsing the data and making the AJAX call [here](https://github.com/Nosto/self-service-demo/blob/master/public/javascripts/iframeHandler.js). 

This controller receiving the AJAX call makes the actual API call again Nosto’s API to create a new account. The endpoint for creating Nosto account is `https://api.nosto.com/accounts/create`. You’ll find the mandatory payload (json) fields for this endpoint from the table below. You will also need to authenticate with specific token when calling this endpoint. An example of such controller and API call can be found [here](https://github.com/Nosto/self-service-demo/blob/master/routes/api.js#L10).


