# Understanding the UniPipe universe

The following picture shows how the different pits and pieces fit together and allow you to offer services on a marketplace with UniPipe service broker.

![A marketplace that integrates with a Service Broker](https://github.com/meshcloud/unipipe-service-broker/blob/master/assets/OSB-Graphic-03.png "Service Broker interactions")

The `unipipe` cli is not shown in the picture, but is an essential tool in any service owners toolkit.
It is the swiss army knife in the UniPipe universe. Use it to:
- [Deploy UniPipe Service Broker on Azure](How-To-Guides#how-to-deploy-unipipe-service-broker-on-azure-with-terraform)
- [Create a service catalog](Tutorial#your-first-service-catalog-for-unipipe-service-broker)
- [Transform instance.yml files](Tutorial#working-with-instance.yml-files-using-unipipe-transform)


# Understanding the service broker implementation

This implementation is based on Spring's
[Spring Cloud Open Service Broker](https://spring.io/projects/spring-cloud-open-service-broker).
This library provides all controllers necessary to implement the OSB API. You
only have to implement specific services and can focus on the actual
implementation of your Service Broker and no details of how the API must look
like exactly. The according request and response objects are provided by the
library.