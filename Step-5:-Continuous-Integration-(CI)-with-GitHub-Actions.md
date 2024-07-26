
### Push the Docker Image to Docker Hub

1. **Log in to Docker Hub from the command line:**

    ```sh
    docker login
    ```

2. **Tag the Docker image:**
   

    ```sh
    docker tag toye-devops-project mydockerhubuser/myapp:latest
    ```

3. **Push the Docker image to Docker Hub:**

    ```sh
    docker push mydockerhubuser/myapp:latest
    ```
![image](https://github.com/user-attachments/assets/f394db09-8cd7-423c-a2ca-943c0f0a9c68)

### Configure GitHub Actions to Automate the Process

1. **Create the .github/workflows Directory and CI Pipeline Configuration:**

    Ensure you have the directory `.github/workflows` in your repository.

    ```sh
    mkdir -p .github/workflows
    ```

2. **Create a CI pipeline configuration file:**

    Create a file named `ci.yml` in the `.github/workflows` directory.

    ```yaml
    # .github/workflows/ci.yml
    name: CI Pipeline
    on:
      push:
        branches:
          - main
      pull_request:
        branches:
          - main
    jobs:
      build:
        runs-on: ubuntu-latest

        steps:
        - name: Checkout code
          uses: actions/checkout@v2
        - name: Set up Node.js
          uses: actions/setup-node@v2
          with:
            node-version: '14'
        - name: Install dependencies
          run: npm install
        - name: Run tests
          run: npm test
        - name: Set up Docker Buildx
          uses: docker/setup-buildx-action@v1
        - name: Log in to Docker Hub
          uses: docker/login-action@v1
          with:
            username: ${{ secrets.DOCKER_USERNAME }}
            password: ${{ secrets.DOCKER_PASSWORD }}
        - name: Build and push Docker image
          uses: docker/build-push-action@v2
          with:
            push: true
            tags: mydockerhubuser/myapp:latest  
        - name: Configure AWS credentials
          uses: aws-actions/configure-aws-credentials@v1
          with:
            aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
            aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
            aws-session-token: ${{ secrets.AWS_SESSION_TOKEN }}
            aws-region: eu-north-1
    ```

### Add a Basic Test

First, let's add a simple test using a testing framework like Jest.

1. **Install Jest:**

    ```sh
    npm install --save-dev jest
    ```

2. **Update `package.json` to include the test script:**

    ```json
    {
      "name": "toye-devops-project",
      "version": "1.0.0",
      "description": "",
      "main": "app.js",
      "scripts": {
        "start": "node app.js",
        "test": "jest"
      },
      "keywords": [],
      "author": "",
      "license": "ISC",
      "dependencies": {
        "express": "^4.19.2"
      },
      "devDependencies": {
        "jest": "^27.0.0"
      }
    }
    ```

3. **Create a test file:**

    Create a new directory named `tests` and add a file named `app.test.js`:

    ```sh
    mkdir tests
    touch tests/app.test.js
    ```

    Add the following content to `tests/app.test.js`:

    ```javascript
    const request = require('supertest');
    const express = require('express');

    const app = express();
    app.get('/', (req, res) => {
      res.send('Hello, World!');
    });

    describe('GET /', () => {
      it('responds with Hello, World!', async () => {
        const response = await request(app).get('/');
        expect(response.text).toBe('Hello, World!');
        expect(response.statusCode).toBe(200);
      });
    });
    ```

4. **Install Supertest:**

    ```sh
    npm install --save-dev supertest
    ```

5. **Run the test locally to verify everything is set up correctly:**

    ```sh
    npm test
    ```
![image](https://github.com/user-attachments/assets/7827d28b-d964-4b43-8876-2901697beb6c)


### Configure Docker Hub Credentials in GitHub Secrets

To securely log in to Docker Hub, you need to store your Docker Hub credentials in GitHub Secrets.

1. **Go to your GitHub repository:**

    Navigate to `Settings > Secrets > New repository secret`.

2. **Add the following secrets:**

    - `AWS_ACCESS_KEY_ID`: Your AWS Access Key ID.
    - `AWS_SECRET_ACCESS_KEY`: Your AWS Secret Access Key.
    - `AWS_SESSION_TOKEN`: Your AWS Session Token.
    - `DOCKER_PASSWORD`: Your Docker Hub password.
    - `DOCKER_USERNAME`: Your Docker Hub username.

![image](https://github.com/user-attachments/assets/73d3e2e1-9dba-4556-bfa3-7c0f5f6861a7)


### Commit and Push the Changes

1. **Add the `.github` directory to git:**

    ```sh
    git add .github
    ```

2. **Commit the changes:**

    ```sh
    git commit -m "Add GitHub Actions CI workflow"
    ```

3. **Push the changes to the remote repository:**

    ```sh
    git push origin main
    ```
![image](https://github.com/user-attachments/assets/9475dce7-676b-47e9-86e1-f74da1509ff8)

[Previous: Step 4: Infrastructure as Code (IaC) with Terraform on AWS](https://github.com/OluwaTossin/TOYE-devops-project/wiki/Step-4:-Infrastructure-as-Code-(IaC)-with-Terraform-on-AWS) | [Next: Step 6: Continuous Deployment (CD) with AWS EKS](https://github.com/OluwaTossin/TOYE-devops-project/wiki/Step-6:-Continuous-Deployment-(CD)-with-AWS-EKS)
