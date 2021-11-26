# Interface Reference

UniPipe Service broker translates OSB API communication into committed files in a git repo.
To automate CRUD operations on Service Instances and Bindings, you can to build a CI/CD pipeline that acts upon commits to this git repo.

Example implementations of pipelines are found in the `example/` directory. A complete instance repository of a running UniPipe Service Broker instance can be found under (meshcloud/unipipe-demo)[https://github.com/meshcloud/unipipe-demo].

Below is the reference documentation for ways to interact with UniPipe Service Broker.

## Git commit messages

Git commit messages by UniPipe service broker will always start with `OSB API:`.
UniPipe service broker writes the following git commit messages, depending on the event:

- Service Instance creation commits:
  `OSB API: Created Service instance {ServiceInstanceId}`
- Service Instance deletion commits:
  `OSB API: Marked Service instance {ServiceInstanceId} as deleted.`
- Service Binding creation commits:
  `OSB API: Created Service binding {ServiceBindingID}`
- Service Binding deletion commits:
  `OSB API: Marked Service binding ${ServiceBindingID} as deleted.`

> Reading git commits of UniPipe service broker is useful for registering that some service or service binding is (de)provisioned.

## Instance Git Repo structure

The repository that stores the state of instances, bindings and the catalog is called instance git repository.
UniPipe service broker expects the following structure:

```yaml
catalog.yml           # file that contains all infos about services and plans this Service broker provides
instances
    <instance-id>
        instance.yml  # contains all service instance info written by the
        status.yml    # this file contains the current status, which is updated by the pipeline
        bindings
            <binding-id>
                binding.yml # contains all binding info written by the UniPipe Service Broker
                status.yml  # this file contains the current status, which is updated by the pipeline
```

> Use unipipe cli to parse an instance repository: `unipipe list --help`

## catalog.yml

The list of provided services and their plans has to be defined in this file.
The following is an example for a catalog file:

```yaml
services:
  - id: "d40133dd-8373-4c25-8014-fde98f38a728"
    name: "example-osb"
    description: "This service spins up a host with OpenStack and Cloud Foundry CLI installed."
    bindable: true
    tags:
      - "example"
    plans:
      - id: "a13edcdf-eb54-44d3-8902-8f24d5acb07e"
        name: "S"
        description: "A small host with OpenStack and CloudFoundry CLI installed"
        free: true
        bindable: true
      - id: "b387b010-c002-4eab-8902-3851694ef7ba"
        name: "M"
        description: "A medium host with OpenStack and CloudFoundry CLI installed"
        free: true
        bindable: true
```

> Use unipipe cli to generate a more elaborate example file: `unipipe generate catalog` 

## instance.yml

The YAML structure is based on the OSB Spec (see
[expected_instance.yml](src/test/resources/expected_instance.yml)). You can use
all information provided in this file in your CI/CD pipeline. The most essential
properties that will be used in all service brokers are `planId` and `deleted`.
The `deleted` property is the one that indicates to the pipeline, that this
instance shall be deleted.

> Use unipipe cli to transform instance.yml files into file formats that match your needs: `unipipe transform --help`

## binding.yml

It is basically the same as the instance.yml, but on binding level. For an
example file, see
[expected_binding.yml](src/test/resources/expected_binding.yml).

## status.yml

This file contains the current status information and looks like this:

```yaml
status: "in progress"
description: "Provisioning service instance"
```

The pipeline has to update this file. When the instance or binding has been
processed successfully, the status must be updated to `succeeded`. In case of a
failure, it must be set to `failed`. While the pipeline is still working, it
might update the description, to give the user some more information about the
progress of his request.

> Use unipipe cli to write status.yml files: `unipipe update --help`

## About UniPipe Service Broker Implementation

This implementation is based on Spring's
[Spring Cloud Open Service Broker](https://spring.io/projects/spring-cloud-open-service-broker).
This library provides all controllers necessary to implement the OSB API. You
only have to implement specific services and can focus on the actual
implementation of your Service Broker and no details of how the API must look
like exactly. The according request and response objects are provided by the
library.

# Configuration Reference

UniPipe service broker reads the following environment variables.

- `GIT_REMOTE`: The remote Git repository to push the repo to
- `GIT_REMOTE-BRANCH`: The used branch of the remote Git repository
- `GIT_LOCAL-PATH`: The path where the local Git Repo shall be created/used.
  Defaults to tmp/git
- `GIT_SSH-KEY`: If you want to use SSH, this is the PEM encoded RSA SSH key to
  be used for accessing the remote repo. Linebreaks must be replaced with
  spaces.
- `GIT_USERNAME`: If you use HTTPS to access the git repo, define the HTTPS
  username here
- `GIT_PASSWORD`: If you use HTTPS to access the git repo, define the HTTPS
  password here
- `APP_BASIC-AUTH-USERNAME`: The service broker API itself is secured via HTTP
  Basic Auth. Define the username for this here.
- `APP_BASIC-AUTH-PASSWORD`: Define the basic auth password for requests against
  the API

The expected format for the `GIT_SSH-KEY` variable looks like this:

```text
GIT_SSH-KEY=-----BEGIN RSA PRIVATE KEY----- Hgiud8z89ijiojdobdikdosaa+hnjk789hdsanlklmladlsagasHOHAo7869+bcG x9tD2aI3...ysKQfmAnDBdG4= -----END RSA PRIVATE KEY-----
```

There is a space `` between `-----BEGIN RSA PRIVATE KEY-----` and
the key as well as between the key and `----END RSA PRIVATE KEY-----`. If you
omit these spaces unipipe will not be able to read the private key. Please also
note that the RSA key is PEM encoded and therefore starts with
`-----BEGIN RSA PRIVATE KEY-----`. OpenSSH encoded keys starting with
`-----BEGIN OPENSSH PRIVATE KEY-----` must be converted to PEM before being
used.

