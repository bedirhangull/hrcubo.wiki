# Services

## Auth service
1. Reability of auth service: 
* here I want to prevent the cold start feature of the service using these attributes because I want my latency value to be low for the auth service. I also think this will affect the user experience 
auth.service.yaml ( from project folder )
```
`autoscaling.knative.dev/minScale: "1"   # Minimum number of pods`
`autoscaling.knative.dev/maxScale: "10"  # Maximum number of pods`
```