### Steps to achieve this:

#### Security:

**1. Configure SSL/TLS using AWS Certificate Manager:**

1. **Open AWS Certificate Manager (ACM):**
   - Log in to the AWS Management Console.
   - Navigate to the ACM service.

2. **Request a Public Certificate:**
   - Click on "Create a private CA".
   
   
![image](https://github.com/user-attachments/assets/d1d36440-f6b0-4dad-8588-bf767ba84af0)


3. **Configure the Certificate Authority (CA):**
   - **Mode options:** Select "General-purpose".
   - **CA type options:** Select "Root" to establish a new CA hierarchy.

  
![image](https://github.com/user-attachments/assets/45a7aee8-c72e-4d02-88eb-236274a74d8e)


4. **Input Distinguished Name Options:**
   - **Organization (O):** Enter your company name.
   - **Organization unit (OU):** Enter the department (e.g., IT, HR).
   - **Country name (C):** Select your country.
   - **Locality name:** Enter your city.
   - **Common name (CN):** Enter the name of the CA (e.g., Example CA 1).

5. **Select Key Algorithm Options:**
   - Choose `RSA 2048`.

6. **Configure Certificate Revocation Options:**
   - Optionally, you can enable CRL distribution or OCSP.

7. **Add Tags:**
   - Add any relevant tags for your CA.

8. **Set Permissions and Create the CA:**
   - Check the box to authorize ACM to renew certificates.
   - Acknowledge the pricing and click "Create CA".


**2. Implement IAM Roles and Policies for Least Privilege:**

1. **Create a Custom IAM Policy:**
   - Navigate to the IAM service in the AWS Management Console.
   - Click on "Policies" and then "Create policy".
   - Define the policy with the necessary permissions. The below policy is to allow only S3 read access:

     ```json
     {
       "Version": "2012-10-17",
       "Statement": [
         {
           "Effect": "Allow",
           "Action": [
             "s3:GetObject",
             "s3:ListBucket"
           ],
           "Resource": [
             "arn:aws:s3:::your-bucket-name",
             "arn:aws:s3:::your-bucket-name/*"
           ]
         }
       ]
     }
     ```

   - Click "Review policy", give it a name, and create the policy.

2. **Create a Custom IAM Role:**
   - Navigate to "Roles" and click "Create role".
   - Select "AWS service" and then "EC2" as the trusted entity.
   - Click "Next: Permissions".
   - Attach the custom policy you created earlier.
   - Click "Next: Tags" to add any tags if needed, then "Next: Review".
   - Give the role a name (e.g., `EC2S3ReadOnlyRole`) and create the role.

3. **Attach the IAM Role to Your EC2 Instances:**
   - Navigate to the EC2 service.
   - Select the instance you want to attach the role to.
   - Click "Actions" -> "Security" -> "Modify IAM role".
   - Select the role you created and click "Update IAM role".

# #### Then for Scalability:

**1. Configure Auto-Scaling for the EKS Cluster Using Horizontal Pod Autoscaler (HPA):**

1. **Install Metrics Server:**
   - Metrics Server is required for HPA to fetch metrics.
   - Deploy Metrics Server using Helm:

     ```sh
     helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
     helm repo update
     helm install metrics-server metrics-server/metrics-server
     ```

2. **Create an HPA Resource:**
   - Create a file named `hpa.yaml`:

     ```yaml
     apiVersion: autoscaling/v2beta2
     kind: HorizontalPodAutoscaler
     metadata:
       name: toye-app-hpa
       namespace: default
     spec:
       scaleTargetRef:
         apiVersion: apps/v1
         kind: Deployment
         name: toye-app
       minReplicas: 1
       maxReplicas: 10
       metrics:
       - type: Resource
         resource:
           name: cpu
           target:
             type: Utilization
             averageUtilization: 50
     ```

   - Apply the HPA resource:

     ```sh
     kubectl apply -f hpa.yaml
     ```

**2. Configure Cluster Autoscaler for EKS:**

1. **Create a Policy for the Cluster Autoscaler:**
   - Create an IAM policy with the necessary permissions for the Cluster Autoscaler.
   - Navigate to IAM -> Policies -> Create policy.
   - Use the following JSON:

     ```json
     {
       "Version": "2012-10-17",
       "Statement": [
         {
           "Effect": "Allow",
           "Action": [
             "autoscaling:DescribeAutoScalingGroups",
             "autoscaling:DescribeAutoScalingInstances",
             "autoscaling:DescribeLaunchConfigurations",
             "autoscaling:DescribeTags",
             "autoscaling:SetDesiredCapacity",
             "autoscaling:TerminateInstanceInAutoScalingGroup",
             "ec2:DescribeLaunchTemplateVersions"
           ],
           "Resource": "*"
         }
       ]
     }
     ```

   - Click "Review policy", name it `EKSClusterAutoscalerPolicy`, and create the policy.

2. **Create a Role for the Cluster Autoscaler:**
   - Create a new IAM role for EKS and attach the policy created above.
   - Go to IAM -> Roles -> Create role.
   - Select "EKS" as the trusted entity.
   - Attach the `EKSClusterAutoscalerPolicy` policy.
   - Name the role `EKSClusterAutoscalerRole` and create it.

3. **Deploy the Cluster Autoscaler:**
   - Download the Cluster Autoscaler manifest:

     ```sh
     kubectl apply -f https://raw.githubusercontent.com/kubernetes/autoscaler/master/cluster-autoscaler/cloudprovider/aws/examples/cluster-autoscaler-one-asg.yaml
     ```

   - Edit the deployment to add your cluster name and AWS region:

     ```sh
     kubectl edit deployment cluster-autoscaler -n kube-system
     ```

     - Add the following args under `spec.containers.args`:

       ```yaml
       - --cluster-name=<your-cluster-name>
       - --aws-region=<your-region>
       ```

   - Annotate the Cluster Autoscaler deployment:

     ```sh
     kubectl annotate deployment cluster-autoscaler \
       -n kube-system \
       cluster-autoscaler.kubernetes.io/safe-to-evict="false"
     ```

   - Update the image version:

     ```sh
     kubectl set image deployment cluster-autoscaler \
       -n kube-system \
       cluster-autoscaler=k8s.gcr.io/autoscaler/cluster-autoscaler:v1.21.0
     ```
[Previous: Step 7: Monitoring and Logging with Prometheus and Grafana](https://github.com/OluwaTossin/TOYE-devops-project/wiki/Step-7:-Monitoring-and-Logging-with-Prometheus-and-Grafana) | [Next: Home](https://github.com/OluwaTossin/TOYE-devops-project/wiki)
