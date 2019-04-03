This guide introduces how to integrate Nosto’s self-signed up (aka iframe) into your e-commerce platform.

Please note that this document is only meant for e-commerce platform developers. If you are simply planning to install Nosto this is not the document you’re looking for.

## The iframe and communication between parent window

Nosto provides a way to load the sign-up view into an iframe. The iframe contains the sign-up flow steps and communicates with the platform via window post messages (https://developer.mozilla.org/en-US/docs/Web/API/Window/postMessage). The iframe will send post messages and the messages must be read & act accordingly in the parent window. You can find a demo implementation of the communication between the iframe and the platform from [this repo](https://github.com/Nosto/self-service-demo).

## Functionalities
This document covers creating a new Nosto account using Nosto's API. Nosto also supports Oauth implementing Oauth is out of the scope of this document and demo. Removing Nosto should be handled fully on the platform side.

