Below is the **complete, copy-paste-ready&#x20;**`README.md` for your K3d + Grafana Alloy + Loki + Grafana project.

It includes the project overview, architecture, prerequisites, installation commands, configuration, verification, troubleshooting, screenshots and learning outcomes.

In your Codespace terminal, run:

````
cat <<'EOF' > README.md
# Kubernetes Centralized Logging using K3d, Grafana Alloy, Loki and Grafana

## 1. Project Overview

This project demonstrates the implementation of a centralized Kubernetes logging solution using K3d, Grafana Alloy, Grafana Loki and Grafana.

The objective is to create a lightweight Kubernetes cluster, deploy the logging components using Helm, collect container logs from Kubernetes pods, forward logs to Loki and visualize them using Grafana.

The entire environment is configured and deployed using GitHub Codespaces.

## 2. Project Objectives

- Create a Kubernetes cluster using K3d.
- Deploy Grafana Alloy using Helm.
- Configure Alloy to discover Kubernetes pods and collect container logs.
- Deploy Grafana Loki for centralized log aggregation and storage.
- Deploy Grafana and configure Loki as a data source.
- Generate application logs using a test deployment.
- Query and explore Kubernetes logs using LogQL.
- Understand the complete Kubernetes logging pipeline.

## 3. Architecture

```text
                 GitHub Codespaces
                         |
                         |
                  K3d Kubernetes
                   ai-devops-lab
                         |
          +--------------+--------------+
          |                             |
          |                             |
    Application Pods              Monitoring Namespace
          |                             |
    +-------------+              +-------------+
    | Log         |              |   Grafana   |
    | Generator   |              | Visualization
    +------+------+              +------+------+
           |                            |
           |                            |
           v                            ^
    +-------------+                     |
    |   Grafana   |                     |
    |    Alloy    |                     |
    | Log Collector|                    |
    +------+------+                     |
           |                            |
           v                            |
    +-------------+                     |
    |    Loki     |---------------------+
    | Log Storage |
    +-------------+
````

### **Log Flow**

1. Applications run as pods inside Kubernetes.
2. Grafana Alloy discovers Kubernetes pods.
3. Alloy collects container logs.
4. Alloy forwards logs to Loki using its HTTP push API.
5. Loki stores and indexes the log streams.
6. Grafana queries Loki using LogQL.
7. Users explore and visualize logs through Grafana.

## **4. Technologies Used**

| Technology        | Purpose                           |
| ----------------- | --------------------------------- |
| K3d               | Lightweight Kubernetes cluster    |
| Kubernetes        | Container orchestration           |
| Helm              | Kubernetes application deployment |
| Grafana Alloy     | Log collection and forwarding     |
| Grafana Loki      | Centralized log aggregation       |
| Grafana           | Log visualization and exploration |
| BusyBox           | Test log-generating application   |
| GitHub Codespaces | Cloud development environment     |
| GitHub            | Source code management            |

## **5. Project Structure**

```
k3d-alloy-loki-grafana-setup-lab/
|
|-- configs/
|   |-- alloy-values.yaml
|   |-- loki-values.yaml
|   |-- grafana-values.yaml
|
|-- screenshots/
|
|-- README.md
|
|-- .gitignore
```

## **6. Prerequisites**

The following tools are required:

- GitHub account
- GitHub Codespaces
- Docker
- K3d
- kubectl
- Helm

Verify installed tools:

```
docker version
k3d version
kubectl version --client
helm version
```

## **7. Create the K3d Kubernetes Cluster**

Create a cluster named `ai-devops-lab` with one server node and no agent nodes.

Traefik is disabled to keep the lab environment lightweight.

```
k3d cluster create ai-devops-lab \
  --servers 1 \
  --agents 0 \
  --k3s-arg "--disable=traefik@server:0"
```

Verify the cluster:

```
kubectl cluster-info
kubectl get nodes
kubectl get pods -n kube-system
```

Expected result:

- Kubernetes control-plane node should be Ready.
- Core Kubernetes system pods should be running.

## **8. Create the Monitoring Namespace**

Create a dedicated namespace for monitoring components.

```
kubectl create namespace monitoring
```

Verify:

```
kubectl get namespaces
```

## **9. Configure Helm Repositories**

Add the Grafana Helm repository:

```
helm repo add grafana https://grafana.github.io/helm-charts
```

Add the Grafana Community Helm repository:

```
helm repo add grafana-community https://grafana-community.github.io/helm-charts
```

Update Helm repositories:

```
helm repo update
```

Verify:

```
helm repo list
```

## **10. Deploy Grafana Alloy**

Grafana Alloy is responsible for discovering Kubernetes pods, collecting their container logs and forwarding them to Loki.

Configuration file:

```
configs/alloy-values.yaml
```

Install Alloy using Helm:

```
helm upgrade --install alloy grafana/alloy \
  --namespace monitoring \
  -f configs/alloy-values.yaml
```

Verify the deployment:

```
kubectl get pods -n monitoring
kubectl get deployment alloy -n monitoring
```

Check Alloy logs:

```
kubectl logs deployment/alloy \
  -n monitoring \
  --all-containers=true
```

Verify the active configuration:

```
kubectl get configmap alloy -n monitoring -o yaml
```

## **11. Deploy Loki**

Grafana Loki is used as the centralized log aggregation and storage system.

For this lightweight lab, Loki is deployed in SingleBinary mode with filesystem storage.

Configuration file:

```
configs/loki-values.yaml
```

Install Loki:

```
helm upgrade --install loki grafana-community/loki \
  --namespace monitoring \
  -f configs/loki-values.yaml
```

Verify Loki:

```
kubectl get pods -n monitoring
kubectl get svc -n monitoring
kubectl get statefulset -n monitoring
```

Check Loki logs:

```
kubectl logs statefulset/loki -n monitoring
```

### **Check Loki Readiness**

Forward Loki's service to local port 3100:

```
kubectl port-forward \
  -n monitoring \
  svc/loki 3100:3100
```

Open another terminal and execute:

```
curl -i http://localhost:3100/ready
```

Expected response:

```
HTTP/1.1 200 OK

ready
```

## **12. Deploy Grafana**

Grafana provides the user interface for exploring and visualizing logs stored in Loki.

Configuration file:

```
configs/grafana-values.yaml
```

Install Grafana:

```
helm upgrade --install grafana grafana/grafana \
  --namespace monitoring \
  -f configs/grafana-values.yaml
```

Verify:

```
kubectl get pods -n monitoring
kubectl get svc grafana -n monitoring
```

### **Access Grafana**

Forward Grafana's service to local port 3000:

```
kubectl port-forward \
  -n monitoring \
  svc/grafana 3000:80
```

Open Grafana:

```
http://localhost:3000
```

Default username:

```
admin
```

Retrieve the generated admin password:

```
kubectl get secret grafana \
  -n monitoring \
  -o jsonpath="{.data.admin-password}" | base64 --decode

echo
```

### **Configure Loki as a Data Source**

The Grafana Helm values configure Loki as a data source.

Loki service URL:

```
http://loki.monitoring.svc.cluster.local:3100
```

To verify the configuration:

1. Open Grafana.
2. Navigate to Connections.
3. Open Data Sources.
4. Select Loki.
5. Verify the URL.
6. Click Save & Test.

## **13. Generate Test Application Logs**

Deploy a BusyBox application in the default namespace.

The application continuously generates test logs every five seconds.

```
kubectl create deployment log-generator \
  --image=busybox \
  -- sh -c 'while true; do echo "K3D ALLOY LOKI TEST LOG $(date)"; sleep 5; done'
```

Verify the deployment:

```
kubectl get deployments -n default
kubectl get pods -n default
```

Check application logs:

```
kubectl logs deployment/log-generator \
  -n default \
  --tail=10
```

Expected output:

```
K3D ALLOY LOKI TEST LOG
K3D ALLOY LOKI TEST LOG
K3D ALLOY LOKI TEST LOG
```

## **14. Verify Log Collection and Ingestion**

### **Check Loki Labels**

```
curl -s http://localhost:3100/loki/api/v1/labels
```

### **Query Logs from Loki API**

The following command retrieves recent log streams from Loki:

```
curl -G -s "http://localhost:3100/loki/api/v1/query_range" \
  --data-urlencode 'query={job=~".+"}' \
  --data-urlencode "start=$(date -u -d '15 minutes ago' +%s%N)" \
  --data-urlencode "end=$(date -u +%s%N)" \
  --data-urlencode 'limit=20'
```
<img width="1917" height="1078" alt="Screenshot 2026-12-04 102347" src="https://github.com/user-attachments/assets/1290cec2-9158-4a10-ac23-8f36c4822b8b" />


Expected test log message:

```
K3D ALLOY LOKI TEST LOG
```
<img width="1917" height="1078" alt="Screenshot 2026-12-04 102347" src="https://github.com/user-attachments/assets/4c1e9efa-dbab-4960-ba7d-d7a92886f96c" />

### **Log Ingestion Verification**

The test application's log stream was successfully observed in Loki through its query API.

Example stream labels:

```
instance="default/log-generator-7744d6b4d-hlpj8:busybox"
job="loki.source.kubernetes.pods"
service_name="loki.source.kubernetes.pods"
```

This confirms that Alloy is collecting and forwarding Kubernetes container logs to Loki.

## **15. Explore Logs Using Grafana and LogQL**

Open Grafana:

```
http://localhost:3000
```

Navigate to:

```
Explore → Loki
```

Select the required time range and execute LogQL queries.

### **Query 1: All logs collected by Alloy**

```
{job="loki.source.kubernetes.pods"}
```

### **Query 2: Logs from the test application**

```
{instance="default/log-generator-7744d6b4d-hlpj8:busybox"}
```

### **Query 3: Logs from the monitoring namespace**

```
{namespace="monitoring"}
```

Note: The third query requires Alloy to attach the Kubernetes namespace metadata as a Loki label. This label configuration is a separate verification item in this lab.

## **16. Troubleshooting Commands**

### **Check Kubernetes Nodes**

```
kubectl get nodes -o wide
```

### **Check Monitoring Pods**

```
kubectl get pods -n monitoring -o wide
```

### **Check Services and Endpoints**

```
kubectl get svc -n monitoring
kubectl get endpoints -n monitoring
```

### **Check Alloy Logs**

```
kubectl logs deployment/alloy \
  -n monitoring \
  --all-containers=true \
  --tail=50
```

### **Check Loki Logs**

```
kubectl logs statefulset/loki -n monitoring
```

### **Check Grafana Logs**

```
kubectl logs deployment/grafana -n monitoring
```

### **Check Kubernetes Events**

```
kubectl get events \
  -n monitoring \
  --sort-by=.lastTimestamp
```

### **Check Helm Releases**

```
helm list -n monitoring
```

### **Check Port Forwarding Processes**

```
ps aux | grep '[k]ubectl port-forward'
```

## **17. Screenshots**

Screenshots of the implementation will be maintained in the `screenshots/` directory.

Recommended screenshots:

| Screenshot                | Description                             |
| ------------------------- | --------------------------------------- |
| 01-k3d-cluster.png        | K3d cluster and Kubernetes nodes        |
| 02-monitoring-pods.png    | Running Alloy, Loki and Grafana pods    |
| 03-alloy-deployment.png   | Alloy deployment and configuration      |
| 04-loki-deployment.png    | Loki deployment and service             |
| 05-grafana-datasource.png | Loki data source configuration          |
| 06-grafana-explore.png    | Grafana Explore showing Kubernetes logs |

## **18. Learning Outcomes**

This project provides practical experience with:

- Kubernetes cluster creation using K3d.
- Helm chart installation and configuration.
- Kubernetes pod discovery using Grafana Alloy.
- Container log collection and forwarding.
- Centralized log aggregation using Loki.
- Grafana data source configuration.
- LogQL queries and log exploration.
- Kubernetes service discovery and internal DNS.
- Troubleshooting log collection and ingestion issues.
- Managing project configuration using Git and GitHub.

## **19. Future Improvements**

The following improvements can be implemented:

- Configure consistent Kubernetes namespace, pod and container labels.
- Create custom Grafana dashboards.
- Build application-specific LogQL queries.
- Configure Loki retention and persistent storage.
- Implement log-based alerting.
- Deploy additional test applications and compare their log streams.
- Add monitoring and alerting for the Kubernetes infrastructure.

## **20. Repository**

Source code and configuration files:

[https://github.com/saiprasad1916/k3d-alloy-loki-grafana-setup-lab](https://github.com/saiprasad1916/k3d-alloy-loki-grafana-setup-lab?utm_source=chatgpt.com)

**Project Name:** Kubernetes Centralized Logging using K3d, Grafana Alloy, Loki and Grafana

**Environment:** GitHub Codespaces

**Deployment Method:** Helm

**Kubernetes Distribution:** K3d\
EOF

````

## Step 2: Verify the file

```bash
wc -l README.md
````

```
head -20 README.md
```

## **Step 3: Preview the README**

In VS Code/Codespaces:

1. Open `README.md` in the Explorer.
2. Press `Ctrl + Shift + V`.
3. Review the rendered Markdown preview.

## **Step 4: Commit and push**

```
git add README.md
git commit -m "Add complete project README documentation"
git push origin main
```

Your README is now ready to serve as the main documentation for your trainer's project review.

**Important:** The README accurately distinguishes between verified log ingestion and the still-pending `{namespace="monitoring"}` label verification.
