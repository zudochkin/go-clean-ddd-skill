# Aggregate Root Template

Use this template when generating Go code for an Aggregate Root.

## Template

```go
package <boundedcontext>

import (
    "context"
    "errors"
    "time"
)

// Errors for <Name>Aggregate invariant violations
var (
    Err<Invariant1> = errors.New("<invariant 1 violation message>")
    Err<Invariant2> = errors.New("<invariant 2 violation message>")
)

// <Name>Aggregate represents the aggregate root for <description>.
//
// Invariants:
// - <invariant 1>
// - <invariant 2>
// - <invariant 3>
type <Name>Aggregate struct {
    id        <Name>ID
    // Value objects
    // Child entities (unexported, accessed only through aggregate root)
    // State fields

    createdAt time.Time
    updatedAt time.Time

    // Domain events (optional)
    events []DomainEvent
}

// New<Name> creates a new <Name>Aggregate.
// Returns error if invariants are violated.
func New<Name>(id <Name>ID /* required params */) (*<Name>Aggregate, error) {
    // Validate invariants
    // if <invalid> {
    //     return nil, Err<Invariant>
    // }

    return &<Name>Aggregate{
        id:        id,
        createdAt: time.Now(),
        updatedAt: time.Now(),
        events:    make([]DomainEvent, 0),
    }, nil
}

// Reconstitute<Name> reconstructs an aggregate from persistence.
// Used by repository only. Skips validation as data is already valid.
func Reconstitute<Name>(
    id <Name>ID,
    /* all fields */
    createdAt time.Time,
    updatedAt time.Time,
) *<Name>Aggregate {
    return &<Name>Aggregate{
        id:        id,
        createdAt: createdAt,
        updatedAt: updatedAt,
        events:    make([]DomainEvent, 0),
    }
}

// ID returns the aggregate identifier.
func (a *<Name>Aggregate) ID() <Name>ID {
    return a.id
}

// CreatedAt returns when the aggregate was created.
func (a *<Name>Aggregate) CreatedAt() time.Time {
    return a.createdAt
}

// UpdatedAt returns when the aggregate was last modified.
func (a *<Name>Aggregate) UpdatedAt() time.Time {
    return a.updatedAt
}

// --- Domain Methods ---

// <Method> performs <description>.
// Invariants enforced: <list invariants this method checks>
func (a *<Name>Aggregate) <Method>(/* params */) error {
    // Check preconditions (invariants)
    // if <invalid> {
    //     return Err<Invariant>
    // }

    // Perform state change
    // a.field = newValue

    // Update timestamp
    a.updatedAt = time.Now()

    // Optionally raise domain event
    // a.raise(<Name><Action>Event{...})

    return nil
}

// --- Child Entity Access ---

// <ChildEntities> returns a copy of child entities.
// Direct modification is not allowed; use aggregate methods.
func (a *<Name>Aggregate) <ChildEntities>() []<ChildEntity> {
    // Return a copy to prevent external modification
    result := make([]<ChildEntity>, len(a.childEntities))
    copy(result, a.childEntities)
    return result
}

// --- Domain Events (optional) ---

// Events returns and clears pending domain events.
// Call after aggregate is persisted.
func (a *<Name>Aggregate) Events() []DomainEvent {
    events := a.events
    a.events = make([]DomainEvent, 0)
    return events
}

func (a *<Name>Aggregate) raise(event DomainEvent) {
    a.events = append(a.events, event)
}
```

## Usage Guidelines

### Pointer Receiver
Always use pointer receiver `*<Name>Aggregate` for all methods since aggregates are mutable.

### Constructor vs Reconstitute
- `New<Name>()` - Creates new aggregate, validates all invariants
- `Reconstitute<Name>()` - Rebuilds from DB, assumes data is valid

### Timestamp Management
- Set `createdAt` in constructor
- Update `updatedAt` in every mutation method

### Child Entity Access
- Keep child entity fields unexported
- Return copies, not references
- All modifications through aggregate methods

### Domain Events Pattern (Optional)
```go
func (a *<Name>Aggregate) <Action>() error {
    // ... perform action ...

    a.raise(<Name><Action>edEvent{
        AggregateID: a.id,
        OccurredAt:  time.Now(),
        // ... event data
    })
    return nil
}
```

## Example: Account Aggregate

```go
package accounts

import (
    "errors"
    "time"
)

var (
    ErrInsufficientFunds     = errors.New("insufficient funds")
    ErrAccountFrozen         = errors.New("account is frozen")
    ErrCannotRemoveLastOwner = errors.New("cannot remove last owner")
    ErrNegativeAmount        = errors.New("amount must be positive")
)

// AccountAggregate represents a bank account.
//
// Invariants:
// - Balance cannot be negative for standard accounts
// - Account must have at least one holder with OWNER role
// - Frozen account cannot process debit operations
type AccountAggregate struct {
    id          AccountID
    balance     Money
    holders     []Holder
    status      Status
    accountType AccountType

    createdAt time.Time
    updatedAt time.Time
    events    []DomainEvent
}

func NewAccount(id AccountID, initialHolder Holder, accountType AccountType) (*AccountAggregate, error) {
    if initialHolder.Role() != RoleOwner {
        return nil, ErrCannotRemoveLastOwner
    }

    return &AccountAggregate{
        id:          id,
        balance:     MustMoney(0),
        holders:     []Holder{initialHolder},
        status:      StatusActive,
        accountType: accountType,
        createdAt:   time.Now(),
        updatedAt:   time.Now(),
        events:      make([]DomainEvent, 0),
    }, nil
}

func (a *AccountAggregate) ID() AccountID       { return a.id }
func (a *AccountAggregate) Balance() Money      { return a.balance }
func (a *AccountAggregate) Status() Status      { return a.status }
func (a *AccountAggregate) CreatedAt() time.Time { return a.createdAt }
func (a *AccountAggregate) UpdatedAt() time.Time { return a.updatedAt }

func (a *AccountAggregate) Deposit(amount Money) error {
    if amount.IsNegativeOrZero() {
        return ErrNegativeAmount
    }

    a.balance = a.balance.Add(amount)
    a.updatedAt = time.Now()

    a.raise(DepositedEvent{AccountID: a.id, Amount: amount})
    return nil
}

func (a *AccountAggregate) Withdraw(amount Money) error {
    if a.status == StatusFrozen {
        return ErrAccountFrozen
    }
    if amount.IsNegativeOrZero() {
        return ErrNegativeAmount
    }

    newBalance := a.balance.Subtract(amount)
    if a.accountType == AccountTypeStandard && newBalance.IsNegative() {
        return ErrInsufficientFunds
    }

    a.balance = newBalance
    a.updatedAt = time.Now()

    a.raise(WithdrawnEvent{AccountID: a.id, Amount: amount})
    return nil
}

func (a *AccountAggregate) Freeze() {
    a.status = StatusFrozen
    a.updatedAt = time.Now()
}

func (a *AccountAggregate) Holders() []Holder {
    result := make([]Holder, len(a.holders))
    copy(result, a.holders)
    return result
}

func (a *AccountAggregate) Events() []DomainEvent {
    events := a.events
    a.events = make([]DomainEvent, 0)
    return events
}

func (a *AccountAggregate) raise(event DomainEvent) {
    a.events = append(a.events, event)
}
```
