# Getting started ⚡️

* ▶️ [Getting Started (this page)](#getting-started)
* ⏬ [Deploy and Configure the Storage Manager](2-Deploy-And-Configure-the-SM)
* ⏬ [Integration Guide](Integration-Guide)
* ⏬ [API Management](API-Management)

# Storage Manager Preparation

## Container

The PDP Service is packaged and delivered as a [Docker](https://docker.com) container.

You can either

👷‍♀️ [Build and deploy your own PDP Service](Deploy-And-Configure-the-SM)

or

🚢 Use the [latest release version](https://github.com/AlviVilla/er_storage_manager/releases) available on Docker Hub as [AlviVilla/er_storage_manager:latest](https://hub.docker.com/r/AlviVilla/er_storage_manager)

In this guide, we assume using a locally packaged Storage Manger (SM) so we will refer to `er_storage_manager:latest` as the docker image. Please substitute with your image tag.

## Scope

The scope for this repository is to offer a storage service based in MongoDB to expose the operations available through the API endpoints.
This will contain in the future the logic of querying the data within it by bounding to a User Interface service.


> ⏭️ Next step: [Deploy and Configure the Storage Manager](Deploy-And-Configure-the-SM)
