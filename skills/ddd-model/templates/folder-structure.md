# Clean Architecture Folder Structure for Go DDD Projects

## Standard Project Layout

```
project-root/
│
├── cmd/                            # Application entry points
│   ├── api/                        # REST API server
│   │   └── main.go
│   ├── worker/                     # Background worker
│   │   └── main.go
│   └── cli/                        # CLI tool
│       └── main.go
│
├── internal/                       # Private application code
│   │
│   ├── domain/                     # 🔷 DOMAIN LAYER (Core)
│   │   │                           # No external dependencies!
│   │   │
│   │   ├── accounts/               # Bounded Context: Accounts
│   │   │   ├── aggregate.go        # Account aggregate root
│   │   │   ├── entity.go           # Holder entity
│   │   │   ├── value_objects.go    # AccountID, Money, Status
│   │   │   ├── repository.go       # AccountRepository interface
│   │   │   ├── service.go          # Domain services (if any)
│   │   │   ├── events.go           # Domain events
│   │   │   └── errors.go           # Domain errors
│   │   │
│   │   ├── transfers/              # Bounded Context: Transfers
│   │   │   ├── aggregate.go
│   │   │   ├── value_objects.go
│   │   │   ├── repository.go
│   │   │   └── errors.go
│   │   │
│   │   └── shared/                 # Shared kernel (if needed)
│   │       └── money.go            # Shared value objects
│   │
│   ├── application/                # 🔷 APPLICATION LAYER (Use Cases)
│   │   │                           # Depends only on domain
│   │   │
│   │   ├── accounts/
│   │   │   ├── service.go          # AccountService (use cases)
│   │   │   ├── commands.go         # Command handlers
│   │   │   ├── queries.go          # Query handlers
│   │   │   └── dto.go              # DTOs for input/output
│   │   │
│   │   └── transfers/
│   │       ├── service.go
│   │       └── dto.go
│   │
│   └── infrastructure/             # 🔷 INFRASTRUCTURE LAYER (Adapters)
│       │                           # Implements domain interfaces
│       │
│       ├── persistence/            # Database implementations
│       │   ├── accounts/
│       │   │   ├── postgres_repository.go
│       │   │   ├── models.go       # DB models
│       │   │   └── migrations/
│       │   │       └── 001_create_accounts.sql
│       │   └── transfers/
│       │       └── postgres_repository.go
│       │
│       ├── messaging/              # Message queue
│       │   ├── kafka_publisher.go
│       │   └── kafka_consumer.go
│       │
│       ├── http/                   # HTTP transport
│       │   ├── server.go
│       │   ├── router.go
│       │   ├── middleware/
│       │   │   ├── auth.go
│       │   │   └── logging.go
│       │   └── handlers/
│       │       ├── accounts_handler.go
│       │       └── transfers_handler.go
│       │
│       ├── grpc/                   # gRPC transport (if used)
│       │   └── server.go
│       │
│       └── config/                 # Configuration
│           └── config.go
│
├── pkg/                            # Public libraries (optional)
│   └── errors/
│       └── errors.go
│
├── api/                            # API definitions
│   ├── openapi/
│   │   └── openapi.yaml
│   └── proto/
│       └── service.proto
│
├── deployments/                    # Deployment configs
│   ├── docker/
│   │   └── Dockerfile
│   └── kubernetes/
│       └── deployment.yaml
│
├── scripts/                        # Build/dev scripts
│   └── migrate.sh
│
├── go.mod
├── go.sum
├── Makefile
└── README.md
```

## Layer-by-Layer Breakdown

### Domain Layer (`internal/domain/`)

Each bounded context is a separate package:

```
internal/domain/<bounded-context>/
├── aggregate.go        # Aggregate root(s)
│                       # - Main aggregate struct
│                       # - Constructor: NewXxx()
│                       # - Reconstitute: ReconstituteXxx()
│                       # - Domain methods
│
├── entity.go           # Child entities (if any)
│                       # - Entities owned by aggregate
│                       # - Not directly accessible
│
├── value_objects.go    # All value objects for this BC
│                       # - ID types (AccountID, etc.)
│                       # - Domain values (Money, Status)
│                       # - Constructors with validation
│
├── repository.go       # Repository interface(s)
│                       # - ONLY the interface
│                       # - Implementation in infrastructure
│
├── service.go          # Domain services (optional)
│                       # - Stateless
│                       # - Cross-aggregate operations
│
├── events.go           # Domain events (optional)
│                       # - Event structs
│                       # - Past tense naming
│
└── errors.go           # Domain-specific errors
                        # - ErrAccountNotFound
                        # - ErrInsufficientFunds
```

### Application Layer (`internal/application/`)

```
internal/application/<bounded-context>/
├── service.go          # Application service
│                       # - Orchestrates use cases
│                       # - Calls domain methods
│                       # - Manages transactions
│
├── commands.go         # Command handlers (CQRS)
│                       # - Write operations
│                       # - CreateAccount, Transfer, etc.
│
├── queries.go          # Query handlers (CQRS)
│                       # - Read operations
│                       # - GetAccount, ListAccounts, etc.
│
└── dto.go              # Data Transfer Objects
                        # - Input structs (commands)
                        # - Output structs (responses)
                        # - Mapping to/from domain
```

### Infrastructure Layer (`internal/infrastructure/`)

```
internal/infrastructure/
├── persistence/                # Database
│   └── <bounded-context>/
│       ├── postgres_repository.go  # PostgreSQL impl
│       ├── redis_cache.go          # Cache (optional)
│       ├── models.go               # DB models
│       └── mappers.go              # Domain <-> DB mapping
│
├── messaging/                  # Message queues
│   ├── kafka_publisher.go
│   └── events_consumer.go
│
├── http/                       # HTTP API
│   ├── server.go               # Server setup
│   ├── router.go               # Route definitions
│   ├── middleware/             # Middleware
│   │   ├── auth.go
│   │   ├── cors.go
│   │   └── logging.go
│   └── handlers/               # HTTP handlers
│       └── accounts_handler.go
│
└── config/                     # Configuration
    └── config.go
```

## File Naming Conventions

| Type | File Name | Example |
|------|-----------|---------|
| Aggregate | `aggregate.go` or `<name>_aggregate.go` | `account_aggregate.go` |
| Entity | `entity.go` or `<name>.go` | `holder.go` |
| Value Objects | `value_objects.go` | - |
| Repository Interface | `repository.go` | - |
| Repository Impl | `<db>_repository.go` | `postgres_repository.go` |
| Domain Service | `service.go` | - |
| Application Service | `service.go` | - |
| Handler | `<bc>_handler.go` | `accounts_handler.go` |
| Errors | `errors.go` | - |
| Events | `events.go` | - |
| DTOs | `dto.go` | - |
| DB Models | `models.go` | - |

## Package Import Rules

```go
// ✅ ALLOWED imports

// Domain can import:
// - Standard library only
// - Shared kernel (internal/domain/shared)

// Application can import:
// - Domain packages
import "myapp/internal/domain/accounts"

// Infrastructure can import:
// - Domain packages
// - Application packages
// - External packages (database drivers, etc.)
import (
    "myapp/internal/domain/accounts"
    "myapp/internal/application/accounts"
    "database/sql"
    "github.com/lib/pq"
)

// ❌ NOT ALLOWED imports

// Domain CANNOT import application or infrastructure
import "myapp/internal/application/accounts"  // ❌
import "myapp/internal/infrastructure/..."    // ❌

// Application CANNOT import infrastructure
import "myapp/internal/infrastructure/..."    // ❌
```

## Creating a New Bounded Context

When adding a new bounded context, create these files:

```bash
# 1. Domain layer
mkdir -p internal/domain/<bc>
touch internal/domain/<bc>/aggregate.go
touch internal/domain/<bc>/value_objects.go
touch internal/domain/<bc>/repository.go
touch internal/domain/<bc>/errors.go

# 2. Application layer
mkdir -p internal/application/<bc>
touch internal/application/<bc>/service.go
touch internal/application/<bc>/dto.go

# 3. Infrastructure layer
mkdir -p internal/infrastructure/persistence/<bc>
touch internal/infrastructure/persistence/<bc>/postgres_repository.go
touch internal/infrastructure/persistence/<bc>/models.go

mkdir -p internal/infrastructure/http/handlers
touch internal/infrastructure/http/handlers/<bc>_handler.go
```

## Example: Banking Domain Structure

```
internal/
├── domain/
│   ├── accounts/
│   │   ├── aggregate.go          # AccountAggregate
│   │   ├── holder.go             # Holder entity
│   │   ├── value_objects.go      # AccountID, Money, Status
│   │   ├── repository.go         # AccountRepository interface
│   │   └── errors.go             # ErrAccountNotFound, etc.
│   │
│   ├── transfers/
│   │   ├── aggregate.go          # TransferAggregate
│   │   ├── value_objects.go      # TransferID, TransferStatus
│   │   ├── repository.go         # TransferRepository interface
│   │   └── errors.go
│   │
│   └── loyalty/
│       ├── aggregate.go          # LoyaltyProgramAggregate
│       ├── value_objects.go      # Tier, Points
│       ├── repository.go
│       └── errors.go
│
├── application/
│   ├── accounts/
│   │   ├── service.go            # CreateAccount, Deposit, Withdraw
│   │   └── dto.go                # CreateAccountCommand, AccountDTO
│   │
│   └── transfers/
│       ├── service.go            # ExecuteTransfer
│       └── dto.go                # TransferCommand, TransferDTO
│
└── infrastructure/
    ├── persistence/
    │   ├── accounts/
    │   │   └── postgres_repository.go
    │   └── transfers/
    │       └── postgres_repository.go
    │
    └── http/
        └── handlers/
            ├── accounts_handler.go
            └── transfers_handler.go
```
