# Entity Template

Use this template when generating Go code for Entities (non-root entities within an aggregate).

## Template

```go
package <boundedcontext>

import (
    "time"
)

// <Name> represents <description> within the <Parent>Aggregate.
// This is a child entity, accessed only through the aggregate root.
type <Name> struct {
    id   <Name>ID
    // entity fields

    createdAt time.Time
    updatedAt time.Time
}

// New<Name> creates a new <Name> entity.
// Called internally by the aggregate root.
func New<Name>(id <Name>ID /* params */) (*<Name>, error) {
    // Validate entity-level rules
    // Note: Aggregate-level invariants are checked by the aggregate root

    return &<Name>{
        id:        id,
        createdAt: time.Now(),
        updatedAt: time.Now(),
    }, nil
}

// Reconstitute<Name> reconstructs an entity from persistence.
func Reconstitute<Name>(
    id <Name>ID,
    /* all fields */
    createdAt time.Time,
    updatedAt time.Time,
) *<Name> {
    return &<Name>{
        id:        id,
        createdAt: createdAt,
        updatedAt: updatedAt,
    }
}

// ID returns the entity identifier.
func (e *<Name>) ID() <Name>ID {
    return e.id
}

// --- Getters ---

// <Field> returns the <field description>.
func (e *<Name>) <Field>() <Type> {
    return e.field
}

// --- Domain Methods ---

// <Method> performs <description>.
func (e *<Name>) <Method>(/* params */) error {
    // Validate entity-level rules
    // Perform state change

    e.updatedAt = time.Now()
    return nil
}

// --- Equality ---

// Equals checks if two entities have the same identity.
// Entities are equal if they have the same ID, regardless of other attributes.
func (e *<Name>) Equals(other *<Name>) bool {
    if other == nil {
        return false
    }
    return e.id == other.id
}
```

## Key Differences from Aggregate Root

| Aspect | Aggregate Root | Child Entity |
|--------|----------------|--------------|
| Accessibility | Public, external access | Internal, via aggregate only |
| Invariants | Enforces aggregate invariants | May have entity-level rules |
| Persistence | Saved directly | Saved with aggregate |
| Identity | Global identity | Identity within aggregate |
| Domain Events | Raises events | Typically doesn't raise events |

## Usage Guidelines

### Access Pattern
Child entities should be:
- Created by aggregate root methods
- Accessed through aggregate root getters (return copies)
- Modified through aggregate root methods

```go
// ✅ Correct: Access through aggregate
order.LineItems()  // Returns copy
order.AddLineItem(item)
order.RemoveLineItem(itemID)

// ❌ Wrong: Direct entity modification
item := order.LineItems()[0]
item.UpdateQuantity(5)  // Changes won't persist correctly
```

### Identity Scope
Entity ID is unique within the aggregate, not globally:

```go
// LineItemID is unique within an Order
type LineItemID struct {
    value int  // Sequential within order: 1, 2, 3...
}

// Or globally unique if needed
type LineItemID struct {
    value uuid.UUID
}
```

## Example: OrderLineItem Entity

```go
package orders

import (
    "errors"
    "time"
)

var (
    ErrInvalidQuantity = errors.New("quantity must be positive")
)

// OrderLineItem represents a line item within an Order aggregate.
// Identity: Unique within the order by LineItemID.
type OrderLineItem struct {
    id        LineItemID
    productID ProductID
    quantity  int
    unitPrice Money

    createdAt time.Time
    updatedAt time.Time
}

// NewOrderLineItem creates a new order line item.
func NewOrderLineItem(id LineItemID, productID ProductID, quantity int, unitPrice Money) (*OrderLineItem, error) {
    if quantity <= 0 {
        return nil, ErrInvalidQuantity
    }

    return &OrderLineItem{
        id:        id,
        productID: productID,
        quantity:  quantity,
        unitPrice: unitPrice,
        createdAt: time.Now(),
        updatedAt: time.Now(),
    }, nil
}

// ReconstituteOrderLineItem rebuilds from persistence.
func ReconstituteOrderLineItem(
    id LineItemID,
    productID ProductID,
    quantity int,
    unitPrice Money,
    createdAt time.Time,
    updatedAt time.Time,
) *OrderLineItem {
    return &OrderLineItem{
        id:        id,
        productID: productID,
        quantity:  quantity,
        unitPrice: unitPrice,
        createdAt: createdAt,
        updatedAt: updatedAt,
    }
}

func (li *OrderLineItem) ID() LineItemID       { return li.id }
func (li *OrderLineItem) ProductID() ProductID { return li.productID }
func (li *OrderLineItem) Quantity() int        { return li.quantity }
func (li *OrderLineItem) UnitPrice() Money     { return li.unitPrice }

// Total calculates the line item total.
func (li *OrderLineItem) Total() Money {
    return li.unitPrice.Multiply(li.quantity)
}

// UpdateQuantity changes the quantity.
// Note: Should be called through OrderAggregate.UpdateLineItemQuantity()
func (li *OrderLineItem) UpdateQuantity(quantity int) error {
    if quantity <= 0 {
        return ErrInvalidQuantity
    }
    li.quantity = quantity
    li.updatedAt = time.Now()
    return nil
}

// Equals checks identity equality.
func (li *OrderLineItem) Equals(other *OrderLineItem) bool {
    if other == nil {
        return false
    }
    return li.id == other.id
}
```

## Example: Holder Entity (Account context)

```go
package accounts

import (
    "time"
)

// Role represents the holder's role in an account.
type Role string

const (
    RoleOwner    Role = "owner"
    RoleOperator Role = "operator"
    RoleViewer   Role = "viewer"
)

// Holder represents a person who has access to an account.
type Holder struct {
    id     HolderID
    userID UserID  // Reference to User aggregate (ID only!)
    role   Role

    addedAt time.Time
}

// NewHolder creates a new account holder.
func NewHolder(id HolderID, userID UserID, role Role) *Holder {
    return &Holder{
        id:      id,
        userID:  userID,
        role:    role,
        addedAt: time.Now(),
    }
}

func (h *Holder) ID() HolderID   { return h.id }
func (h *Holder) UserID() UserID { return h.userID }
func (h *Holder) Role() Role     { return h.role }
func (h *Holder) AddedAt() time.Time { return h.addedAt }

// ChangeRole updates the holder's role.
// Note: Call through AccountAggregate.ChangeHolderRole()
func (h *Holder) ChangeRole(newRole Role) {
    h.role = newRole
}

func (h *Holder) Equals(other *Holder) bool {
    if other == nil {
        return false
    }
    return h.id == other.id
}
```
