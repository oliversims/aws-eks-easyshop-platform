<h1 align="center">EasyShop — Delivery Platform on AWS EKS</h1>

<p align="center">
  <img src="images/aws-main-logo-2025-orange-arrow-icon-1.png" alt="AWS" width="160" />
</p>

<p align="center">
  <img alt="Terraform" src="https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white">
  <img alt="Amazon EKS" src="https://img.shields.io/badge/Amazon_EKS-FF9900?logo=amazon-eks&logoColor=white">
  <img alt="Karpenter" src="https://img.shields.io/badge/Karpenter-FF9900?logo=kubernetes&logoColor=white">
  <img alt="Jenkins" src="https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white">
  <img alt="Docker Hub" src="https://img.shields.io/badge/Docker_Hub-2496ED?logo=docker&logoColor=white">
  <img alt="Argo CD" src="https://img.shields.io/badge/Argo_CD-EF7B4D?logo=argo&logoColor=white">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js_14-000000?logo=nextdotjs&logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white">
  <img alt="Prometheus" src="https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white">
  <img alt="Grafana" src="https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white">
  <img alt="Elasticsearch" src="https://img.shields.io/badge/Elasticsearch-005571?logo=elasticsearch&logoColor=white">
  <img alt="Kibana" src="https://img.shields.io/badge/Kibana-005571?logo=kibana&logoColor=white">
</p>

Delivery platform for a Next.js storefront on **Amazon EKS**: infrastructure in **Terraform**, images built by **Jenkins** and published to **Docker Hub**, rolled out by **Argo CD**, and observed with **Prometheus**, **Grafana**, **Alertmanager**, **Elasticsearch**, and **Kibana**.

This repository is the write-up and the screenshots from the validated run. Terraform, Kubernetes manifests, the Jenkins pipeline, and application source stay in a private repository.

> **Status:** Built and validated on AWS. All screenshots below were taken on the running platform. To control cost, the stack was removed after validation and is brought back up only when needed, so the endpoints below respond only while it is running.

<table width="100%">
  <tr>
    <td><strong>Cloud</strong></td>
    <td>AWS <code>us-east-1</code> · 3 availability zones</td>
  </tr>
  <tr>
    <td><strong>Compute</strong></td>
    <td>EKS <code>tws-eks-cluster</code> (Kubernetes 1.31) · managed node group (Spot <code>t3.medium</code>) + Karpenter (Spot)</td>
  </tr>
  <tr>
    <td><strong>IaC</strong></td>
    <td>Terraform · 9 stacks · remote state in S3</td>
  </tr>
  <tr>
    <td><strong>App</strong></td>
    <td>Next.js 14 · 3–5 replicas · MongoDB StatefulSet</td>
  </tr>
  <tr>
    <td><strong>Delivery</strong></td>
    <td>Jenkins → Docker Hub → Argo CD (auto-sync, prune, self-heal)</td>
  </tr>
  <tr>
    <td><strong>Data</strong></td>
    <td>Single-replica MongoDB on a 5Gi EBS volume · one-shot <code>db-migration</code> Job</td>
  </tr>
  <tr>
    <td><strong>Observability</strong></td>
    <td>Prometheus → Grafana · Alertmanager → Slack · Filebeat → Elasticsearch → Kibana</td>
  </tr>
</table>

| Service | Endpoint |
|---|---|
| Storefront | https://easyshop.simsoliver.com |
| Argo CD | https://argocd.simsoliver.com |
| Grafana | https://grafana.simsoliver.com |
| Kibana | https://kibana.simsoliver.com |
| Jenkins | EC2 port 8080, operator IP only |

## Contents

1. [Architecture](#architecture)
2. [Highlights](#highlights)
3. [Repository layout](#repository-layout)
4. [Delivery](#delivery)
5. [Cluster and availability](#cluster-and-availability)
6. [Application](#application)
7. [Observability](#observability)
8. [Security and networking](#security-and-networking)
9. [Operations](#operations)
10. [Author](#author)

---

## Architecture

Terraform builds the VPC, the private EKS cluster, Jenkins, and the bastion. Jenkins publishes images and commits their tags. Argo CD syncs the cluster from Git. Storefront traffic enters through a public application load balancer. Argo CD, Grafana, and Kibana share a second load balancer restricted to the operator IP.

![Platform architecture](images/easyshop-architecture-v20.png)

**Request path**

```text
Internet → easyshop-app-lb (HTTPS) → easyshop-service → pods → MongoDB
Operator → platform-admin-lb (operator IP) → Argo CD · Grafana · Kibana
```

| Service graph as deployed |
|:---:|
| ![Service graph](images/easyshop-service-graph-v6.png) |

---

## Highlights

- **IaC** — VPC, private EKS, Jenkins, bastion, ACM, and the cluster add-ons in Terraform
- **CI** — Jenkins shared library builds the storefront and migration images, scans with Trivy, pushes to Docker Hub, and commits the tag
- **GitOps** — Argo CD keeps the cluster in sync with Git; CI promotes images by committing the tag
- **Availability** — 3 Spot nodes across zones, topology spread, HPA from 3 to 5 replicas, Karpenter for extra Spot capacity
- **Observability** — Prometheus and Grafana for metrics, Alertmanager to Slack, Filebeat, Elasticsearch, and Kibana for logs
- **Security** — private API, operator-only admin load balancer, Secrets Manager, External Secrets, IRSA, and Pod Identity
- **Cost control** — Spot capacity, Karpenter, documented teardown and restore

---

## Repository layout

This public repository holds the report only:

```text
README.md           this write-up
images/             architecture diagram and live console captures
LICENSE             all rights reserved
```

Private source layout (not in this repository):

```text
src/                Next.js 14 storefront
public/             static assets
Dockerfile          storefront image
scripts/            database migration image
docker-compose.yml  local storefront
Jenkinsfile         CI pipeline
kubernetes/         GitOps manifests
argocd/             Argo CD application and topology-spread check
infrastructure/     Terraform: 9 stacks, modules, apply and destroy scripts
```

---

## Delivery

Jenkins builds both images, runs a Trivy filesystem scan, pushes them to Docker Hub, and commits the new tags. Argo CD applies that Git change to the cluster.

### Jenkins

Pipeline `easyshop-pipeline` runs on the Jenkins EC2. SSH and port 8080 are limited to the operator IP. Stages come from a Jenkins shared library. The unit-test stage is wired in; its shared-library step is still a placeholder.

| Jenkins login | Jenkins stage view |
|:---:|:---:|
| ![Jenkins login](images/jenkins-login.jpeg) | ![Jenkins stage view](images/jenkins-stage-view.png) |

### Docker Hub

Images are published as `simsoliver/easyshop-app` and `simsoliver/easyshop-migration`. Argo CD rolls out the tags that the pipeline commits.

| Docker | Docker Hub repositories |
|:---:|:---:|
| ![Docker](images/Docker-Symbol.png) | ![Docker Hub repositories](images/dockerhub-repositories.png) |

### Argo CD

An Argo CD Application watches the Kubernetes manifests on `master` of the private repository, with automated sync, prune, and self-heal.

| Argo CD login | Argo CD — easyshop app |
|:---:|:---:|
| ![Argo CD login](images/argocd-login.png) | ![Argo CD easyshop application](images/argocd-easyshop-app.png) |

---

## Cluster and availability

The cluster `tws-eks-cluster` keeps its API private. The managed node group is three Spot `t3.medium` nodes, one in each availability zone. EasyShop pods set `maxSkew: 1` on hostname and on zone, with `whenUnsatisfiable: DoNotSchedule`, so replicas stay balanced as they scale. Karpenter adds Spot nodes (`t3.medium`, `t3.large`, `t3a.medium`, `t3a.large`) when extra storefront pods stay pending.

| Nodes |
|:---:|
| ![EKS nodes](images/eks-nodes.png) |

| Pods | Cluster pods | Cluster pods, continued |
|:---:|:---:|:---:|
| ![EKS pods](images/eks-pods.png) | ![EKS pods list 1](images/eks-pods-list-1.png) | ![EKS pods list 2](images/eks-pods-list-2.png) |

| Topology spread |
|:---:|
| ![Topology spread check](images/topology-spread-check.png) |

---

## Application

The storefront is Next.js 14. The Deployment runs 3 replicas, and the HorizontalPodAutoscaler scales it between 3 and 5 at 70% average CPU. MongoDB is a single-replica StatefulSet on a 5Gi EBS volume. A one-shot `db-migration` Job seeds the database.

| Homepage | Catalog |
|:---:|:---:|
| ![EasyShop homepage](images/easyshop-homepage.png) | ![EasyShop catalog](images/easyshop-catalog.png) |

---

## Observability

| Signal | Tool | What it shows |
|---|---|---|
| **Metrics** | Prometheus → **Grafana** | CPU, memory, autoscaling, and node pressure for `easyshop` and `kube-system` |
| **Alerts** | **Alertmanager** → Slack `#devops-alerts` | Critical Prometheus alerts |
| **Logs** | Filebeat → **Elasticsearch** → **Kibana** | Application and pod stdout in the `easyshop` namespace |

Prometheus and Alertmanager stay inside the cluster. Grafana and Kibana are published on the operator load balancer. Distributed tracing is a follow-up.

### Metrics

| Grafana login |
|:---:|
| ![Grafana login](images/grafana-login.png) |

| Grafana — easyshop | Grafana — kube-system |
|:---:|:---:|
| ![Grafana easyshop](images/grafana-easyshop.png) | ![Grafana kube-system](images/grafana-kube-system.png) |

### Alerting

Alertmanager sends critical Prometheus alerts to the `#devops-alerts` Slack channel.

| Slack login | Slack alerts |
|:---:|:---:|
| ![Slack login](images/slack-login.png) | ![Slack alerts](images/slack-alerts.png) |

### Logs

| Kibana login | Kibana Discover — easyshop namespace |
|:---:|:---:|
| ![Kibana login](images/kibana-login.png) | ![Kibana Discover](images/kibana-discover-easyshop.png) |

---

## Security and networking

AWS console access for this project is an IAM user.

| AWS IAM login |
|:---:|
| ![AWS IAM login](images/aws-iam-login.png) |

- The EKS API endpoint is private. Clients are limited to the bastion security group. Kubernetes administration goes through that bastion.
- Public traffic enters through two ALBs, each with an ACM certificate. `easyshop-app-lb` serves the storefront. `platform-admin-lb` serves Argo CD, Grafana, and Kibana, and accepts the operator IP only. Jenkins SSH and port 8080 use the same operator restriction.
- The `easyshop` namespace uses a default-deny NetworkPolicy. Pods may reach MongoDB on port 27017, the load balancer may reach the storefront on port 3000, and DNS is allowed. HTTPS egress is allowed, and the instance-metadata address is blocked.
- A LimitRange and a ResourceQuota cap CPU, memory, and object counts in that namespace.
- Database and application secrets live in **Secrets Manager** and are synced by the **External Secrets Operator**.
- The ALB controller, ExternalDNS, External Secrets, and the EBS CSI driver use **IRSA**. Karpenter uses **EKS Pod Identity**.
- Jenkins runs a Trivy filesystem scan before the images are pushed.
- Secrets, tfvars, and Terraform state stay out of Git. State lives in the encrypted S3 backend.

---

## Operations

Bring-up, from a private checkout:

1. Create the Terraform state bucket once
2. Apply the platform from the workstation: VPC, EKS, Jenkins, bastion, DNS and certificates, secrets
3. From the bastion, apply the cluster add-ons through logging
4. Apply the Argo CD Application once; Argo CD syncs the storefront
5. Run the Jenkins pipeline so new image tags are committed and synced

Tear down in reverse: remove the cluster add-ons on the bastion first, then destroy the stacks on the workstation, then the state bucket.

For local development, the storefront also runs with Docker Compose.

---

## Author

**Olivier Sims** — DevOps Engineer · [github.com/oliversims](https://github.com/oliversims)

Designed, built, and operated end to end: infrastructure, pipelines, deployment, and monitoring on AWS.
