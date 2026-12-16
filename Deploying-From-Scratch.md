While we hope the current instance of the site will always be healthy, these are instructions for creating each service from scratch if necessary, starting from least to most dependencies. This assumes you have access to an Azure subscription.

# Prerequisites
1. Choose a region. If possible, put all resources in the same region and the region as close to players as possible. Currently, most resources are in West US (California) with a few in West US 2 (Washington). West US 2 may not have capacity for new resources.

# Resource Group
1. Create a resource group for billing. All objects below should be added to the resource group (splitting resource groups if necessary is usually fine, but don't do it for compute because that prevents sharing instances).

# Storage
This will hold puzzles and site support files in Blob Storage and propagate sync data in Tables.

1. Create a Storage account in the chosen region.
   1. Set the region and resource group
   1. Set the primary service to Blob Storage
   1. Choose Standard performance
   1. Choose Geo-redundant storage
   1. Choose General purpose primary workload.
1. Note the storage account name
1. On the Security + Networking > Access Keys page, copy the storage connection string for later.

# Entra ID App
1. Under Microsoft Entra ID > Add > App Registration
1. Choose a name that users will see when they sign up such as "Microsoft Puzzlehunt"
1. Supported account types "Any Entra Tenant + Personal Microsoft Accounts"
1. Skip redirect for now
1. Register
1. Note the app id for later
1. Note the password for later

# Database
1. Create a SQL Server
1. Create a SQL Database on that server

# Azure SignalR Server

# Web Service

# Function App

# Application Insights