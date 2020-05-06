# Assignment 3 : Part 1
## Problem Statement
The current implementation of the Radar Data Visualization Applications has some avenues where improvement is possible, for example, inter-service communication, security, service authorization, load balancing and improved monitoring. All of these can be achieved through an integration of a service mesh layer above the existing Kubernetes architecture. 

## Problem Statement Development: 

https://github.com/airavata-courses/VignyaanDwaarNirman/issues/29

https://github.com/airavata-courses/VignyaanDwaarNirman/issues/31

https://github.com/airavata-courses/VignyaanDwaarNirman/issues/32

https://github.com/airavata-courses/VignyaanDwaarNirman/issues/34

## Methodology

To install Istio on our Kubernetes cluster, 

1. Downloaded the Istio v1.5.2 and cd into the Istio package.

```
$ curl -L https://istio.io/downloadIstio | sh -
$ cd istio-1.5.2
```

2. Install the default Istio configuration profile:
```
$ istioctl manifest apply --set profile=demo
```

3. Add a namespace label to instruct Istio to automatically inject Envoy sidecar proxies when we deploy the application later. This sidecar injection facilitates the inbound and outbound traffic for each service.
```
$ kubectl label namespace default istio-injection=enabled
$ istioctl dashboard kiali
$ istioctl dashboard grafana
```

To access dashboards,
username:
password:

## Evaluation

## Conclusions and Outcomes

## Team Member Contributions