# Unreal Engine 5 Pixel Streaming Deployment

This repository contains the infrastructure configuration for deploying an Unreal Engine 5 Pixel Streaming application (`Stream_Test`) using Docker and Kubernetes. It leverages the official Epic Games Pixel Streaming infrastructure.

## Architecture Overview

The deployment consists of a custom Docker container based on the official Epic Games runtime, running the packaged Linux build of the UE5 project. The application is orchestrated via a Kubernetes Deployment (`ue5-deploy.yaml`) configured to utilize GPU pass-through for rendering.

## Prerequisites

- **Unreal Engine 5 Project:** A fully packaged Linux build of the `Stream_Test` project.
- **Docker:** Installed and running.
- **Kubernetes:** A running cluster (e.g., Minikube).
- **NVIDIA GPU:** The deployment is configured to bind an NVIDIA GPU to the pod for rendering.
- **NVIDIA Container Toolkit:** Required for GPU pass-through in Docker and Kubernetes.

## Directory Structure

Ensure your packaged Linux build is placed in the root directory before building the Docker image:

```
Stream_Test/
├── Dockerfile
├── ue5-deploy.yaml
└── Linux/             # Your packaged UE5 Linux build goes here
```

## 1. Docker Configuration

The `Dockerfile` handles the containerization of the UE5 application:
- Pulls the official Epic Games Pixel Streaming Runtime (`ghcr.io/epicgames/unreal-engine:runtime-pixel-streaming`).
- Copies the packaged `Linux` folder into the container.
- Exposes the necessary signaling and WebRTC ports.
- Sets the entrypoint to launch the game with off-screen rendering and Pixel Streaming flags.

### Building the Image

To build the Docker image locally for Minikube/Kubernetes:

```bash
docker build -t stream-test-app:latest .
```
*(Note: If using Minikube, make sure you build the image inside the Minikube Docker environment, e.g., using `eval $(minikube docker-env)`).*

## 2. Kubernetes Deployment

The `ue5-deploy.yaml` defines the Kubernetes Deployment for the application.

### Key Configurations:
- **Image Pull Policy:** Set to `Never` to ensure Kubernetes uses the locally built `stream-test-app:latest` image.
- **GPU Binding:** Requests `nvidia.com/gpu: 1` to officially bind the GPU (e.g., RTX 4070 Ti) to the Pod.
- **Vulkan API:** Unlocks the Vulkan API using the `NVIDIA_DRIVER_CAPABILITIES` environment variable set to `"all"`.
- **Pixel Streaming Arguments:** Sets up streaming for the host environment (`host.minikube.internal`).

### Deploying to Kubernetes

Apply the deployment configuration to your cluster:

```bash
kubectl apply -f ue5-deploy.yaml
```

## Exposed Ports

The following ports need to be accessible for Pixel Streaming to function correctly:

- **8888** - Pixel Streaming Signaling server.
- **19302 (UDP)** - WebRTC data channel.
- **19303 (UDP)** - WebRTC data channel.

## Troubleshooting

- **Image Pull Errors:** Double-check that your image name matches `stream-test-app:latest` and that it exists in the node's local Docker registry.
- **Vulkan / GPU Errors:** Ensure the NVIDIA Container Toolkit is correctly installed and configured on your host and Kubernetes nodes.
