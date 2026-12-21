# PCOM-DS-Pushgateway-Ubuntu

NNP Data Store (DS) component. Pinned upstream image `prom/pushgateway:v1.11.3` republished under the NNP namespace.

Published to Docker Hub and GitHub Container Registry on every push to `main`:

```
docker.io/nubonativesolution/pcom-ds-pushgateway-ubuntu:v1.11.3-v1
docker.io/nubonativesolution/pcom-ds-pushgateway-ubuntu:latest
```

Architecture: `linux/amd64`. CI/CD via the shared [PCOM-CICD](https://github.com/NNP-Platform-Components-PCOM/PCOM-CICD) reusable pipeline.

## Download

The image is available from two registries.

**Docker Hub**

```bash
docker pull docker.io/nubonativesolution/pcom-ds-pushgateway-ubuntu:v1.11.3-v1
docker pull docker.io/nubonativesolution/pcom-ds-pushgateway-ubuntu:latest
```

**GitHub Container Registry**

```bash
docker pull ghcr.io/nnp-platform-components-pcom/pcom-ds-pushgateway-ubuntu:v1.11.3-v1
docker pull ghcr.io/nnp-platform-components-pcom/pcom-ds-pushgateway-ubuntu:latest
```

## License
Packaging files are Apache-2.0 (see `LICENSE`); the upstream image keeps its own license.
