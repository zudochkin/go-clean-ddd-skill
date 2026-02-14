# Value Object Template

Use this template when generating Go code for Value Objects.

## Template

```go
package <boundedcontext>

import (
    "errors"
    "fmt"
)

// Errors for <Name> validation
var (
    Err<Name>Invalid = errors.New("<name> validation error")
)

// <Name> is a value object representing <description>.
// Immutable after creation. Equality based on all fields.
type <Name> struct {
    // All fields are unexported (private)
    field1 <type1>
    field2 <type2>
}

// New<Name> creates a new <Name> value object.
// Returns error if validation fails.
func New<Name>(field1 <type1>, field2 <type2>) (<Name>, error) {
    // Validate all fields
    // if invalid {
    //     return <Name>{}, Err<Name>Invalid
    // }

    return <Name>{
        field1: field1,
        field2: field2,
    }, nil
}

// Must<Name> creates a <Name> or panics.
// Use in tests or when input is guaranteed valid.
func Must<Name>(field1 <type1>, field2 <type2>) <Name> {
    v, err := New<Name>(field1, field2)
    if err != nil {
        panic(fmt.Sprintf("invalid <name>: %v", err))
    }
    return v
}

// --- Getters (no setters!) ---

// Field1 returns the field1 value.
func (v <Name>) Field1() <type1> {
    return v.field1
}

// Field2 returns the field2 value.
func (v <Name>) Field2() <type2> {
    return v.field2
}

// --- Domain Methods ---

// <Method> performs <description> and returns a NEW value object.
// Value objects are immutable - operations return new instances.
func (v <Name>) <Method>(param <type>) <Name> {
    return <Name>{
        field1: v.field1,
        field2: /* new value */,
    }
}

// --- Equality ---

// Equals compares two <Name> by all field values.
func (v <Name>) Equals(other <Name>) bool {
    return v.field1 == other.field1 &&
           v.field2 == other.field2
}

// --- String representation ---

// String returns a human-readable representation.
func (v <Name>) String() string {
    return fmt.Sprintf("<format>", v.field1, v.field2)
}
```

## Key Principles

### Immutability
- All fields are unexported
- No setter methods
- Operations return NEW instances

### Validation in Constructor
- All validation in `New<Name>()`
- Invalid VOs cannot exist
- Fail fast with clear errors

### Value Receiver
Use value receiver `(v <Name>)` not pointer `(v *<Name>)`:
- Emphasizes immutability
- Safe for concurrent use
- No nil checks needed

### Equality by Value
- Compare ALL fields
- Two VOs with same values are interchangeable
- No identity concept

## Common Value Object Patterns

### Pattern 1: Simple Wrapper (ID, Email, etc.)

```go
// AccountID wraps a UUID as an account identifier.
type AccountID struct {
    value uuid.UUID
}

func NewAccountID(value uuid.UUID) AccountID {
    return AccountID{value: value}
}

func GenerateAccountID() AccountID {
    return AccountID{value: uuid.New()}
}

func ParseAccountID(s string) (AccountID, error) {
    id, err := uuid.Parse(s)
    if err != nil {
        return AccountID{}, fmt.Errorf("invalid account id: %w", err)
    }
    return AccountID{value: id}, nil
}

func MustParseAccountID(s string) AccountID {
    id, err := ParseAccountID(s)
    if err != nil {
        panic(err)
    }
    return id
}

func (id AccountID) String() string {
    return id.value.String()
}

func (id AccountID) IsZero() bool {
    return id.value == uuid.Nil
}

func (id AccountID) Equals(other AccountID) bool {
    return id.value == other.value
}
```

### Pattern 2: Composite Value (Money, DateRange, etc.)

```go
// Money represents a monetary amount with currency.
type Money struct {
    amount   int64  // cents/minor units
    currency string
}

func NewMoney(amount int64, currency string) (Money, error) {
    if currency == "" {
        return Money{}, errors.New("currency is required")
    }
    if len(currency) != 3 {
        return Money{}, errors.New("currency must be 3-letter ISO code")
    }
    return Money{amount: amount, currency: currency}, nil
}

func MustMoney(amount int64, currency string) Money {
    m, err := NewMoney(amount, currency)
    if err != nil {
        panic(err)
    }
    return m
}

// USD creates Money in US Dollars.
func USD(amount int64) Money {
    return MustMoney(amount, "USD")
}

func (m Money) Amount() int64    { return m.amount }
func (m Money) Currency() string { return m.currency }

// Add returns a new Money with the sum.
func (m Money) Add(other Money) (Money, error) {
    if m.currency != other.currency {
        return Money{}, errors.New("cannot add different currencies")
    }
    return Money{amount: m.amount + other.amount, currency: m.currency}, nil
}

// Subtract returns a new Money with the difference.
func (m Money) Subtract(other Money) (Money, error) {
    if m.currency != other.currency {
        return Money{}, errors.New("cannot subtract different currencies")
    }
    return Money{amount: m.amount - other.amount, currency: m.currency}, nil
}

// Multiply returns a new Money multiplied by factor.
func (m Money) Multiply(factor int) Money {
    return Money{amount: m.amount * int64(factor), currency: m.currency}
}

func (m Money) IsNegative() bool     { return m.amount < 0 }
func (m Money) IsNegativeOrZero() bool { return m.amount <= 0 }
func (m Money) IsPositive() bool     { return m.amount > 0 }
func (m Money) IsZero() bool         { return m.amount == 0 }

func (m Money) Abs() Money {
    if m.amount < 0 {
        return Money{amount: -m.amount, currency: m.currency}
    }
    return m
}

func (m Money) GreaterThan(other Money) bool {
    return m.amount > other.amount
}

func (m Money) Equals(other Money) bool {
    return m.amount == other.amount && m.currency == other.currency
}

func (m Money) String() string {
    dollars := m.amount / 100
    cents := m.amount % 100
    if cents < 0 {
        cents = -cents
    }
    sign := ""
    if m.amount < 0 {
        sign = "-"
    }
    return fmt.Sprintf("%s%d.%02d %s", sign, abs(dollars), cents, m.currency)
}
```

### Pattern 3: Enum-like Value Object

```go
// Status represents account status.
type Status struct {
    value string
}

var (
    StatusActive  = Status{value: "active"}
    StatusFrozen  = Status{value: "frozen"}
    StatusClosed  = Status{value: "closed"}
)

func ParseStatus(s string) (Status, error) {
    switch s {
    case "active":
        return StatusActive, nil
    case "frozen":
        return StatusFrozen, nil
    case "closed":
        return StatusClosed, nil
    default:
        return Status{}, fmt.Errorf("invalid status: %s", s)
    }
}

func (s Status) String() string { return s.value }

func (s Status) Equals(other Status) bool {
    return s.value == other.value
}

func (s Status) IsActive() bool { return s == StatusActive }
func (s Status) IsFrozen() bool { return s == StatusFrozen }
func (s Status) IsClosed() bool { return s == StatusClosed }
```

### Pattern 4: Range/Period Value Object

```go
// DateRange represents a date range.
type DateRange struct {
    start time.Time
    end   time.Time
}

func NewDateRange(start, end time.Time) (DateRange, error) {
    if end.Before(start) {
        return DateRange{}, errors.New("end date cannot be before start date")
    }
    return DateRange{start: start, end: end}, nil
}

func (r DateRange) Start() time.Time { return r.start }
func (r DateRange) End() time.Time   { return r.end }

func (r DateRange) Contains(t time.Time) bool {
    return !t.Before(r.start) && !t.After(r.end)
}

func (r DateRange) Overlaps(other DateRange) bool {
    return !r.end.Before(other.start) && !other.end.Before(r.start)
}

func (r DateRange) Duration() time.Duration {
    return r.end.Sub(r.start)
}

func (r DateRange) Equals(other DateRange) bool {
    return r.start.Equal(other.start) && r.end.Equal(other.end)
}
```

## Testing Value Objects

```go
func TestMoney_Add(t *testing.T) {
    m1 := USD(100)
    m2 := USD(50)

    result, err := m1.Add(m2)

    assert.NoError(t, err)
    assert.True(t, result.Equals(USD(150)))
}

func TestMoney_Add_DifferentCurrencies(t *testing.T) {
    usd := USD(100)
    eur := MustMoney(50, "EUR")

    _, err := usd.Add(eur)

    assert.Error(t, err)
}

func TestMoney_Immutability(t *testing.T) {
    original := USD(100)
    _ = original.Multiply(2)

    // Original unchanged
    assert.True(t, original.Equals(USD(100)))
}
```
