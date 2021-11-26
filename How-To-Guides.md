# How to install unipipe cli

Run the command below depending on your operating system.

## Binary distribution

Check the content of the file to be sure that the install script is safe.

**Linux**

```
curl -sf -L https://raw.githubusercontent.com/meshcloud/unipipe-service-broker/master/cli/install.sh | sudo bash
```

**Mac OS X**

```
curl -sf -L https://raw.githubusercontent.com/meshcloud/unipipe-service-broker/master/cli/install.sh | sh
```

## Deno install

If you already have a [deno runtime](https://deno.land/#installation) installed on your system, you can install and upgrade unipipe cli comfortably via:

```bash
deno install --unstable --allow-read --allow-write --allow-env --allow-net --allow-run https://raw.githubusercontent.com/meshcloud/unipipe-service-broker/master/cli/unipipe/main.ts
```

Use the builtin `unipipe upgrade` command to switch to a particular official version of the cli.


# How to deploy UniPipe Service Broker on Azure with terraform

Use `unipipe` cli to generate a deployment.
```sh
unipipe generate unipipe-service-broker-deployment --deployment aci_tf --destination .
```
Open the resulting file and follow the instructions at the top.

When you are done, apply terraform.
```sh
terraform apply
```
The terraform output contains an SSH public key. The Service Broker uses the SSH key to access the git instance repository.
Grant write access on the git instance repository to this SSH key. 
- For a git repository hosted on GitHub, add the SSH key as a "Deploy Key". Follow the [official GitHub Docs](https://docs.github.com/en/developers/overview/managing-deploy-keys#setup-2) for this.
- For a git repository hosted on GitLab, add the SSH key as a "Deploy Key". Follow the [official GitLab Docs](https://docs.gitlab.com/ee/user/project/deploy_keys/#how-to-enable-deploy-keys) for this.
- For a git repository hosted on a different platform, consult the documentation of the platform provider.



## How to run UniPipe Service Broker using Docker

We publish unipipe-service-broker container images to GitHub Container Registry
[here](https://github.com/orgs/meshcloud/packages/container/unipipe-service-broker/versions).
These images are built on GitHub actions and are available publicly

```bash
docker pull ghcr.io/meshcloud/unipipe-service-broker:latest
```

Run the container with configuration passed as environment variables. 
> Environment variables are described in the [Configuration Reference](#configuration-reference).

> Note: We used to publish old versions of unipipe-service-broker as GitHub packages
> (not GHCR) which unfortunately can't be deleted from GitHub. Please make sure
> to use `ghcr.io` to pull the latest versions and not the legacy
> `docker.pkg.github.com` URLs.

> Note: You should attach a persistent volume to the image to make sure the
> changes to the local git repository are persisted in case the application
> terminates unexpectedly or restarts.

## How to deploy UniPipe Service Broker to Cloud Foundry

Configure a Manifest file like this:

```yaml
applications:
- name: unipipe-service-broker
  memory: 1024M
  path: build/libs/unipipe-service-broker-0.9.0.jar
  env:
    GIT_REMOTE: <https or ssh url for remote git repo>
    GIT_USERNAME: <if you use https, enter username here>
    GIT_PASSWORD: <if you use https, enter password here>
    APP_BASIC-AUTH-USERNAME: <the username for securing the OSB API itself>
    APP_BASIC-AUTH-PASSWORD: <the password for securing the OSB API itself>
```
> Environment variables are described in the [Configuration Reference](#configuration-reference).
Build and deploy using the manifest file from above:

```sh
# Build the jar
./gradlew build 
# Deploy it to CF
cf push -f cf-manifest.yml 
```
