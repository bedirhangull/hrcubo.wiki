# Services

## Auth service
1. Reliability of auth service: 
* here I want to prevent the cold start feature of the service using these attributes because I want my latency value to be low for the auth service. I also think this will affect the user experience 
auth.service.yaml ( from project folder )
```
autoscaling.knative.dev/minScale: "1"   # Minimum number of pods
autoscaling.knative.dev/maxScale: "10"  # Maximum number of pods
```
* Maintains at least one pod running at all times
* Eliminates cold start latency which is crucial for authentication flows
* Scales up to 10 pods to handle traffic spikes
* Benefits user experience by maintaining consistent response times

```
containerConcurrency: 10 
```
* Each pod handles up to 10 concurrent requests
* Prevents pod overload while maximizing resource utilization
* Helps maintain stable response times under load
> But, the containerConcurrency value for this service is not realistic at all, so I will edit it in the future. 

