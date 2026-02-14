# Repository Interface Template

Use this template when generating Go code for Repository interfaces.

## Template

```go
package <boundedcontext>

import (
    "context"
    "errors"
)

// Repository errors
var (
    Err<Name>NotFound = errors.New("<name> not found")
)

// <Name>Repository defines persistence operations for <Name>Aggregate.
// Interface defined in domain layer; implementation in infrastructure.
type <Name>Repository interface {
    // Save persists the aggregate (create or update).
    Save(ctx context.Context, aggregate *<Name>Aggregate) error

    // FindByID retrieves an aggregate by its identifier.
    // Returns Err<Name>NotFound if not found.
    FindByID(ctx context.Context, id <Name>ID) (*<Name>Aggregate, error)

    // Exists checks if an aggregate with the given ID exists.
    Exists(ctx context.Context, id <Name>ID) (bool, error)

    // Delete removes an aggregate.
    Delete(ctx context.Context, id <Name>ID) error

    // --- Query methods (if needed) ---
    // FindBy<Criteria> retrieves aggregates matching criteria.
    // FindBy<Criteria>(ctx context.Context, criteria <Type>) ([]*<Name>Aggregate, error)
}
```

## Key Principles

### Interface in Domain Layer
- Repository interface is part of the domain
- Implementation is in infrastructure
- Domain doesn't know HOW data is stored

### Aggregate-Centric
- Operate on whole aggregates
- No methods for child entities
- Load/save entire aggregate graph

### Context Support
- All methods take `context.Context`
- Enables timeouts, cancellation, tracing

## Common Repository Patterns

### Pattern 1: Basic CRUD Repository

```go
package accounts

import (
    "context"
    "errors"
)

var ErrAccountNotFound = errors.New("account not found")

// AccountRepository defines persistence for Account aggregates.
type AccountRepository interface {
    Save(ctx context.Context, account *AccountAggregate) error
    FindByID(ctx context.Context, id AccountID) (*AccountAggregate, error)
    Exists(ctx context.Context, id AccountID) (bool, error)
    Delete(ctx context.Context, id AccountID) error
}
```

### Pattern 2: With Query Methods

```go
package orders

import (
    "context"
    "errors"
    "time"
)

var ErrOrderNotFound = errors.New("order not found")

type OrderRepository interface {
    // Core operations
    Save(ctx context.Context, order *OrderAggregate) error
    FindByID(ctx context.Context, id OrderID) (*OrderAggregate, error)
    Delete(ctx context.Context, id OrderID) error

    // Query methods
    FindByCustomerID(ctx context.Context, customerID CustomerID) ([]*OrderAggregate, error)
    FindByStatus(ctx context.Context, status OrderStatus) ([]*OrderAggregate, error)
    FindCreatedBetween(ctx context.Context, start, end time.Time) ([]*OrderAggregate, error)
}
```

### Pattern 3: With Pagination

```go
package products

import (
    "context"
)

type ProductRepository interface {
    Save(ctx context.Context, product *ProductAggregate) error
    FindByID(ctx context.Context, id ProductID) (*ProductAggregate, error)

    // Paginated listing
    FindAll(ctx context.Context, page PageRequest) (*PageResult[*ProductAggregate], error)
    FindByCategory(ctx context.Context, categoryID CategoryID, page PageRequest) (*PageResult[*ProductAggregate], error)
}

// PageRequest defines pagination parameters.
type PageRequest struct {
    Page     int
    PageSize int
    SortBy   string
    SortDesc bool
}

// PageResult contains paginated results.
type PageResult[T any] struct {
    Items      []T
    TotalItems int64
    TotalPages int
    Page       int
    PageSize   int
}
```

### Pattern 4: Specification Pattern

```go
package inventory

import (
    "context"
)

type InventoryRepository interface {
    Save(ctx context.Context, inventory *InventoryAggregate) error
    FindByID(ctx context.Context, id InventoryID) (*InventoryAggregate, error)

    // Specification-based query
    FindBySpec(ctx context.Context, spec InventorySpecification) ([]*InventoryAggregate, error)
    CountBySpec(ctx context.Context, spec InventorySpecification) (int64, error)
}

// InventorySpecification defines query criteria.
type InventorySpecification struct {
    WarehouseID  *WarehouseID
    ProductID    *ProductID
    BelowMinimum *bool
    SortBy       string
    Limit        int
}
```

## Implementation Template (Infrastructure)

```go
package persistence

import (
    "context"
    "database/sql"
    "errors"
    "fmt"

    "myapp/internal/domain/accounts"
)

// Compile-time interface check
var _ accounts.AccountRepository = (*PostgresAccountRepository)(nil)

// PostgresAccountRepository implements AccountRepository using PostgreSQL.
type PostgresAccountRepository struct {
    db *sql.DB
}

// NewPostgresAccountRepository creates a new repository instance.
func NewPostgresAccountRepository(db *sql.DB) *PostgresAccountRepository {
    return &PostgresAccountRepository{db: db}
}

func (r *PostgresAccountRepository) Save(ctx context.Context, account *accounts.AccountAggregate) error {
    // Map domain to persistence model
    model := toAccountModel(account)

    // Upsert
    query := `
        INSERT INTO accounts (id, balance, currency, status, created_at, updated_at)
        VALUES ($1, $2, $3, $4, $5, $6)
        ON CONFLICT (id) DO UPDATE SET
            balance = EXCLUDED.balance,
            status = EXCLUDED.status,
            updated_at = EXCLUDED.updated_at
    `

    _, err := r.db.ExecContext(ctx, query,
        model.ID,
        model.Balance,
        model.Currency,
        model.Status,
        model.CreatedAt,
        model.UpdatedAt,
    )
    if err != nil {
        return fmt.Errorf("save account: %w", err)
    }

    // Save child entities (holders)
    if err := r.saveHolders(ctx, account.ID(), account.Holders()); err != nil {
        return fmt.Errorf("save holders: %w", err)
    }

    return nil
}

func (r *PostgresAccountRepository) FindByID(ctx context.Context, id accounts.AccountID) (*accounts.AccountAggregate, error) {
    query := `
        SELECT id, balance, currency, status, created_at, updated_at
        FROM accounts
        WHERE id = $1
    `

    var model accountModel
    err := r.db.QueryRowContext(ctx, query, id.String()).Scan(
        &model.ID,
        &model.Balance,
        &model.Currency,
        &model.Status,
        &model.CreatedAt,
        &model.UpdatedAt,
    )
    if errors.Is(err, sql.ErrNoRows) {
        return nil, accounts.ErrAccountNotFound
    }
    if err != nil {
        return nil, fmt.Errorf("find account: %w", err)
    }

    // Load child entities
    holders, err := r.loadHolders(ctx, id)
    if err != nil {
        return nil, fmt.Errorf("load holders: %w", err)
    }

    // Reconstitute domain aggregate
    return toDomainAccount(model, holders), nil
}

func (r *PostgresAccountRepository) Exists(ctx context.Context, id accounts.AccountID) (bool, error) {
    query := `SELECT EXISTS(SELECT 1 FROM accounts WHERE id = $1)`

    var exists bool
    err := r.db.QueryRowContext(ctx, query, id.String()).Scan(&exists)
    if err != nil {
        return false, fmt.Errorf("check account exists: %w", err)
    }
    return exists, nil
}

func (r *PostgresAccountRepository) Delete(ctx context.Context, id accounts.AccountID) error {
    query := `DELETE FROM accounts WHERE id = $1`

    result, err := r.db.ExecContext(ctx, query, id.String())
    if err != nil {
        return fmt.Errorf("delete account: %w", err)
    }

    rows, _ := result.RowsAffected()
    if rows == 0 {
        return accounts.ErrAccountNotFound
    }
    return nil
}

// --- Private helpers ---

func (r *PostgresAccountRepository) saveHolders(ctx context.Context, accountID accounts.AccountID, holders []accounts.Holder) error {
    // Delete existing, insert new (simple approach)
    // Or use upsert for better performance
    return nil
}

func (r *PostgresAccountRepository) loadHolders(ctx context.Context, accountID accounts.AccountID) ([]accounts.Holder, error) {
    return nil, nil
}

// --- Mapping functions ---

type accountModel struct {
    ID        string
    Balance   int64
    Currency  string
    Status    string
    CreatedAt time.Time
    UpdatedAt time.Time
}

func toAccountModel(a *accounts.AccountAggregate) accountModel {
    return accountModel{
        ID:        a.ID().String(),
        Balance:   a.Balance().Amount(),
        Currency:  a.Balance().Currency(),
        Status:    a.Status().String(),
        CreatedAt: a.CreatedAt(),
        UpdatedAt: a.UpdatedAt(),
    }
}

func toDomainAccount(m accountModel, holders []accounts.Holder) *accounts.AccountAggregate {
    return accounts.ReconstituteAccount(
        accounts.MustParseAccountID(m.ID),
        accounts.MustMoney(m.Balance, m.Currency),
        holders,
        accounts.MustParseStatus(m.Status),
        m.CreatedAt,
        m.UpdatedAt,
    )
}
```

## In-Memory Implementation (for Testing)

```go
package persistence

import (
    "context"
    "sync"

    "myapp/internal/domain/accounts"
)

var _ accounts.AccountRepository = (*InMemoryAccountRepository)(nil)

// InMemoryAccountRepository is an in-memory implementation for testing.
type InMemoryAccountRepository struct {
    mu       sync.RWMutex
    accounts map[string]*accounts.AccountAggregate
}

func NewInMemoryAccountRepository() *InMemoryAccountRepository {
    return &InMemoryAccountRepository{
        accounts: make(map[string]*accounts.AccountAggregate),
    }
}

func (r *InMemoryAccountRepository) Save(ctx context.Context, account *accounts.AccountAggregate) error {
    r.mu.Lock()
    defer r.mu.Unlock()
    r.accounts[account.ID().String()] = account
    return nil
}

func (r *InMemoryAccountRepository) FindByID(ctx context.Context, id accounts.AccountID) (*accounts.AccountAggregate, error) {
    r.mu.RLock()
    defer r.mu.RUnlock()

    account, ok := r.accounts[id.String()]
    if !ok {
        return nil, accounts.ErrAccountNotFound
    }
    return account, nil
}

func (r *InMemoryAccountRepository) Exists(ctx context.Context, id accounts.AccountID) (bool, error) {
    r.mu.RLock()
    defer r.mu.RUnlock()
    _, ok := r.accounts[id.String()]
    return ok, nil
}

func (r *InMemoryAccountRepository) Delete(ctx context.Context, id accounts.AccountID) error {
    r.mu.Lock()
    defer r.mu.Unlock()
    delete(r.accounts, id.String())
    return nil
}
```
