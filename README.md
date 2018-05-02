# Timeline Service Chart

A Helm chart for deploying a replicated nginx service to Kubernetes 1.10.

## Requirements

- Kubernetes 1.10 cluster
- `kubectl` configured for the target cluster
- Helm 2.9

## Install

Initialize Helm and its in-cluster Tiller service if the cluster has not been prepared:

```sh
helm init
```

Install the chart with a named release:

```sh
helm install --name timeline ./chart
```

## Configuration

The default values run two nginx 1.14 replicas behind a ClusterIP Service. Override values at install or upgrade time:

```sh
helm upgrade timeline ./chart --set replicaCount=3
```

## Operations

```sh
helm status timeline
helm rollback timeline 1
helm delete --purge timeline
```

The chart uses the stable `apps/v1` Deployment API and requires selectors that match the pod-template labels.
