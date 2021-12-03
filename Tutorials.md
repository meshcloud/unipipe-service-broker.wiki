The tutorials on this page are the ideal place to get started on your service owner journey. They are meant to be run in order. The headlines give you orientation where you are in the process of getting UniPipe service broker up and running.

Have fun!

> You'll need unipipe cli installed to follow the instructions on this page. [🕹️ How to install Unipipe CLI](https://github.com/meshcloud/unipipe-service-broker/wiki/How-To-Guides#%EF%B8%8F-how-to-install-unipipe-cli)

# 📒 Your first service catalog for UniPipe Service Broker
Start by deploying UniPipe Service Broker as described in the [How To Guides section](https://github.com/meshcloud/unipipe-service-broker/wiki/How-To-Guides#-how-to-deploy-unipipe-service-broker).

After you have deployed UniPipe Service Broker, it's time to define a [catalog.yml](https://github.com/meshcloud/unipipe-service-broker/wiki/Reference#catalogyml) that UniPipe can advertise to Platforms.

We are going to use an example file provided by `unipipe generate` to generate a catalog with an example service offering.

Open a terminal and navigate into the instance repository. Use unipipe cli to generate an example catalog:
```sh
# UniPipe Service Broker expects catalog.yml in root of the instance repository
unipipe generate catalog --destination .
```

Commit the catalog file and push your changes to the git repository.

The service broker fetches the `catalog.yml` and makes it available under `https://<service-broker-url>/v2/catalog`. To test this, simply open `https://<service-broker-url>/v2/catalog` with your browser and enter the basic auth credentials that are configured for your service broker.

Well done! With this setup you can advertise your service to any platform that speaks Open Service Broker API.

Register your service broker with a platform of your choice to explore your catalog on the platform.
- [meshStack](https://docs.meshcloud.io/docs/meshstack.meshmarketplace.development.html#register-your-service-broker)
- [Cloud Foundry](https://docs.cloudfoundry.org/services/managing-service-brokers.html#register-broker)
- [Kubernetes](https://kubernetes.io/docs/concepts/extend-kubernetes/service-catalog/)

The following page can be used to customize your catalog template for meshStack Platform. It is especially useful for customizing your widgets. https://docs.meshcloud.io/docs/meshstack.meshmarketplace.profile.html#things-to-keep-in-mind

Once you order your first instance, an [instance.yml](https://github.com/meshcloud/unipipe-service-broker/wiki/Reference#instanceyml) file will appear in the instance git repository. This is the file that your CI/CD pipeline will get all information it needs to manage the service instance.

> In the next tutorial, you will learn how `unipipe transform` allows you to process [instance.yml](https://github.com/meshcloud/unipipe-service-broker/wiki/Reference#instanceyml) files.

# 🗃️ Working with instance.yml files using unipipe transform
After you have [created your first catalog](https://github.com/meshcloud/unipipe-service-broker/wiki/Tutorials#-your-first-service-catalog-for-unipipe-service-broker) and ordered a first instance, it's time to figure out how the CI/CD pipeline will work with [instance.yml](https://github.com/meshcloud/unipipe-service-broker/wiki/Reference#instanceyml) files.

We are going to use an example file provided by `unipipe generate` to generate a registry of handlers that we then use in `unipipe transform` on our example service offering. The advantage here is, that we can later use the same commands in our CI/CD pipeline to manage new instances without parsing YAML.

A handler is a typescript function that describes an output path and format for a service instance. Because [catalog.yml](https://github.com/meshcloud/unipipe-service-broker/wiki/Reference#catalogyml) holds a list of services and not every service might need the same transformation, we need to specify which handler is responsible for which service definition id.

Let's find out what service definition id we have in our catalog. If you have [yq](https://github.com/mikefarah/yq) installed you can run `cat catalog.yml | yq e '.services[].id' -` to get a list of all service definition ids in your catalog.yml. Alternatively, do `cat catalog.yml` and check the `id` fields in the services list.

```sh
# Example output. Your result will differ, because `unipipe generate` uses randomly generated UUIDs for every generated catalog.
$ cat catalog.yml | yq e '.services[].id' -

"07555200-7f39-4125-81d3-7dd17a4bc38e"
"fa262d12-8b6b-4a45-b07a-27410cd87f9b"
"e0d19ebe-0fad-423b-a7ae-46f54b56ae84"
```

Note down one of these ids for the following steps.

Use unipipe cli to generate a handler for this id.
```sh
$ unipipe generate transform-handler --handler handler_b --destination .
# Put in the id for your service definition id
? Write the Service Id that will be controlled by the handler. Press enter to continue. (Default: Auto-generated UUID) › 07555200-7f39-4125-81d3-7dd17a4bc38e
```

The generated handler produces a file under `customers/$customer_id/$project_id/params.json` that has the same context as the instance.yml file, but in JSON format.

Try to apply the handler by running
```sh
unipipe transform --registry-of-handlers handlers.js .
```

If any instances are found that match the service definition id, the above command will create new files according to what's defined in `handlers.js`.

Good job! You are now ready to jump into developing your first UniPipe Service Broker pipeline.

# 📜 Working with execution-scripts
Execution scripts are optional steps to perform your pipeline logic. The CI/CD pipelines(workflows) can also adapt the same logic as well. When the `handler.js` file creates the new serviceInstance folders/templates, you can use the execution-script to automate your resource creation or deletion. You can use `unipipe generate execution-script` command to create Terraform execution script as an example. This script also has logic that defines whether these serviceInstances will be created or deleted for each instance.

```
unipipe generate execution-script --destination .
```

# ⚙️ Your first UniPipe Service Broker pipeline using GitHub actions

We are going to use example files provided by `unipipe generate` to generate a GitHub actions pipeline that acts on commits by UniPipe.

Define a pipeline that acts on any commit
```sh
# GitHub expects workflow definitions in .github/workflows/
unipipe generate github-workflow --destination .github/workflows/
```

Commit your Github workflow into your repository as `.github/workflows/github-workflow.yml`. Once the CI/CD pipeline is set, the workflow will look like below.

![Unipipe Workflow](https://github.com/meshcloud/unipipe-service-broker/blob/master/.github/unipipe-workflow.png "Unipipe Workflow")

You can use the following `mermaid.js` code to create the same diagram
```mermaid
flowchart LR
    MarketplaceService--New Instance Request-->OSBContainer
    OSBContainer--Commit the request into the GIT repository-->CodeRepo
    CodeRepo--Triggers CI/CD pipeline-->CodePipeline

subgraph PipelineSteps
    direction LR
    DownloadUnipipeCLI
    DownloadTerraform
    ExecuteUnipipeTransform
    ExecuteShellScript
    ExecuteUnipipeUpdate
end
    CodePipeline-->PipelineSteps
    PipelineSteps--Commit the latest changes with skip-ci method-->CodeRepo
```

# 🗂️ How to prepare your directory to work with multiple marketplace services

Every UniPipe service broker instance can manage multiple services. Start by defining services in your [catalog.yml](https://github.com/meshcloud/unipipe-service-broker/wiki/Reference#catalogyml), for example by following [this tutorial](https://github.com/meshcloud/unipipe-service-broker/wiki/Tutorials#-your-first-service-catalog-for-unipipe-service-broker) file. 
Prepare a [handler.js](https://github.com/meshcloud/unipipe-service-broker/wiki/Tutorials#%EF%B8%8F-working-with-instanceyml-files-using-unipipe-transform) transformation script for every service definition.
In the last step, your CI/CD pipeline's job is to execute `unipipe transform` and finally, do what is necessary for service management, [the execution scripts tutorial](https://github.com/meshcloud/unipipe-service-broker/wiki/Tutorials#working-with-execution-scripts) gives an idea on how to do that.

This is how your directory might end up looking.

![Unipipe Directory Structure](https://github.com/meshcloud/unipipe-service-broker/blob/master/.github/unipipe-directory-structure.png "Unipipe Directory Structure")

# 🗺️ I finished the tutorials. Where to go from here?
Your journey is just beginning. 

You can continue by [🕵️ Learning by examples](https://github.com/meshcloud/unipipe-service-broker/wiki#%EF%B8%8F-learning-by-examples)