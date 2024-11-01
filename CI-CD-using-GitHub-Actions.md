
This project's CI/CD pipeline is defined using GitHub Actions workflows in the `preview.yaml` and `production.yaml` files. These workflows automate the process of building, testing, and deploying the application to different environments (preview and production). Here's an explanation of how each workflow operates:

# Preview Deployment
This workflow handles the deployment of the application to a preview environment whenever there is a push to any branch except the `main` branch.

**Workflow Trigger**
  ```
  on:
  push:
    branches-ignore:
      - main
```
This workflow is triggered by a push event to any branch except  `main`.

**Jobs**
1. Setup
	```
	  jobs:
	    setup:
	      runs-on: ubuntu-latest
	      steps:
		    - uses: actions/checkout@v2
		    - name: Install Vercel CLI
		      run: npm install --global vercel@latest
		    - name: Setup Node.js
			  uses: actions/setup-node@v2
			  with:
			    node-version: ${{ env.NODE_VERSION }}
			- name: Cache node modules
			  uses: actions/cache@v2
			  with:
			    path: ~/npm
			    key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
			    restore-keys: |
				    ${{ runner.os }}-node-
	```
   - **Checkout Code**: Checks out the repository code.
   - **Install Vercel CLI**: Installs the Vercel CLI globally.
   - **Set up Node.js**: Sets up the specified Node.js version. 
   - **Cache Dependencies**: Caches the `node_modules` directory to speed up subsequent builds.
2. Install and Test Coverage
	```
	  install_and_test_coverage:
	    runs-on: ubuntu-latest
	    needs: setup
	    steps:
	      - uses: actions/checkout@v2
	      - name: Install dependencies
	        run: npm install
	      - name: Run tests with coverage
	        run: npm run test:ci
	```
	- **Install Dependencies**: Installs the project dependencies.
	- **Run tests**: Runs the tests and generates a coverage report
3. Build and Deploy
```
	  build_deploy:
	    runs-on: ubuntu-latest
	    needs: install_and_test_coverage
	    outputs:
	      deployment-url: ${{ steps.extract-url.outputs.deployment-url }}
	    steps:
	      - uses: actions/checkout@v2
	      - name: Restore Node.js Cache
	        uses: actions/cache@v2
	        with:
	          path: ~/.npm
	          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
	      - name: Pull Vercel Environment Information
	        if: success()
	        run: vercel pull --yes --environment=preview --token=${{ secrets.VERCEL_TOKEN }}
	      - name: Build Project Artifacts
	        run: vercel build --token=${{ secrets.VERCEL_TOKEN }}
	      - name: Deploy Project Artifacts to Vercel
	        run: vercel deploy --prebuilt --token=${{ secrets.VERCEL_TOKEN }} > deployment-url.txt
	      - name: Extract Deployment URL
	        id: extract-url
	        run: echo "::set-output name=deployment-url::$(tail -1 deployment-url.txt)"
```
   - **Restore Node.js Cache**: Restores the cached `node_modules` directory.
	- **Pull Vercel Environment Information**: Pulls the Vercel environment configuration for the preview environment. 
	- **Build Project Artifacts**: Builds the project using Vercel.
	- **Deploy Project Artifacts to Vercel**: Deploys the built artifacts to Vercel and captures the deployment URL.
	- **Extract Deployment URL**: Extracts the deployment URL from the Vercel deployment output.
4. Notifications
```
	  notifications:
	    runs-on: ubuntu-latest
	    needs: build_deploy
	    steps:
	      - name: Send Success Notification
	        if: needs.build_deploy.result == 'success'
	        run: |
	          DEPLOYMENT_URL=${{ needs.build_deploy.outputs.deployment-url }}
	          SHORT_SHA=$(echo ${{ github.sha }} | cut -c1-7)
	          COMMIT_URL="https://github.com/${{ github.repository }}/commit/${{ github.sha }}"
	          COMMIT_MESSAGE="${{ github.event.head_commit.message }}"
	          MESSAGE=$(printf "✅🔍 Preview Deployment Succeeded\n\nRepository: ${{ github.repository }}\nCommit: $SHORT_SHA\nCommit message: $COMMIT_MESSAGE\nLast commit: $COMMIT_URL\n\nView deployment: $DEPLOYMENT_URL")
	          curl -s -X POST https://api.telegram.org/bot$TELEGRAM_TOKEN/sendMessage -d chat_id=$TELEGRAM_CHAT_ID -d text="$MESSAGE"
	      - name: Send Failure Notification
	        if: needs.build_deploy.result == 'failure'
	        run: |
	          GITHUB_RUN_URL="https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }}"
	          SHORT_SHA=$(echo ${{ github.sha }} | cut -c1-7)
	          COMMIT_URL="https://github.com/${{ github.repository }}/commit/${{ github.sha }}"
	          COMMIT_MESSAGE="${{ github.event.head_commit.message }}"
	          MESSAGE=$(printf "❌ Preview Deployment Failed\n\nRepository: ${{ github.repository }}\nCommit: $SHORT_SHA\nCommit message: $COMMIT_MESSAGE\nLast commit: $COMMIT_URL\n\nCheck details: $GITHUB_RUN_URL")
	          curl -s -X POST https://api.telegram.org/bot$TELEGRAM_TOKEN/sendMessage -d chat_id=$TELEGRAM_CHAT_ID -d text="$MESSAGE"

```
- **Send Success Notification**: Sends a success notification to a Telegram chat if the deployment succeeds.
- **Send Failure Notification**: Sends a failure notification to a Telegram chat if the deployment fails.

# Production Deployment
This workflow handles the deployment of the application to the production environment whenever there is a push to the  `main`  branch.

**Workflow Trigger**
```
on:
  push:
    branches:
      - main
```
This workflow is triggered by a push event to the  `main`  branch.

**Jobs**
1. Setup
2. Install Test and Sonar Analysis
3. Build and Deploy
4. Notifications
5. Security Scan
# Summary
* **Preview Deployment** : The `preview.yaml` workflow is triggered on pushes to any branch expect `main`. It sets up the environment, installs dependencies, runs tests, builds the project, deploys it to Vercel, and sends notifications about the deployment status.
* **Production Deployment** : The `production.yaml` workflow is triggered on pushes to the `main` branch. It follows a similar process to the preview deployment but targets the production environment and sends notifications accordingly.


