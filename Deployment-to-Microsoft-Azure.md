This project is automatically deployed to Microsoft Azure.

Whenever someone merges a PR into main, it is automatically deployed to https://kundestyrt-nsi-frontend.azurewebsites.net/, and the same goes for PR's to dev, which is deployed to https://kundestyrt-nsi-frontend-staging.azurewebsites.net/.

This is done through GitHub action, which can be found in the folder ".github/workflows". This process dockerizes the project, sending it a Microsoft Azure container registry. It is then rendered by an app service.