# Azure Data Factory CI/CD Pipeline

## Introduction
This project implements a fully automated CI/CD pipeline for Azure Data Factory (ADF) using Azure DevOps. It enables seamless deployment of ADF pipelines across multiple environments (DEV, QA, and Production) using ARM templates, eliminating manual deployments and ensuring consistency across environments.

## Credits
CI CD Full Course For Data Engineers With Azure DevOps  by **Ansh Lamba** on YouTube.

## Getting Started

### Installation Process
1. Clone this repository from Azure DevOps
2. Set up Azure DevOps project and connect to this repository
3. Configure service connections for DEV, QA, and PROD environments
4. Create variable groups for each environment in Azure DevOps

### Software Dependencies
- Azure Data Factory
- Azure DevOps
- Azure Storage Account (per environment)
- Node.js 18.x (for ARM template generation)
- ADF Utilities NPM package (`@microsoft/azure-devops-extension-sdk`)

### Pipeline Structure
```
adf_cicd_repo/
  ├── cicd/
  │   ├── pipeline/
  │   │   └── cicd_pipeline.yml    # Main pipeline
  │   ├── templates/
  │   │   ├── build.yml            # Build template
  │   │   └── deploy.yml           # Deploy template
  │   └── ARMParams/
  │       ├── dev.json             # DEV parameters
  │       ├── qa.json              # QA parameters
  │       └── prod.json            # PROD parameters
  └── parameter.json               # Lookup parameters
```

### Latest Releases
- v1.0.0 — Initial CI/CD pipeline setup with DEV, QA, and PROD deployments

## Build and Test

### How the Pipeline Works
1. Developer publishes changes in ADF DEV workspace
2. CI pipeline triggers automatically on push to main branch
3. ARM template is generated using ADF Utilities NPM package
4. ARM template artifact is published
5. CD pipeline deploys to DEV → QA → Production sequentially

### Running the Pipeline
1. Go to **Azure DevOps → Pipelines**
2. Select `adf_cicd_repo` pipeline
3. Click **Run Pipeline**
4. Monitor each stage — Build ARM → Deploy DEV → Deploy QA → Deploy Production

### Environment Variables Required
| Variable | Description |
|----------|-------------|
| `AzureResourceManagerConnection` | Service connection name |
| `DataFactory` | ADF instance name |
| `ResourceGroup` | Azure resource group |
| `SubscriptionId` | Azure subscription ID |

## Contribute
1. Fork this repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Make your changes in ADF DEV workspace
4. Publish changes to generate updated ARM template
5. Commit and push your branch
6. Create a Pull Request to `main` branch
7. Pipeline will automatically validate and deploy changes

For more information on Azure Data Factory CI/CD best practices, refer to the [official Microsoft documentation](https://learn.microsoft.com/en-us/azure/data-factory/continuous-integration-delivery).
