Designing and developing your middle tier with peasy-js offers the beneficial side effect of being able to consume your code from any client (browser) or server (node.js) javascript application.

Because [BusinessService](https://github.com/peasy/peasy-js/wiki/BusinessService) implementations require the injection of [data proxies](https://github.com/peasy/peasy-js/wiki/Data-Proxy), your middle tier can live in different environments, with the only difference being data store implementations.

An example of this would be exposing web services (HTTP, SOAP, etc.) via [node.js](https://nodejs.org/en/) and [Express](http://expressjs.com/) that consume your middle tier.  Your web services could consume your middle tier and inject your business services with  data proxies that communicate directly with a database.  

You might then deploy a client application (react, angular, ember, aurelia, etc.) that uses the same middle tier, only to have your business services injected with data proxies capable of communicating with your services.

In this scenario, the middle tier logic ([initialization](https://github.com/peasy/peasy-js/wiki/BusinessService#providing-initialization-logic), business and validation [rules](https://github.com/peasy/peasy-js/wiki/Business-and-Validation-Rules), and command logic) can all be consumed by varying clients with the only difference being that each consumer of your business services is injected with [swappable data proxy implementations](https://github.com/peasy/peasy-js/wiki/data-proxy#swappable-data-proxies).