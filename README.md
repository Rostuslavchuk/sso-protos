# SSO Protocol Buffers

Protocol Buffers definitions and generated Go code for the SSO (Single Sign-On) authentication service gRPC API. This repository serves as the canonical source of truth for service contracts and enables type-safe communication between microservices.

## Overview

This repository contains the complete Protocol Buffers schema for the SSO authentication service, including service definitions, message types, and generated Go client/server code. It follows Google's API design guidelines and implements best practices for gRPC service definitions.

## Architecture

The protobuf definitions are structured to support a clean, scalable authentication service with the following key components:

### Service Definition

The `Auth` service provides core authentication operations:

- **Register**: User registration with email validation
- **Login**: Authentication with credential verification
- **Refresh**: Token renewal with refresh token validation
- **Validate**: Token verification and user information extraction

### Message Types

Well-defined message structures for:

- User authentication requests and responses
- Token management operations
- Error handling with standardized status codes
- User profile information

## Repository Structure

```
.
├── proto/
│   └── sso/
│       └── sso.proto              # Protocol buffer service definitions
├── gen/
│   └── go/
│       └── sso/
│           ├── sso.pb.go          # Generated Go message types
│           └── sso_grpc.pb.go     # Generated gRPC client/server interfaces
├── Taskfile.yaml                  # Build automation tasks
└── README.md                      # This documentation
```

## Technology Stack

- **Protocol Buffers**: v3.21+ for schema definition
- **gRPC**: High-performance RPC framework
- **Go**: Generated client and server code
- **Task**: Build automation and code generation

## Installation & Setup

### Prerequisites

- Protocol Buffers compiler (`protoc`) 3.21+
- Go protocol buffer plugins:
  - `protoc-gen-go`
  - `protoc-gen-go-grpc`
- Task (Taskfile runner)

### Installing Dependencies

```bash
# Install protoc-gen-go and protoc-gen-go-grpc
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest

# Install Task if not already installed
go install github.com/go-task/task/v3/cmd/task@latest
```

## Code Generation

The Go code is generated from the protobuf definitions using the provided Taskfile:

```bash
# Generate all Go code from protobuf definitions
task gen

# This command executes:
# protoc -I proto proto/sso/sso.proto \
#   --go_out=./gen/go --go_opt=paths=source_relative \
#   --go-grpc_out=./gen/go --go-grpc_opt=paths=source_relative
```

## Usage in Go Applications

### Client Usage

```go
import (
    "context"
    "log"
    
    "google.golang.org/grpc"
    "github.com/Rostuslavchuk/sso-protos/gen/go/sso"
)

func main() {
    // Establish gRPC connection
    conn, err := grpc.Dial("localhost:44044", grpc.WithInsecure())
    if err != nil {
        log.Fatal(err)
    }
    defer conn.Close()

    // Create client
    client := sso.NewAuthClient(conn)
    
    // Use the service
    resp, err := client.Register(context.Background(), &sso.RegisterRequest{
        Email:    "user@example.com",
        Password: "securepassword",
    })
    if err != nil {
        log.Fatal(err)
    }
    
    log.Printf("User registered: %v", resp.UserId)
}
```

### Server Usage

```go
import (
    "net"
    "log"
    
    "google.golang.org/grpc"
    "github.com/Rostuslavchuk/sso-protos/gen/go/sso"
)

type authServer struct {
    sso.UnimplementedAuthServer
    // Your implementation fields
}

func (s *authServer) Register(ctx context.Context, req *sso.RegisterRequest) (*sso.RegisterResponse, error) {
    // Implement registration logic
    return &sso.RegisterResponse{
        UserId: "generated-user-id",
    }, nil
}

func main() {
    lis, err := net.Listen("tcp", ":44044")
    if err != nil {
        log.Fatal(err)
    }

    s := grpc.NewServer()
    sso.RegisterAuthServer(s, &authServer{})
    
    log.Println("Starting gRPC server on :44044")
    if err := s.Serve(lis); err != nil {
        log.Fatal(err)
    }
}
```

## API Specification

### Authentication Service

#### Register
Registers a new user account with email and password.

**Request**: `RegisterRequest`
- `email` (string): User email address
- `password` (string): User password

**Response**: `RegisterResponse`
- `user_id` (string): Generated user identifier

#### Login
Authenticates a user and returns JWT tokens.

**Request**: `LoginRequest`
- `email` (string): User email address
- `password` (string): User password

**Response**: `LoginResponse`
- `token` (string): JWT access token
- `refresh_token` (string): JWT refresh token

#### Refresh
Refreshes an access token using a refresh token.

**Request**: `RefreshRequest`
- `refresh_token` (string): Valid refresh token

**Response**: `RefreshResponse`
- `token` (string): New JWT access token
- `refresh_token` (string): New refresh token

#### Validate
Validates a JWT token and returns user information.

**Request**: `ValidateRequest`
- `token` (string): JWT access token to validate

**Response**: `ValidateResponse`
- `user_id` (string): User identifier
- `is_admin` (bool): Admin status flag

## Version Management

This repository follows semantic versioning. Breaking changes to the protobuf schema will increment the major version, while backward-compatible additions will increment the minor version.

## Integration Guidelines

### Version Compatibility

- Always use matching versions of `sso-protos` and `grpc-service`
- Pin to specific versions in production environments
- Test compatibility when upgrading

### Error Handling

The service uses standard gRPC status codes:

- `INVALID_ARGUMENT`: Malformed request data
- `UNAUTHENTICATED`: Invalid or expired credentials
- `PERMISSION_DENIED`: Insufficient permissions
- `ALREADY_EXISTS`: Duplicate resource (e.g., email already registered)
- `INTERNAL`: Server-side errors

## Contributing

1. Fork the repository
2. Create a feature branch
3. Modify protobuf definitions if needed
4. Regenerate Go code using `task gen`
5. Update documentation
6. Submit a pull request

## License

This project is licensed under the MIT License.
