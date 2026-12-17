# TireShopCloud

An Azure Cloud Computing project at Université Antonine that converts tire shop service requests into work-slip files. The work-slip flow uses an HTTP-triggered Azure Function, a storage queue, and a queue-triggered Azure Function.

## Architecture

`RequestWorkSlip` validates a service request, returns a request ID, and enqueues the request in Azure Queue Storage. `GenerateWorkSlip` reads the queued request and saves the generated text file in Azure Blob Storage. The diagram also shows where the web app and Azure SQL fit into the overall design.

![TireShopCloud architecture and request flow](01-architecture.png)

## Build pipeline

I configured an Azure DevOps pipeline that ran on a self-hosted Linux VM agent. The pipeline published separate artifacts for the web app and Azure Functions.

![Published Azure DevOps build artifacts for TireShopWeb and TireShopFunctions](02-pipeline.png)

## Demo result

The demo generated two work-slip files in the `work-slips` Blob Storage container.

![Two generated work-slip files in Azure Blob Storage](03-work-slips.png)
