# NGINX Deployment on EKS

This repository contains a basic Kubernetes manifest to deploy NGINX on Amazon EKS.

## Prerequisites
- EKS Cluster running
- kubectl configured
- AWS CLI configured

## Deploy
kubectl apply -f nginx-deployment.yml

## Verify
kubectl get pods
kubectl get svc nginx-service

Access NGINX using the EXTERNAL-IP of the service.
``
