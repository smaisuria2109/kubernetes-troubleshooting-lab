# CrashLoopBackOff Troubleshooting

## Scenario

A Kubernetes deployment was created where the container starts but the main process exits with an error.

## Problem

Pod goes into:
CrashLoopBackOff


because Kubernetes keeps restarting the failed container.

## Deployment Configuration

The container runs:


command:

/bin/sh
-c
exit 1

The process exits immediately with error code `1`.

## Troubleshooting Commands

Check pod status:

```bash
kubectl get pods -n production

Describe pod:

kubectl describe pod <pod-name> -n production

Check logs:

kubectl logs <pod-name> -n production

Check previous container logs:

kubectl logs <pod-name> -n production --previous
Root Cause

The container application process is failing and returning exit code 1.

Resolution

Fix the application command or configuration so the container process keeps running.

Example:

command:
- nginx
- -g
- daemon off;
Learning

CrashLoopBackOff usually indicates:

Application crash
Wrong startup command
Missing configuration
Dependency failure
