# Services

## Auth service
1. Reability of auth service: 


`    metadata:`
      `annotations:`
        `autoscaling.knative.dev/minScale: "1"`
        `autoscaling.knative.dev/maxScale: "10"`
    `spec:`
      `containerConcurrency: 10`