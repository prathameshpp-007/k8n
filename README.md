# Kubernetes Microservices Deployment

This repository contains the configuration files to deploy a microservices-based application on a Kubernetes cluster. The application is a classic Guestbook that uses a Redis cluster for storage (one master, multiple replicas) and a PHP frontend.

## Architecture

- **Frontend**: A stateless PHP application that serves the user interface.
- **Redis Master**: A single master node for write operations.
- **Redis Replica**: Multiple replicas for read operations, providing high availability for reads.

## Deployment Instructions

Ensure you have `kubectl` configured to interact with your Kubernetes cluster.

### 1. Start up the Redis Master
```bash
kubectl apply -f redis-master-deployment.yaml
kubectl apply -f redis-master-service.yaml
```

### 2. Start up the Redis Replicas
```bash
kubectl apply -f redis-replica-deployment.yaml
kubectl apply -f redis-replica-service.yaml
```

### 3. Start up the Guestbook Frontend
```bash
kubectl apply -f frontend-deployment.yaml
kubectl apply -f frontend-service.yaml
```

### 4. Verify the Deployment
Check the status of all pods to ensure they are running:
```bash
kubectl get pods
```

Check the services:
```bash
kubectl get services
```

### 5. Accessing the Application
By default, the `frontend` service is configured as a `NodePort`. You can access the application by getting the port assigned to the `frontend` service or using port-forwarding:

```bash
kubectl port-forward svc/frontend 8080:80
```
Then, navigate to `http://localhost:8080` in your web browser.

## Clean up

To remove all the resources created by this deployment:
```bash
kubectl delete -f frontend-deployment.yaml -f frontend-service.yaml -f redis-replica-deployment.yaml -f redis-replica-service.yaml -f redis-master-deployment.yaml -f redis-master-service.yaml
```
