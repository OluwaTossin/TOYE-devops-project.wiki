
### Set Up an EKS Cluster using the AWS Management Console

1. **Open the EKS Console on AWS**

2. **Create a New Cluster:**
    - Click on **Create cluster**.
    - Configure the cluster name (e.g., `toye-cluster`), Kubernetes version, and role.
    - Configure the networking settings, including VPC, subnets, and security groups.
    - Review and create the cluster. Note that it may take several minutes for the cluster to be created.

![image](https://github.com/user-attachments/assets/9fd2405a-3659-4a4c-87c3-2355c3775092)


3. **Create a Node Group:**
    - After the EKS cluster is created, navigate to the **Node groups** section in the EKS console.
    - Click on **Add node group**.

![image](https://github.com/user-attachments/assets/e85e138f-76bc-40d4-8721-b40495707ecc)


4. **Verify Node Status:**
    Use `kubectl` to verify that the nodes are ready:

    ```sh
    kubectl get nodes
    ```

### Install `kubectl` and `eksctl` on Your Local Machine

1. **Install `kubectl`:**
    - `kubectl` is the Kubernetes command-line tool.
    - Download and install `kubectl`:

      ```sh
      curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
      chmod +x kubectl
      sudo mv kubectl /usr/local/bin/
      ```
![image](https://github.com/user-attachments/assets/5a73a19c-9807-4afc-b50d-b5aee14fbf11)


2. **Install `eksctl`:**
    - `eksctl` is a simple CLI tool for creating and managing EKS clusters.
    - Download and install `eksctl`:

      ```sh
      curl --silent --location "https://github.com/weaveworks/eksctl/releases/download/latest_release/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
      sudo mv /tmp/eksctl /usr/local/bin
      ```

3. **Verify the Installation:**

    ```sh
    kubectl version --client
    eksctl version
    ```
![image](https://github.com/user-attachments/assets/fa0b37b5-868f-49f6-8eb3-306e0b088905)

![image](https://github.com/user-attachments/assets/236d6878-625e-4795-acb7-ad11d8db3a1e)

### Create Kubernetes Manifests

1. **Create a Directory for Manifests:**
    - Create a directory to store your Kubernetes manifests:

      ```sh
      mkdir k8s-manifests
      cd k8s-manifests
      ```

2. **Create a Deployment Manifest:**
    - Create a file named `deployment.yaml`:

      ```sh
      touch deployment.yaml
      ```

    - Add the following content to `deployment.yaml`:

      ```yaml
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: toye-app
        labels:
          app: toye-app
      spec:
        replicas: 2
        selector:
          matchLabels:
            app: toye-app
        template:
          metadata:
            labels:
              app: toye-app
          spec:
            containers:
            - name: toye-app
              image: mydockerhubuser/myapp:latest
              ports:
              - containerPort: 3000
              env:
              - name: NODE_ENV
                value: "production"
      ```

3. **Create a Service Manifest:**
    - Create a file named `service.yaml`:

      ```sh
      touch service.yaml
      ```

    - Add the following content to `service.yaml`:

      ```yaml
      apiVersion: v1
      kind: Service
      metadata:
        name: toye-app-service
      spec:
        selector:
          app: toye-app
        ports:
          - protocol: TCP
            port: 80
            targetPort: 3000
        type: LoadBalancer
      ```

### Apply the Manifests to the EKS Cluster

1. **Configure `kubectl` to Use the EKS Cluster:**

    ```sh
    aws eks --region eu-north-1 update-kubeconfig --name toye-cluster
    ```

2. **Apply the Manifests:**

    ```sh
    kubectl apply -f deployment.yaml
    kubectl apply -f service.yaml
    ```

### Testing

1. **Verify Pods and Services:**
    - Check if the pods are running correctly:

      ```sh
      kubectl get pods
      ```

    - Check if the services are created and running:

      ```sh
      kubectl get services
      ```

    - Verify the Deployment:

      ```sh
      kubectl get deployments
      ```
![image](https://github.com/user-attachments/assets/1fcfaf9c-fac9-4788-a0a2-74c97e3c53b1)

![image](https://github.com/user-attachments/assets/b8fbe704-5287-412d-9364-a37ce687d9f1)

![image](https://github.com/user-attachments/assets/4ccc59a2-7fd0-43e1-9465-1c74eb40cd38)

### Update GitHub Actions Workflow

1. **Update the CI/CD Pipeline Configuration:**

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

        - name: Deploy to EKS
          env:
            KUBECONFIG: /github/home/.kube/config
          run: |
            aws eks --region eu-north-1 update-kubeconfig --name toye-cluster
            kubectl apply -f k8s-manifests/deployment.yaml
            kubectl apply -f k8s-manifests/service.yaml

            # Apply ingress if using
            # kubectl apply -f k8s-manifests/ingress.yaml
    ```

### Commit and Push the Changes

1. **Add the Kubernetes manifests and updated workflow file:**

    ```sh
    git add .github/workflows/ci.yml k8s-manifests/
    ```

2. **Commit the changes:**

    ```sh
    git commit -m "Add Kubernetes manifests and update CI/CD workflow for EKS deployment"
    ```

3. **Push the changes to the remote repository:**

    ```sh
    git push origin main
    ```
![image](https://github.com/user-attachments/assets/4f844285-f3c6-4750-a5e2-37d2c8752348)
![image](https://github.com/user-attachments/assets/c5de3e75-b41d-45f8-8dd9-7f272c3ba703)

[Previous: Step 5: Continuous Integration (CI) with GitHub Actions](https://github.com/OluwaTossin/TOYE-devops-project/wiki/Step-5:-Continuous-Integration-(CI)-with-GitHub-Actions) | [Next: Step 7: Monitoring and Logging with Prometheus and Grafana](https://github.com/OluwaTossin/TOYE-devops-project/wiki/Step-7:-Monitoring-and-Logging-with-Prometheus-and-Grafana)
