# Cloud Tech Tallinn 2027 session materials

This repository contains supporting material for a session at Cloud Tech Tallinn 2027.

The `main` branch is intentionally a blank, hello-world-style starting point for the demo.

Other branches will contain fallback versions to use if the latest demo fails during the session.

## Deployment

GitHub Actions builds `Pokedex` and deploys changes pushed to `main` to [Azure Static Web Apps](https://black-plant-0abef2710.3.azurestaticapps.net). Pull requests from branches in this repository get a separate preview environment. The workflow removes the preview when the pull request closes. Pull requests from forks do not get previews because they cannot access the deployment secret.

The workflow uses the repository secret `AZURE_STATIC_WEB_APPS_API_TOKEN`. If it needs to be replaced, copy the deployment token from the `pokedex-tallinn` Static Web App in Azure and update the GitHub Actions secret.
