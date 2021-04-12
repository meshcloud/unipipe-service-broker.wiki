# Welcome to the unipipe-service-broker wiki!


# UniPipe Service Broker

A universal service broker to connect CI/CD pipelines with platforms that speak [OSB API](https://www.openservicebrokerapi.org/).

This project implements the OSB API and stores information about instances and bindings in a git repository. 
The services will be created in a later step via a CI/CD pipeline that tracks the git repository. This decoupling allows using UniPipe Service Broker with any CI/CD piepline of your choice that will do the actual provisioning.

![A marketplace that integrates with a Service Broker](https://github.com/meshcloud/unipipe-service-broker/blob/master/assets/OSB-Graphic-03.png)

UniPipe Service Broker was formerly known as generic OSB API.

Please see the [README.md](https://github.com/meshcloud/unipipe-service-broker/blob/master/README.md) for configuration options of the UniPipe Service Broker
