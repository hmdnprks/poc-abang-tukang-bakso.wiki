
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
![CleanShot 2024-11-01 at 14 22 29@2x](https://github.com/user-attachments/assets/f4c0b0b5-81e7-477f-ae43-d4647d4a75d1)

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
![CleanShot 2024-11-01 at 14 21 22@2x](https://github.com/user-attachments/assets/0feac0c6-165d-4d46-b0db-60e69b7ca377)

1. Setup
    It runs the same job with preview deployment
3. Install Test and Sonar Analysis
Installs dependencies, runs tests, and performs a SonarQube analysis for code quality.
	```
	install_test_and_sonar_analysis:
	    runs-on: ubuntu-latest
	    needs: setup
	    outputs:
	      quality_gate_passed: ${{ steps.quality_gate.outputs.quality_gate_passed }}
	    steps:
	      - uses: actions/checkout@v2
	      - name: Install dependencies
	        run: npm install
	      - name: Run tests with coverage
	        run: npm run test:ci
	      - name: Run SonarQube Scanner
	        uses: SonarSource/sonarcloud-github-action@master
	        with:
	          args: >
	            -Dsonar.projectKey=hmdnprks_poc-abang-tukang-bakso
	            -Dsonar.organization=hmdnprks
	            -Dsonar.host.url=https://sonarcloud.io
	            -Dsonar.login=${{ env.SONAR_TOKEN }}
	            -Dsonar.javascript.lcov.reportPaths=coverage/lcov.info
	            -Dsonar.coverage.exclusions=**/*.spec.ts,**/*.spec.tsx,**/*.config.js,**/*.config.ts,**/*.setup.js,src/interfaces/*.ts,src/app/profile/*.tsx,src/middleware.ts
	      - name: Check SonarQube Quality Gate Status
	        id: quality_gate
	        run: |
	          URL="https://sonarcloud.io/api/qualitygates/project_status?projectKey=hmdnprks_poc-abang-tukang-bakso"
	          TOKEN="${{ secrets.SONAR_TOKEN }}"
	          STATUS="NONE"
	          while [ "$STATUS" != "OK" ] && [ "$STATUS" != "ERROR" ]; do
	            RESPONSE=$(curl -u $TOKEN: "$URL")
	            STATUS=$(echo $RESPONSE | jq -r '.projectStatus.status')
	            if [ "$STATUS" == "NONE" ]; then
	              echo "Quality Gate status is pending..."
	              sleep 10
	            elif [ "$STATUS" == "ERROR" ]; then
	              echo "Quality Gate failed."
	              echo "::set-output name=quality_gate_passed::false"
	              exit 0
	            fi
	          done
	          echo "Quality Gate passed."
	          echo "::set-output name=quality_gate_passed::true"
	        env:
	          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
	```
	- **Install Dependencies**: Runs `npm install`
	- **Run tests with coverage**: Runs `npm run test:ci` to check code coverage
	- **Run SonarQube analysis**: Uses the `SonarSource/sonarcloud-github-action` to submit code quality and test coverage reports to SonarCloud.
	- **Check SonarQube quality gate**: Polls SonarQube's API until it returns a quality gate status. If passed, sets `quality_gate_passed` to true; otherwise, false.
4. Build and Deploy
Builds and deploys the project to Vercel if the quality gate is passed. It runs on `ubuntu-latest` and depends on the `install_test_and_sonar_analysis` job. It will make the deployment conditional on passing the quality gate.
	```
	build_deploy:
	    runs-on: ubuntu-latest
	    needs: install_test_and_sonar_analysis
	    # if: needs.install_test_and_sonar_analysis.outputs.quality_gate_passed == 'true'
	    steps:
	      - uses: actions/checkout@v2
	      - name: Restore Node.js Cache
	        uses: actions/cache@v2
	        with:
	          path: ~/.npm
	          key: ${{ runner.os }}-node-${{ hashFiles('**/package-lock.json') }}
	      - name: Pull Vercel Environment Information
	        run: vercel pull --yes --environment=production --token=${{ secrets.VERCEL_TOKEN }}
	      - name: Build Project Artifacts
	        run: vercel build --prod --token=${{ secrets.VERCEL_TOKEN }}
	      - name: Deploy Project Artifacts to Vercel
	        run: vercel deploy --prebuilt --prod --token=${{ secrets.VERCEL_TOKEN }} > deployment-url.txt
	      - name: Extract Deployment URL
	        id: extract-url
	        run: echo "::set-output name=deployment-url::$(tail -1 deployment-url.txt)"

	```
- **Node.js Cache Restore**: Uses the cache action to restore previously cached Node.js dependencies.
- **Pull Vercel Environment Information**: Prepares the Vercel production environment.
- **Build Project**: Builds artifacts using Vercel’s build command.
- **Deploy project**: Deploys the prebuilt artifacts to Vercel and outputs the deployment URL.
- **Extract Deployment URL**: Extracts the deployment URL from the Vercel deployment output.
5. Notifications
Sends a notification to Telegram on success or failure of the deployment. It runs on `ubuntu-latest`, depends on `build_deploy` and `install_test_and_sonar_analysis`
	```
	notifications:

		runs-on:  ubuntu-latest

		needs:  [build_deploy,  install_test_and_sonar_analysis]

		steps:

		 -  name:  Send Success Notification

			if:  needs.build_deploy.result == 'success'

			run:  |

			DEPLOYMENT_URL="https://poc-map-bakso.hamdan.id"

			SHORT_SHA=$(echo ${{ github.sha }} | cut -c1-7)

			COMMIT_URL="https://github.com/${{ github.repository }}/commit/${{ github.sha }}"

			COMMIT_MESSAGE="${{ github.event.head_commit.message }}"

			MESSAGE=$(printf "✅🚀 Production Deployment Succeeded\n\nRepository: ${{ github.repository }}\nCommit: $SHORT_SHA\nCommit message: $COMMIT_MESSAGE\nLast commit: $COMMIT_URL\n\nView deployment: $DEPLOYMENT_URL")

			curl -s -X POST https://api.telegram.org/bot$TELEGRAM_TOKEN/sendMessage -d chat_id=$TELEGRAM_CHAT_ID -d text="$MESSAGE"

		-  name:  Send Failure Notification

			if:  needs.build_deploy.result == 'failure'

			run:  |

			GITHUB_RUN_URL="https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }}"

			SHORT_SHA=$(echo ${{ github.sha }} | cut -c1-7)

			COMMIT_URL="https://github.com/${{ github.repository }}/commit/${{ github.sha }}"

			COMMIT_MESSAGE="${{ github.event.head_commit.message }}"

			MESSAGE=$(printf "❌ Production Deployment Failed\n\nRepository: ${{ github.repository }}\nCommit: $SHORT_SHA\nCommit message: $COMMIT_MESSAGE\nLast commit: $COMMIT_URL\n\nCheck details: $GITHUB_RUN_URL")

			curl -s -X POST https://api.telegram.org/bot$TELEGRAM_TOKEN/sendMessage -d chat_id=$TELEGRAM_CHAT_ID -d text="$MESSAGE"
	```
- **Send Success Notification**: Sends a success message to Telegram if deployment succeeded, including the deployment URL, short commit hash, and commit message.
- **Send Failure Notification**: Sends a failure message to Telegram if deployment failed, with the same commit details and a link to view the GitHub Action logs.
6. Security Scan
Runs a security scan on the deployed application using OWASP ZAP
	```
	security_scan:
	    runs-on: ubuntu-latest
	    needs: build_deploy
	    steps:
	      - name: ZAP Scan
	        uses: zaproxy/action-baseline@v0.13.0
	        with:
	          target: ${{ env.PRODUCTION_DEPLOYMENT_URL }}
	```
	-   **ZAP Scan**: Executes an OWASP ZAP baseline scan on the production deployment URL to identify security vulnerabilities.

# Summary
* **Preview Deployment** : The `preview.yaml` workflow is triggered on pushes to any branch expect `main`. It sets up the environment, installs dependencies, runs tests, builds the project, deploys it to Vercel, and sends notifications about the deployment status.
* **Production Deployment** : The `production.yaml` workflow is triggered on pushes to the `main` branch. It follows a similar process to the preview deployment but targets the production environment and sends notifications accordingly.


