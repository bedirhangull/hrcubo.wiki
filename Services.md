# Services

## 📶 Auth Service

### Reliability & Scaling 🔄
#### Knative Configuration
```yaml
autoscaling.knative.dev/minScale: "1"
autoscaling.knative.dev/maxScale: "10"
```

* Service reliability is prioritized:
  * **Minimum Scale**: 1 pod always running to eliminate cold starts
  * **Maximum Scale**: Up to 10 pods for traffic spikes
  * **Performance**: Optimized for authentication workflows

#### Container Configuration
```yaml
containerConcurrency: default
```
* Uses default Knative concurrency settings
* Automatically balances request handling

### Architecture 🏗️
#### Protocol
* Built with **gRPC** and Protocol Buffers
* User roles hierarchy:
  ```protobuf
  enum UserRole {
      ADMIN = 0
      USER = 1
      GUEST = 2
      DIRECTOR = 4
      MANAGER = 5
  }
  ```

#### Storage
* **Database**: PostgreSQL
* **Persistence**: Reliable user data storage
* **Configuration**: Environment-based setup

### ⚠️ Security Considerations
#### Current Implementation
* **Important Note**: JWT (JSON Web Tokens) authentication is **NOT** implemented
* Current token generation mechanism may need enhancement
* Recommended future improvements:
  * Implement JWT for secure token-based authentication
  * Add refresh token mechanism
  * Include token expiration
  * Implement proper token validation

### API Endpoints 🔌
#### 1. Register
```protobuf
rpc Register(RegisterRequest) returns (RegisterResponse)
```
* Creates new user accounts
* Collects user profile information
* Assigns user roles

#### 2. Login
```protobuf
rpc Login(LoginRequest) returns (LoginResponse)
```
* Authenticates users
* Returns user details and token
* **Note**: Currently using basic token mechanism (needs JWT implementation)

#### 3. Update User
```protobuf
rpc UpdateUser(UpdateUserRequest) returns (UpdateUserResponse)
```
* Updates user information
* All fields are optional
* Supports partial updates

#### 4. Delete User
```protobuf
rpc DeleteUser(DeleteUserRequest) returns (DeleteUserResponse)
```
* Removes user accounts
* Returns success status

### Data Structure 📊
#### User Profile
```protobuf
message UserProfile {
    string first_name = 1
    string last_name = 2
    optional string phone = 3
    optional string image_id = 4
    bool is_user_premium = 5
}
```

#### User Authentication
```protobuf
message LoginRequest {
    string email = 1
    string password = 2
}

message LoginResponse {
    // ... other fields ...
    string token = 8    // Note: Not JWT
}
```

### Security 🔒
#### Database Credentials
* Secure storage in Kubernetes secrets:
  ```yaml
  env:
    - name: DB_USER
      valueFrom:
        secretKeyRef:
          name: postgres-secret
          key: POSTGRES_USER
    - name: DB_PASSWORD
      valueFrom:
        secretKeyRef:
          name: postgres-secret
          key: POSTGRES_PASSWORD
  ```

#### Database Configuration
* Uses ConfigMap for database name:
  ```yaml
  - name: DB_NAME
    valueFrom:
      configMapKeyRef:
        name: postgres-config
        key: POSTGRES_DB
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
* **Image**: `bedirhangull/hrcubo-auth-service:0.2`
* **Port**: 8080 (gRPC)
* **Database**: PostgreSQL connection required

### Future Improvements 🔄
1. **Security Enhancements**:
   * Implement JWT authentication
   * Add refresh tokens
   * Add token expiration
   * Implement secure password hashing (if not already present)

2. **Additional Features**:
   * Password reset functionality
   * Email verification
   * Two-factor authentication
   * Session management

3. **Performance**:
   * Implement caching for frequently accessed data
   * Optimize database queries

### History of service 🗞️
1. In register rpc call 
   * Register call > Create Log rpc call
   * Login call    > Create Log rpc call
   * Update call   > Create Log rpc call
   * Delete call   > Create Log rpc call





***


## 📶 Log Service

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