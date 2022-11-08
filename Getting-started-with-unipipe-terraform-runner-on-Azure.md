# Who this tutorial is for

You want to build your first service using unipipe + terraform.

# Prerequesites

* write permissions on an empty git repository that supports SSH access; this tutorial will work with a GitHub repository
* unipipe cli installed
* contributor rights on an Azure subscription that should host the service-broker and terraform-runner containers

# Steps

## Deploying on Azure

We are going to use the [terraform-azure-unipipe](https://github.com/meshcloud/terraform-azure-unipipe) module for deployment.

Copy the files in the `examples/standard-deployment-with-terraform-runner` folder into your empty git repository under `terraform/deployment`

```sh
mkdir -p terraform/deployment
cd terraform/deployment
curl https://raw.githubusercontent.com/meshcloud/terraform-azure-unipipe/main/examples/standard-deployment-with-terraform-runner/main.tf > main.tf
curl https://raw.githubusercontent.com/meshcloud/terraform-azure-unipipe/main/examples/standard-deployment-with-terraform-runner/outputs.tf > outputs.tf
```

Open the `main.tf` file and replace all '...' with proper values.

Run `terraform init` and then `terraform apply`.

The resource group should look something like this

<img width="1763" alt="image" src="https://user-images.githubusercontent.com/67903933/200546441-6142946c-0a4a-44ba-9515-6496e54fbc43.png">


## Create a hello world service

Run `unipipe generate terraform-runner-hello-world` in the repository root.

This will generate a set of files

```
├── README.md
├── catalog.yml
└── terraform
    ├── <uuid matching the service definition id in the catalog.yml file>
    │   ├── backend.tf
    │   ├── main.tf
    │   └── variables.tf
    └── deployment
        ├── README.md
        ├── main.tf
        ├── outputs.tf
        └── terraform.tfstate
```

## Register the service broker in your marketplace and order a service instance.

For meshStack, please consult the [meshcloud docs](https://docs.meshcloud.io/docs/meshstack.meshmarketplace.development.html#register-your-service-broker).

Then go on and order a service instance and a binding.

The hello-world-service will apply the terraform module in the service binding folder.

```
├── instances
│   └── f5dac40c-f280-4a1e-80c1-666fdfd04474
│       ├── bindings
│       │   └── 94e83a03-f4d2-41a1-af40-f602d3165b5a
│       │       ├── backend.tf
│       │       ├── binding.yml
│       │       ├── module.tf.json
│       │       ├── pizza_receipe_<topping chosen during order>.txt
│       │       ├── status.yml
│       │       └── terraform.tfstate.d
│       │           └── 94e83a03-f4d2-41a1-af40-f602d3165b5a
│       │               └── terraform.tfstate
│       ├── instance.yml
│       └── status.yml
```







