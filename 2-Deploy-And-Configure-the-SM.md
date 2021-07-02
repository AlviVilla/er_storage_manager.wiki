## Index

* ▶️ [Getting Started](1-Getting-Started)
* ⏬ [Deploy and Configure the Storage Manager (this page)](#2-Deploy-And-Configure-the-SM)
* ⏬ [Integration Guide](Integration-Guide)
* ⏬ [API Management](API-Management)

## Introduction
In order to initialize a local Storage Manager instance, it will be necessary to:
* Pre-configure the repositories configuration file
* Build the Storage Manager Docker Image
* Select a method for the deployment

## Configuration


The Storage Manager gets all its configuration (if the env variables are not used) from the file located under `src/config/config.json`.
The parameters that are accepted, and their meaning, are as follows:

- **host**: Host for the proxy to listen on. For example, "0.0.0.0" will listen on all interfaces
- **port**: Port for the proxy to listen on. By default, **5567**. Keep in mind you will have to edit the docker file and/or kubernetes yaml file in order for all the prot forwarding to work.
- **debug_mode**: Toggle on/off (bool) a debug mode of Flask. In a production environment, this should be false.


## Deployment using Docker
### Usage & functionality

For simplicity, docker is the best approach to run. First build the image (make sure you are in the folder where Dockerfile is):

```sh
docker build -t er_storage_manager .
```

Then simply run:
```sh
docker run -p 5567:5567 -d er_storage_manager 
```

If by any reason you are unable to bind port 5567, you can use a different one:

```sh
docker run -p <desired-port>:5567 -d er_storage_manager
```

If this is running in a development environment without proper DNS setup, add the following to your docker run command:
```sh
--add-host <auth-server-dns>:<your-ip>
```

Where **configured-port** is the port configured inside the config.json file inside the image. The default image is called **eRural/er_storage_manager:latest**. In addition to this, it is possible to override configuration parameters through Docker Environment variables.

If this is running in a development environment without proper DNS setup, add the following to your docker run command:
```sh
--add-host <auth-server-dns>:<your-ip>
```

## Deployment using Helm Charts

### Pre-requisites

Installed Helm v2 ([Official installation guide](https://v2.helm.sh/docs/using_helm/))

Installed Minikube (Can be achieved by following the instructions in the development environtment repo [dev-env](https://github.com/AlviVilla/dev-env))

### Configuration

The global values used in the definition of the charts can be modified in the [values.yaml](https://github.com/AlviVilla/er_storage_manager/blob/develop/charts/storage_manager/values.yaml) of the chart definition.

### Installation

In order to deploy this repository with Helm Charts is needed to navigate to the ```/charts``` path within the repo.
Run the following command specifying the name of the release:

```helm install myRelease ./storage_manager/```