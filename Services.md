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

# Services

## Log Service

### Reliability & Scaling 🔄
#### Knative Configuration
```yaml
autoscaling.knative.dev/min-scale: "1"
autoscaling.knative.dev/target: "100"
autoscaling.knative.dev/scale-down-delay: "15m"
autoscaling.knative.dev/window: "60s"
```

* The service is configured for optimal reliability:
  * **Minimum Scale**: 1 pod always running to prevent cold starts
  * **Target Concurrency**: 100 requests per pod
  * **Scale Down Delay**: 15-minute buffer before scaling down
  * **Metrics Window**: 60-second window for scaling decisions

#### Container Configuration
```yaml
containerConcurrency: 50
```
* **Request Handling**: Each pod processes up to 50 concurrent requests
* **Load Balancing**: Optimized for logging workloads
* **Resource Utilization**: Balanced for stability and performance

### Architecture 🏗️
#### Protocol
* Built with **gRPC** and Protocol Buffers
* Structured logging with defined levels:
  ```protobuf
  enum LogLevel {
      DEBUG = 0
      INFO = 1
      WARN = 2
      ERROR = 3
      FATAL = 4
  }
  ```

#### Storage
* **Database**: MongoDB
* **Persistence**: Durable storage for log entries
* **Configuration**: Environment-based setup

### API Endpoints 🔌
#### 1. Create Log
```protobuf
rpc CreateLog(LogRequest) returns (LogResponse)
```
* Creates new log entries with timestamp
* Supports all log levels
* Returns success status

#### 2. Get Log
```protobuf
rpc GetLog(GetLogRequest) returns (GetLogResponse)
```
* Retrieves logs by unique ID
* Returns complete log details

#### 3. Delete Log
```protobuf
rpc DeleteLog(DeleteLogRequest) returns (DeleteLogResponse)
```
* Removes specific log entries
* Confirms deletion status

#### 4. List Logs
```protobuf
rpc ListLog(ListLogRequest) returns (ListLogResponse)
```
* Retrieves all available logs
* Returns array of log entries

### Data Structure 📊
```protobuf
message Log {
    string id = 1
    string message = 2
    LogLevel level = 3
    string created_at = 4
    string updated_at = 5
}
```

### Security 🔒
#### Database Credentials
* Secure storage in Kubernetes secrets
* Access via environment variables:
  ```yaml
  env:
    - name: DB_USER
      valueFrom:
        secretKeyRef:
          name: mongodb-secret
          key: username
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: mongodb-secret
          key: password
  ```

### Monitoring 📡
#### Health Checks
```yaml
readinessProbe:
  tcpSocket:
    port: 8080
```
* TCP socket probe for availability
* Port 8080 monitoring

### Deployment 🚀
* **Image**: `bedirhangull/hrcubo-log-service:0.1`
* **Port**: 8080 (gRPC)
* **Database**: MongoDB connection required