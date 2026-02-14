# k8s Project

This project was developed with the goal of studying and learning the fundamental concepts of Kubernetes, using practical configuration file examples. The project contains a small Go server and several Kubernetes manifests to illustrate the platform's main features.

## Project Structure

- `server.go`: Source code for a simple server written in Go, used as a sample application to be orchestrated by Kubernetes.
- `Dockerfile`: File for building the Docker image of the Go server.
- `infra/`: Folder containing the Kubernetes manifests used in the project.

## Description of Kubernetes Files

All files below are located in the `infra/` folder.

- **`deployment.yaml`**: Defines a Deployment object, responsible for managing the creation and update of multiple replicas of the application pod. The Deployment ensures high availability and allows controlled application updates.

- **`kind.yaml`**: Example manifest to create a local cluster using Kind (Kubernetes IN Docker), a tool for running Kubernetes clusters in Docker containers. Useful for local testing and development.

- **`pod.yaml`**: Defines a Pod object, the smallest executable unit in Kubernetes. The Pod specifies one or more containers that share network and storage resources. In this project, it demonstrates the basic concept of running containers in Kubernetes.

- **`replicaset.yaml`**: Defines a ReplicaSet object, responsible for ensuring that a specified number of pod replicas are always running. The ReplicaSet is used internally by the Deployment but can be created separately for study purposes.

## Purpose

The purpose of this project is to serve as a base for experimentation and learning of the main Kubernetes concepts, making it easier to understand how container orchestration resources work.

---

Feel free to modify, test, and expand the examples as your learning evolves!