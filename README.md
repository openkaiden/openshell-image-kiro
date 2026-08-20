# OpenShell image for Kiro

An OCI sandbox image containing [Kiro](https://kiro.dev), built on the OpenShell community base image.

## Build

```sh
podman build --file Containerfile --tag openshell-image-kiro .
```

The image is built for `linux/amd64` and `linux/arm64`. Published releases are available from `ghcr.io/openkaiden/openshell-image-kiro`.
