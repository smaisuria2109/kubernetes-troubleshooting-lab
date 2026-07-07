# Kubernetes Troubleshooting Lab 🚀

This project contains hands-on Kubernetes troubleshooting scenarios.

The goal of this lab is to simulate real-world Kubernetes production issues and practice identifying root causes using kubectl commands.

## Scenarios Covered

## 01 - ImagePullBackOff

Problem:
- Deployment created with an invalid container image.
- Pod failed to start because Kubernetes could not pull the image.

Troubleshooting:
- kubectl get pods
- kubectl describe pod
- Checking pod events

Root Cause:
- Invalid Docker image tag.

---

## 02 - CrashLoopBackOff

Problem:
- Container starts but exits with an error.
- Kubernetes continuously restarts the container.

Troubleshooting:
- kubectl describe pod
- Container state analysis
- Exit code investigation

Root Cause:
- Application/container process failure.

---

## 03 - Service Networking Issue

Problem:
- Pods are running but application is not reachable through Service.

Troubleshooting:
- kubectl get svc
- kubectl get endpoints
- Debug pod using curl

Root Cause:
- Service targetPort mismatch.

---

## Tools Used

- Kubernetes
- kubectl
- Docker images
- Linux commands
- Service networking
- Container debugging

## Learning Outcome

Understanding how to troubleshoot Kubernetes issues using a systematic approach:

Pod Status → Describe → Events → Logs → Network Testing → Fix
