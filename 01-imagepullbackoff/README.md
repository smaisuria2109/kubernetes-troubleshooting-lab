# ImagePullBackOff Troubleshooting

## Scenario

A deployment was created with an invalid Docker image.

## Problem

Pod status:


ErrImagePull
ImagePullBackOff


## Deployment

The application was deployed using:


image: nginx:wrong


## Troubleshooting Commands

Check pods:


kubectl get pods -n test


Describe pod:


kubectl describe pod <pod-name> -n test


Check events:


kubectl get events -n test


## Root Cause

The Docker image tag `nginx:wrong` does not exist.

## Resolution

Updated the deployment image:


kubectl set image deployment/broken-app nginx=nginx:latest -n test


## Learning

ImagePullBackOff usually indicates:
- Wrong image name
- Wrong image tag
- Private registry authentication issue
