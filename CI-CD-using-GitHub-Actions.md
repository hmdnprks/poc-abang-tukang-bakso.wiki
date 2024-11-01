This project's CI/CD pipeline is defined using GitHub Actions workflows in the `preview.yaml` and `production.yaml` files. These workflows automate the process of building, testing, and deploying the application to different environments (preview and production). Here's an explanation of how each workflow operates:

**Preview Deployment**
This workflow handles the deployment of the application to a preview environment whenever there is a push to any branch except the `main` branch.


# Summary
* **Preview Deployment** : The `preview.yaml` workflow is triggered on pushes to any branch expect `main`. It sets up the environment, installs dependencies, runs tests, builds the project, deploys it to Vercel, and sends notifications about the deployment status.
* **Production Deployment** : The `production.yaml` workflow is triggered on pushes to the `main` branch. It follows a similar process to the preview deployment but targets the production environment and sends notifications accordingly.


