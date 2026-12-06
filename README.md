# Namra Patel

DevOps and cloud engineer in Ahmedabad, India. I work with AWS, Terraform and Kubernetes. At Better Software, I troubleshot failed Kubernetes rollouts and integrated Trivy image scanning into GitHub Actions release pipelines.

## Selected projects

| Project | What to look at |
| --- | --- |
| [Multi-AZ AWS infrastructure with Terraform](https://github.com/Namra2511/AWS-MULTI-AZ-ARCHITECTURE-TERRAFORM) | An Application Load Balancer routes traffic to EC2 instances in private subnets across three Availability Zones. The [operations guide](https://github.com/Namra2511/AWS-MULTI-AZ-ARCHITECTURE-TERRAFORM/blob/main/docs/OPERATIONS.md) covers validation and the availability trade-off of sharing one NAT gateway. |
| [Kubernetes rollouts with Helm](https://github.com/Namra2511/kubernetes-helm-rollouts) | The [release checks](https://github.com/Namra2511/kubernetes-helm-rollouts/blob/main/tests/releases.sh) exercise a failed readiness probe, Helm rollback and blue-green Service switching. A separate check measures CPU-driven pod scaling on kind. |
| [Containerized Flask application](https://github.com/Namra2511/Flask-app) | The [Dockerfile](https://github.com/Namra2511/Flask-app/blob/main/Dockerfile) builds a non-root Gunicorn image. The [Kubernetes manifests](https://github.com/Namra2511/Flask-app/tree/main/k8s) define a two-replica deployment and a NodePort service. |
| [CloudPic image gallery](https://github.com/Namra2511/S3-CDN) | Follow an upload through the [Flask routes](https://github.com/Namra2511/S3-CDN/blob/main/app.py). Boto3 writes the image to S3, and the gallery builds CloudFront URLs from the object keys. |

**AWS certifications** · Solutions Architect – Associate · Cloud Practitioner

[Portfolio](https://namra-patel.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/patel-namra-100596230/)
