# Kubernetes Service Networking Troubleshooting

## Scenario

Application pods are running successfully, but users cannot access the application through the Kubernetes Service.

## Problem

Service is created with an incorrect targetPort.

Service configuration:


port: 80
targetPort: 8080


But nginx container listens on:


port: 80


## Troubleshooting Steps

Check pods:

```bash
kubectl get pods -n staging

Check service:

kubectl get svc -n staging

Check endpoints:

kubectl get endpoints web-api -n staging

Test service from inside cluster:

kubectl run curl-test \
--image=curlimages/curl \
-it --rm \
-n staging -- sh

Inside debug pod:

curl http://web-api
Root Cause

Service was forwarding traffic to port 8080, but application was listening on port 80.

Resolution

Updated Service targetPort:

port: 80
targetPort: 80
Learning

When debugging Kubernetes networking:

Check Pod status
Check Service selector
Check Endpoints
Verify targetPort
Test from inside cluster

Save.

---

હવે root folder પર આવ:

```bash id="h2m5f7"
cd ..
