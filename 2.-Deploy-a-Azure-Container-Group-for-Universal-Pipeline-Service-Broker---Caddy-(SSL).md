# Deploy a Azure Container Group for Universal Pipeline Service Broker + Caddy (SSL)

*Key word: deploy generic osb azure ssl https, UniPipe Service Broker*

# Prepare the deployment

You need to prepare the following:

- a git repository (where your OSB catalog.yml and service instance folders will be stored)
- a defined catalog.yml

Please use the provided guide by Microsoft for deploying a TLS side container using nginx, If you provide your own SSL certificates. (https://docs.microsoft.com/en-us/azure/container-instances/container-instances-container-group-ssl)

# Preparation in Azure

Note: you need a Azure subscription where your generic OSB is deployed to

Login into your Azure CLI to prepare your following resources in your Azure Subscription.

## create a Resource Group in you Azure subscription

```yaml
az group create --location westeurope --resource-group rs-osb-azure --tags {OSB} --subscription subscriptionId
```

## create a Storage Account in your resource group

```yaml
# Create the storage account with the paraz login --allow-no-subscriptionsameters
az storage account create \
    --resource-group rs-osb-azure \
    --name osbstorage \
    --location westeurope \
    --sku Standard_LRS \
    --subscription subscriptionId
# 1.) you can also choose other options for the sku
# https://docs.microsoft.com/en-us/rest/api/storagerp/srp_sku_types
# 2.) only lowercase and number can be used for the name
```

## create a shared file in the Storage Account

```yaml
az storage share create \
  --name acishare \
  --account-name osbstorage \
  --subscription subscriptionId
```

You need the following 3 information for your deployment file configuration (next section of this guide):

- storage-account name: in the above example it would be "osbstorage"
- share name: in the above example it would be the name used for the creation of the shared file "acishare"
- Storage account key: use the following command to get the Storage Account key:

    ```bash
    az storage account keys list \
    	--resource-group rs-osb-azure \
    	--subscription subscriptionId \
    	--account-name osbstorage --query "[0].value" --output tsv
    ```

    copy the output which will be used later.

# Create the deployment file

You need two files to deploy the Azure Container Group

- the deployment YAML file which defines your Container Group
- Caddyfile, the caddy configuration for the https reverse proxy

## the Caddyfile

You need to create a file named "Caddyfile" (it does not have a file ending).

Here is a template for the content of the Caddyfile:

```
[Domain for the Azure Container Group] {
    reverse_proxy localhost:8075
}
```

Here is an example using the ***Azure DNS label***

```
example-osb.westeurope.azurecontainer.io {
    reverse_proxy localhost:8075
}
```

*Note: You must ensure that the Azure DNS label is not already used by another resource. You can check by creating an Azure Container Instance. Skip everything and go straight to the Network Tab and enter a DNS Label.*  

You can also use your own DNS entry if you want.

You need to get the base64 string of the file, i.e. by executing the following command: 

```bash
base64 [pathToFile]
```

For the example Caddyfile it looks like this:

```bash
base64 Caddyfile                                                                                                                          [20/11/6|12:32]
output:
ABC123=
```

## the deployment YAML

Here is an template of the deployment YAML file: 

```yaml
api-version: 2019-12-01
location: westeurope
name: gneric-osb-with-ssl         # configure a name for your azure container group
properties:
  containers:
  - name: caddy                   # re-name the container if needed. Beaware of the Azure constrains for the container name 
    properties:
      image: registry.hub.docker.com/library/caddy
      ports:
      - port: 443
        protocol: TCP
      resources:
        requests:                 # you can sepc the container resource according your need
          cpu: 1.0
          memoryInGB: 1.5
      volumeMounts:
        - name: data
          mountPath: /data
        - name: config
          mountPath: /config
        - name: caddy-config
          mountPath: /etc/caddy
  - name: genericosb              # re-name the container if needed. Beaware of the Azure constrains for the container name
    properties:
      image: ghcr.io/meshcloud/unipipe-service-broker:v1.0.10
      ports:
        - port: 8075
          protocol: TCP
      resources:                  # you can sepc the container resource according your need
        requests:
          cpu: 1.0
          memoryInGB: 1.5
      environmentVariables:       # configure the generic osb environment variables accordingly to your setup. you can delete not needed parts
        - name: GIT_REMOTE
          secureValue:                  # add git repo https link, where your OSB catalog.yml is stored and where the service instance folders are created for your CI
        - name: GIT_REMOTE_BRANCH
          secureValue:                  # specify the branch of the git repo
        - name: GIT_LOCAL_PATH
          secureValue:                  # the path where the local Git Repo shall be created/used. Defaults to tmp/git
        - name: GIT_SSH_KEY
          secureValue:                  # If you want to use SSH, this is the SSH key to be used for accessing the remote repo. Linebreaks must be replaced with spaces
        - name: GIT_USERNAME
          secureValue:                  # GIT username for the GIT_REMOTE repo
        - name: GIT_PASSWORD
          secureValue:                  # GIT user password (best you use a access token) for the GIT_REMOTE repo
        - name: APP_BASIC_AUTH_USERNAME
          secureValue:                  # username for the OSB user (you need this credentials to add the OSB to meshStack in the meshPanel)
        - name: APP_BASIC_AUTH_PASSWORD
          secureValue:                  # password for the OSB user (you need this credentials to add the OSB to meshStack in the meshPanel)
  volumes:
  - secret:
      Caddyfile:                  # here you enter the base64 string of the Caddyfile
    name: caddy-config
  - name: data
    azureFile:
      sharename: acishare
      storageAccountName: osbstorage
      storageAccountKey: <Storage account key>
  - name: config
    azureFile:
      sharename: acishare
      storageAccountName: osbstorage
      storageAccountKey: <Storage account key>  
  ipAddress:
    ports:
    - port: 443
      protocol: TCP
    type: Public
    dnsNameLabel: example-osb     # only use this if you use the Azure DNS Label, otherwiese delete this line. Azure will add the i.e. westeurope.azurecontainer.io part while deploying the Azure Container Group
  osType: Linux
tags: null
type: Microsoft.ContainerInstance/containerGroups
```

For further information regarding the `environmentVariables` for the generic-osb-api visit [https://github.com/meshcloud/generic-osb-api](https://github.com/meshcloud/generic-osb-api)

Here is an example of a working deployment file (secrets are left empty for security reasons 😉):

```yaml
api-version: 2019-12-01
location: westeurope
name: gneric-osb-with-ssl
properties:
  containers:
  - name: caddy
    properties:
      image: registry.hub.docker.com/library/caddy
      ports:
      - port: 443
        protocol: TCP
      resources:
        requests:
          cpu: 1.0
          memoryInGB: 1.5
      volumeMounts:
      - name: caddy-config
        mountPath: /etc/caddy
  - name: genericosb
    properties:
      image: ghcr.io/meshcloud/unipipe-service-broker:v1.0.10
      ports:
        - port: 8075
          protocol: TCP
      resources:
        requests:
          cpu: 1.0
          memoryInGB: 1.5
      environmentVariables:
        - name: GIT_REMOTE
          secureValue:
        - name: GIT_REMOTE_BRANCH
          secureValue:
        - name: GIT_USERNAME
          secureValue: 
        - name: GIT_PASSWORD
          secureValue: 
        - name: APP_BASIC_AUTH_USERNAME
          secureValue: 
        - name: APP_BASIC_AUTH_PASSWORD
          secureValue: 
  volumes:
  - secret:
      Caddyfile: "ABC123="
    name: caddy-config
  - name: config
    azureFile:
      sharename: acishare
      storageAccountName: osbstorage
      storageAccountKey: <Storage account key>  
  ipAddress:
    ports:
    - port: 443
      protocol: TCP
    type: Public
    dnsNameLabel: example-osb
  osType: Linux
tags: null
type: Microsoft.ContainerInstance/containerGroups
```

secureValue will ensure that the environment variables are not visible in the properties of the Azure ACS container

# Deploy to Azure

Login into the AZ CLI:

```bash
az login
# your browser will open and you need to login into Azure Portal
```

Execute the following command for the AZ CLI:

```bash
az container create --file [deploymentYAML] --resource-group [resourceGroupName] --subscription [subscriptionId]
```

# Follow ups:

If you update you catalog please be aware that the unipipe-osb container does periodically pull the new catalog.yml from your git repo. Restarting the osb container will force an immediate refresh of the catalog.yml.

NOTE: Please be aware that caddy's automatic certificate provisioning (if no persistent storage is configured) is limited to 5 certificates per week → this limits the re-start as well as the stop and start of the container (and container group) to max. 5 times.

# Further references:

Unipipe OSB Github repo:

- [https://github.com/meshcloud/generic-osb-api](https://github.com/meshcloud/generic-osb-api)

Caddy documentation:

- [https://caddyserver.com/docs/automatic-https](https://caddyserver.com/docs/automatic-https)
- [https://caddyserver.com/docs/caddyfile/patterns](https://caddyserver.com/docs/caddyfile/patterns)

Azure:

- [https://docs.microsoft.com/en-us/azure/container-instances/container-instances-container-group-ssl](https://docs.microsoft.com/en-us/azure/container-instances/container-instances-container-group-ssl)
- [https://docs.microsoft.com/en-us/cli/azure/container?view=azure-cli-latest#az_container_create](https://docs.microsoft.com/en-us/cli/azure/container?view=azure-cli-latest#az_container_create)
- [https://docs.microsoft.com/en-us/azure/container-instances/container-instances-reference-yaml](https://docs.microsoft.com/en-us/azure/container-instances/container-instances-reference-yaml)
- [https://docs.microsoft.com/en-us/azure/container-instances/container-instances-volume-azure-files](https://docs.microsoft.com/en-us/azure/container-instances/container-instances-volume-azure-files)

Reference regarding secrets in Azure ACS:

- [https://zimmergren.net/azure-container-instances-and-secrets-secure-environment-variables-aci/](https://zimmergren.net/azure-container-instances-and-secrets-secure-environment-variables-aci/)
