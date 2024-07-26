### 1. Set Up Prometheus and Grafana on the EKS Cluster

**1. **Install Helm:****

    
    curl https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3 | bash
    

2. **Add the Prometheus and Grafana Helm repositories:**

    ```sh
    helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
    helm repo add grafana https://grafana.github.io/helm-charts
    helm repo update
    ```
![image](https://github.com/user-attachments/assets/9b6808fb-4887-43a6-b217-cfbd6b7abfcb)

3. **Create a namespace for Prometheus and Grafana:**

    ```sh
    kubectl create namespace monitoring
    ```

4. **Install Prometheus using Helm:**

    ```sh
    helm install prometheus prometheus-community/prometheus -n monitoring
    ```
![image](https://github.com/user-attachments/assets/4065ac1f-6039-46c2-8652-0128ced10b1f)

5. **Install Grafana using Helm:**

    ```sh
    helm install grafana grafana/grafana -n monitoring
    ```
![image](https://github.com/user-attachments/assets/26a31983-5f5d-4c01-bf00-a362d89e4063)

### 2. Create Prometheus and Grafana Configurations

**Prometheus Configuration:** Prometheus should come with default configurations that are generally sufficient for basic monitoring. Customize as needed.

**Grafana Configuration:**

1. **Retrieve the admin password for Grafana:**

    ```sh
    kubectl get secret --namespace monitoring grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
    ```

2. **Port forward Grafana to access it:**

    ```sh
    kubectl port-forward --namespace monitoring svc/grafana 3000:80
    ```
![image](https://github.com/user-attachments/assets/f047e1ae-4583-44aa-bd50-0cf62f4fbe4d)

3. **Access Grafana via http://localhost:3000 and log in using the admin username and the retrieved password.**

4. **Add Prometheus as a data source in Grafana.**
![image](https://github.com/user-attachments/assets/6a66d943-7155-42e2-9f12-8ab4744e406a)

![image](https://github.com/user-attachments/assets/7fe9e1e0-c651-4b2e-aba8-656f296109bc)
![image](https://github.com/user-attachments/assets/2a6b8d01-03fd-4f5b-8404-d16f52b53c09)
![image](https://github.com/user-attachments/assets/a96940a4-762e-4af2-8d3a-9dcf3ff8821b)


### Set Up ELK Stack on EKS using AWS CloudShell

#### 1. Open AWS CloudShell

#### 2. Configure AWS CLI and kubectl

Ensure kubectl is installed and configured to interact with your EKS cluster:

```
aws eks --region <your-region> update-kubeconfig --name <your-cluster-name>

```
**3. Deploy Elasticsearch**
Create and apply the manifest for Elasticsearch:

Create a file named elasticsearch-deployment.yaml:

```sh
cat <<EOF > elasticsearch-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: elasticsearch
  labels:
    app: elasticsearch
spec:
  replicas: 1
  selector:
    matchLabels:
      app: elasticsearch
  template:
    metadata:
      labels:
        app: elasticsearch
    spec:
      containers:
      - name: elasticsearch
        image: docker.elastic.co/elasticsearch/elasticsearch:7.17.9
        env:
        - name: discovery.type
          value: "single-node"
        ports:
        - containerPort: 9200
          name: http
        - containerPort: 9300
          name: transport
---
apiVersion: v1
kind: Service
metadata:
  name: elasticsearch
spec:
  ports:
  - port: 9200
    targetPort: 9200
  selector:
    app: elasticsearch
EOF

```

Apply the manifest:
```
kubectl apply -f elasticsearch-deployment.yaml
```

**4. Deploy Logstash**
Create and apply the manifest for Logstash:

Create a file named logstash-deployment.yaml:

```sh
cat <<EOF > logstash-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: logstash
  labels:
    app: logstash
spec:
  replicas: 1
  selector:
    matchLabels:
      app: logstash
  template:
    metadata:
      labels:
        app: logstash
    spec:
      containers:
      - name: logstash
        image: docker.elastic.co/logstash/logstash:7.17.9
        ports:
        - containerPort: 5044
          name: beats
        - containerPort: 9600
          name: monitoring
        volumeMounts:
        - name: config-volume
          mountPath: /usr/share/logstash/pipeline/logstash.conf
          subPath: logstash.conf
  volumes:
  - name: config-volume
    configMap:
      name: logstash-config
---
apiVersion: v1
kind: Service
metadata:
  name: logstash
spec:
  ports:
  - port: 5044
    targetPort: 5044
  selector:
    app: logstash
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: logstash-config
data:
  logstash.conf: |
    input {
      beats {
        port => 5044
      }
    }
    output {
      elasticsearch {
        hosts => ["http://elasticsearch:9200"]
      }
    }
EOF

```

Apply the manifest:

```
kubectl apply -f logstash-deployment.yaml
```

**5. Deploy Kibana**
Create and apply the manifest for Kibana:

Create a file named kibana-deployment.yaml:
```sh
cat <<EOF > kibana-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: kibana
  labels:
    app: kibana
spec:
  replicas: 1
  selector:
    matchLabels:
      app: kibana
  template:
    metadata:
      labels:
        app: kibana
    spec:
      containers:
      - name: kibana
        image: docker.elastic.co/kibana/kibana:7.17.9
        env:
        - name: ELASTICSEARCH_HOSTS
          value: "http://elasticsearch:9200"
        ports:
        - containerPort: 5601
          name: http
---
apiVersion: v1
kind: Service
metadata:
  name: kibana
spec:
  ports:
  - port: 5601
    targetPort: 5601
  selector:
    app: kibana
EOF
```
2. Apply the manifest:
```
kubectl apply -f kibana-deployment.yaml
```

**6. Link ELK Stack to Grafana**
Open Grafana in your browser.
Go to Configuration > Data Sources.
Click Add data source.
Select Elasticsearch.
![image](https://github.com/user-attachments/assets/b15c165e-f517-4525-b584-dc9df11aad77)

Fill in the required fields:
URL: http://elasticsearch:9200
Index name: _all
Click Save & Test.
![image](https://github.com/user-attachments/assets/2d3cc35d-de38-4baf-b4e6-23658c95747e)


**7. Create Dashboards and Alerts in Grafana**
Create new dashboards in Grafana using the Elasticsearch data source.
Set up alerts based on your key metrics.
![image](https://github.com/user-attachments/assets/9c0111c3-f20d-4672-94f2-54ea9532e112)
![image](https://github.com/user-attachments/assets/a223f10f-fc43-4752-96c4-5d2ff3a7f9b3)
![image](https://github.com/user-attachments/assets/e6d19a56-8d56-41b2-9c5a-cce6df2614a8)

[Previous: Step 6: Continuous Deployment (CD) with AWS EKS](https://github.com/OluwaTossin/TOYE-devops-project/wiki/Step-6:-Continuous-Deployment-(CD)-with-AWS-EKS) | [Next: Step 8: Bonus Tasks (Security and Scalability)](https://github.com/OluwaTossin/TOYE-devops-project/wiki/Step-8:-Bonus-Tasks-(Security-and-Scalability))
