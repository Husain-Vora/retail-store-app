# Retail Store on Amazon EKS: Terraform and GitOps

A five-service e-commerce application deployed to Amazon EKS Auto Mode, with infrastructure managed by Terraform, delivery managed by Argo CD and public access through Cloudflare Tunnel.

> **Credits:** The application comes from [aws-containers/retail-store-sample-app](https://github.com/aws-containers/retail-store-sample-app). The GitOps project structure follows the [TrainWithShubham edition](https://github.com/LondheShubham153/retail-store-sample-app). My work was deploying, operating, adapting and troubleshooting it in my own AWS account.

## Screenshots

The store running on EKS and served through Cloudflare Tunnel, from browsing to a placed demo order.

| Home | Cart |
| --- | --- |
| ![Store home page](docs/images/01-home.png) | ![Shopping cart](docs/images/02-cart.png) |

| Checkout | Order confirmed |
| --- | --- |
| ![Checkout form](docs/images/03-checkout.png) | ![Order confirmation](docs/images/04-order-confirmed.png) |

## What this project demonstrates

| Area | What I did |
| --- | --- |
| Infrastructure as Code | Provisioned the VPC, EKS cluster, IAM roles and add-ons with Terraform |
| Kubernetes | Deployed and debugged five microservices using Helm charts on EKS Auto Mode |
| GitOps | Managed the services as Argo CD applications with automated sync, prune and self-heal |
| CI/CD | Used GitHub Actions to build images, push them to Amazon ECR and update Helm values |
| Networking | Published the store on my own domain with Cloudflare Tunnel |
| Troubleshooting | Resolved provider, region, access, chart download and rollout problems |

## Architecture

```mermaid
graph TD
    User[Browser] -->|HTTPS| CF[Cloudflare]
    CF <-->|Outbound tunnel| CFD[cloudflared pod]
    subgraph EKS[Amazon EKS Auto Mode]
        CFD --> UI
        UI --> Catalog
        UI --> Cart
        UI --> Checkout
        UI --> Orders
        Checkout --> Orders
    end
```

| Service | Technology | Role |
| --- | --- | --- |
| UI | Java, Spring Boot | Web storefront |
| Catalog | Go | Product catalog API |
| Cart | Java, Spring Boot | Shopping cart API |
| Orders | Java, Spring Boot | Order management API |
| Checkout | Node.js, NestJS | Checkout orchestration |

The application supports external data stores and messaging. This deployment runs the five application services without separate database pods.

## Tools

Terraform, Amazon EKS, Amazon ECR, Helm, Argo CD, GitHub Actions, Docker, cert-manager, ingress-nginx, Cloudflare Tunnel, AWS CLI and kubectl.

## Delivery workflow

```mermaid
graph LR
    A[Push code] --> B[GitHub Actions]
    B --> C[Build image]
    C --> D[Push to ECR]
    D --> E[Update Helm values]
    E --> F[Argo CD sync]
    F --> G[EKS rollout]
```

The `gitops` branch is used for this pipeline with private ECR images. The `main` branch is the simpler deployment path. The branch Argo CD tracks is set by `targetRevision` in `argocd/applications/`.

## Repository layout

```text
argocd/      Argo CD project and applications
src/         Service source code, Dockerfiles and Helm charts
terraform/   VPC, EKS, add-ons and Argo CD installation
```

## Deploy

You need the AWS CLI, Terraform, kubectl and an AWS account. These resources cost money while they run.

```sh
git clone https://github.com/Husain-Vora/retail-store-app.git
cd retail-store-app/terraform
terraform init
terraform apply -target=module.vpc -target=module.retail_app_eks
terraform apply
```

The default region is `ap-southeast-2`. Connect to the cluster with the command Terraform prints:

```sh
terraform output -raw configure_kubectl
kubectl get pods -n retail-store
```

## Access

Argo CD, at `http://localhost:8080` with the user `admin`:

```sh
kubectl -n argocd port-forward svc/argocd-server 8080:80
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

Storefront, at `http://localhost:8081`:

```sh
kubectl -n retail-store port-forward svc/retail-store-ui 8081:80
```

For a public address, I created a Cloudflare Tunnel, stored its token as a Kubernetes Secret, ran `cloudflared` as a Deployment and routed my hostname to `http://retail-store-ui.retail-store.svc.cluster.local:80`. The token is never committed to Git.

## Problems solved

| Problem | Cause | Resolution |
| --- | --- | --- |
| `Unsupported block type` in the Helm provider | Provider v2 and v3 use different syntax | Aligned the provider version with the configuration |
| `UnauthorizedOperation` during plan | Default region was `us-west-2` | Changed the default to `ap-southeast-2` |
| Helm chart download timeouts | Slow downloads from GitHub | Installed from locally downloaded chart archives |
| Load balancer stuck in `<pending>` | AWS account could not create load balancers | Used Cloudflare Tunnel |
| `502 Bad Gateway` after a branch change | UI pod was not ready, so the service had no endpoints | Rolled Argo CD back to `main` |

## Clean up

```sh
cd terraform
terraform destroy
```

Afterwards, check for leftover ECR repositories, EBS volumes and log groups.

## Possible improvements

- Store Terraform state remotely with locking.
- Use GitHub OIDC instead of long-lived AWS keys in CI.
- Replace the retired ingress-nginx controller.
- Add monitoring with Prometheus and Grafana.
- Pin the `cloudflared` image version and keep its manifest in Git.

## License

See [LICENSE](./LICENSE). Original copyright and attribution notices are retained.
