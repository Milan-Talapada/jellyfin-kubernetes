# Jellyfin Kubernetes Deployment

A complete and production-ready Kubernetes setup for deploying
**Jellyfin** --- a free and open-source media server that gives you full
control over your media streaming experience.

## 📋 Overview

This project includes Kubernetes manifests to deploy **Jellyfin** along
with persistent storage, networking, and ingress configuration.

## 🏗️ Architecture

### Components

-   **Deployment**\
    Runs the Jellyfin container using the latest image.

-   **PersistentVolumeClaims**

    -   `jellyfin-pvc-config`: **2Gi** --- Stores Jellyfin configuration
        and database files.
    -   `jellyfin-pvc-media`: **2Gi** --- Stores your media files
        (Movies, TV, Music, etc.).

-   **Service**

    -   Type: **ClusterIP**
    -   Port: **8096**

-   **Ingress**

    -   Routes external traffic to Jellyfin's UI through an **NGINX
        ingress controller**.

## 📁 File Structure

    jellyfin-kubernetes/
    ├── deployment.yaml    # Main Deployment and PVC definitions
    ├── service.yaml       # Service exposing Jellyfin internally
    ├── ingress.yaml       # Ingress for outside access
    └── README.md          # Documentation

## 🔧 Configuration

### Prerequisites

-   Kubernetes cluster **v1.19+**
-   `kubectl` configured with access to your cluster
-   Active **Ingress Controller** (recommended: NGINX)
-   A valid **StorageClass** for PVC provisioning
-   Domain name pointing to your ingress controller IP (for Ingress
    usage)

### How to Deploy
``` bash
kubectl create namespace jellyfin
```

``` bash
kubectl apply -f ./
```

### Access Jellyfin

-   Internal: `http://<cluster-ip>:8096`
-   External (via ingress): `http://your-domain-name`

> ⚠️ Remember to update the **host** field in `ingress.yaml` with your
> actual domain.

## 🔒 Security Considerations

-   **TLS/SSL**\
    Add a certificate (Let's Encrypt + cert-manager recommended) to
    secure your ingress.

-   **Network Policies**\
    Restrict pod communication to only what Jellyfin requires.

-   **Image Security**\
    Prefer fixed version tags instead of `latest` for predictable
    builds.

-   **Access Control**\
    Configure Jellyfin user authentication and admin password on first
    launch.

## 💾 Backup Recommendations

-   **Configuration Backup**\
    Periodically back up PVC: `jellyfin-pvc-config`

-   **Media Backup**\
    Store your media files in a reliable and redundant location.

-   **Kubernetes Resources**\
    Export manifests for version control:

    ``` bash
    kubectl get all -o yaml > backup.yaml
    ```

## 🗑️ Cleanup

To remove all resources:

``` bash
kubectl delete -f ./
```

## 📚 Useful Links

-   Jellyfin Documentation\
    https://jellyfin.org/docs/

-   Kubernetes Documentation\
    https://kubernetes.io/docs/

-   NGINX Ingress Controller\
    https://kubernetes.github.io/ingress-nginx/

-   Jellyfin Docker Guide\
    https://jellyfin.org/docs/general/administration/installing.html#docker

## 🤝 Contributing

Contributions, issues, and feature requests are welcome!\
Feel free to submit PRs or create issues.

## 📄 License

This deployment configuration is provided **as-is**.\
Jellyfin itself is licensed under **GPLv2**.
