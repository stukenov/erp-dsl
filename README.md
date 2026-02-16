# ERP DSL - Domain-Specific Language for ERP Systems

A domain-specific language (DSL) specification and reference implementation for describing Enterprise Resource Planning (ERP) systems. This project enables business analysts and developers to define data models, UI, and business logic in a single, readable format.

## Overview

ERP DSL is a minimal, declarative language that allows you to:
- Define entities and relationships
- Specify business logic and workflows
- Describe UI forms and views
- Configure roles and access control
- Generate implementation artifacts from specifications

## Features

- **Entity Definitions**: Rich data modeling with types, constraints, and relationships
- **Workflow Engine**: State machine definitions for business processes
- **UI Specification**: Form and list view declarations
- **Security Model**: Role-based access control (RBAC)
- **Modular Structure**: Include files and convention packs
- **i18n Support**: Built-in internationalization
- **Calculated Fields**: Derived values and business rules

## Project Structure

```
.
├── .cursorrules          # DSL specification document
├── crm/                  # CRM module examples
│   ├── accounts/
│   ├── cpq/              # Configure-Price-Quote
│   ├── email/
│   ├── governance/
│   ├── leads/
│   ├── lifecycle/
│   ├── pipeline/
│   └── reporting/
├── finance/              # Finance module examples
│   ├── ap/               # Accounts Payable
│   ├── ar/               # Accounts Receivable
│   ├── einvoice/
│   ├── gl/               # General Ledger
│   ├── grc/              # Governance, Risk, Compliance
│   ├── reporting/
│   └── treasury/
├── hr/                   # Human Resources module
├── inventory/            # Inventory management
├── procurement/          # Procurement module
└── *.erp                 # Module definition files
```

## Language Syntax

### Basic Entity Definition

```erp
entity Customer {
  doc = "Customer master data"
  pk = id

  code  : Code(max=16, unique)
  name  : Text(1..200, required, i18n)
  email : Email(unique)
  phone : Phone?
  tier  : Enum[Regular,VIP,Blocked] = Regular

  created_at : DateTime(auto_create)
  updated_at : DateTime(auto_update)
}
```

### Relationships

```erp
entity Order {
  number   : Code(auto_seq="ORD-{YYYY}-{####}")
  customer : Customer(1)           # Required foreign key
  lines    : OrderLine*            # One-to-many
  total    : Money(calc=sum(lines.amount))
  status   : Enum[Draft,Confirmed,Shipped] = Draft
}

entity OrderLine {
  order   : Order(1, backref=lines, cascade)
  product : Product(1)
  qty     : Decimal(12,3)
  price   : Money
  amount  : Money(calc=qty*price)
}
```

### Actions and Workflows

```erp
action ConfirmOrder(order: Order) when order.status == Draft {
  order.status = Confirmed
  emit Event.OrderConfirmed(order.id)
}

workflow OrderLifecycle for Order initial=Draft {
  Draft     -> Confirmed  on ConfirmOrder()
  Confirmed -> Shipped    after 2days if stock.available
  Shipped   -> Billed     on CreateInvoice()
}
```

### UI Definitions

```erp
form CustomerForm for Customer layout=2col {
  group "Basic Information" {
    code, name, email, phone
  }
  group "Classification" collapsible {
    tier, tags
  }
}

list CustomerList columns={code,name,email,tier}
     filters={tier,tags}
     sort=name asc
     page=50
```

### Security Model

```erp
role Sales  grants rcu on Customer,Order,OrderLine except fields tags
role Viewer grants r   on *

policy Customer.email mask='***@***' for role Sales
```

## Module Examples

This repository includes complete module specifications for:

### CRM (Customer Relationship Management)
- **Leads**: Lead capture and qualification
- **Pipeline**: Sales opportunity management
- **Accounts**: Customer account management
- **CPQ**: Configure-Price-Quote workflows
- **Email**: Email marketing integration
- **Lifecycle**: Customer lifecycle management
- **Reporting**: CRM analytics and dashboards
- **Governance**: Compliance and audit trails

### Finance
- **GL**: General Ledger
- **AP/AR**: Accounts Payable/Receivable
- **Treasury**: Cash flow management
- **E-Invoice**: Electronic invoicing
- **GRC**: Governance, Risk, Compliance
- **Reporting**: Financial statements

### HR (Human Resources)
- Employee records
- Payroll integration
- Time tracking
- Performance management

### Inventory
- Stock management
- Warehouse operations
- Lot/serial tracking

### Procurement
- Purchase requisitions
- Vendor management
- Purchase orders

## Data Types

### Built-in Types
- `Text`, `Int`, `Decimal(p,s)`, `Bool`
- `Date`, `DateTime`, `Money(currency?)`
- `Json`, `Code`, `Enum[...]`

### Semantic Types (from packs)
- `Email`, `Phone`, `Address`
- `IIN`, `BIN` (Kazakhstan identifiers)
- `IBAN`, `BIC`

## File Organization

Recommended structure for large projects:
- `domain.erp` - Entities and relations
- `ui.erp` - Forms and screens
- `logic.erp` - Actions and workflows
- `security.erp` - Roles and ACL
- `integration.erp` - External integrations

For MVP, all can be in one `.erp` file.

## Convention Packs

Packs provide reusable types and rules:
```erp
use pack Base.v1, CRM.v2025, GDPR.v1, ML.v1
```

Available packs:
- `Base.v1` - Core types and utilities
- `CRM.v2025` - CRM-specific entities
- `Accounting.v2025` - Financial types
- `GDPR.v1` - Privacy compliance
- `ML.v1` - Machine learning integration

## Implementation Notes

This repository contains the **specification and examples** of the ERP DSL.

To use these definitions:
1. Parse `.erp` files using a parser (to be implemented)
2. Generate target artifacts (SQL schemas, REST APIs, UI components)
3. Use the generated code in your application

Potential generation targets:
- Database schemas (PostgreSQL, MySQL)
- Backend APIs (Python/FastAPI, Node.js, Go)
- Frontend UIs (React, Vue, Angular)
- Documentation (Markdown, OpenAPI specs)

## Language Specification

See `.cursorrules` file for the complete EBNF grammar and language specification.

## Examples

### Complete Minimal Example

```erp
erp DemoERP 0.1
use pack Base.v1, Accounting.v2025

module Sales {
  entity Customer {
    code  : Code(max=16, unique)
    name  : Text(1..200, required)
    email : Email(unique)
  }

  entity Order {
    number   : Code(auto_seq="ORD-{YYYY}-{####}")
    customer : Customer(1)
    status   : Enum[Draft,Confirmed] = Draft
  }

  action ConfirmOrder(order: Order) when order.status==Draft {
    order.status = Confirmed
  }
}
```

## Use Cases

- **Rapid Prototyping**: Quickly define ERP modules for validation
- **Documentation**: Self-documenting business logic
- **Code Generation**: Generate full-stack applications
- **Business Analysis**: Communication tool between business and tech teams
- **Multi-tenant SaaS**: Define customizations per tenant

## Roadmap

- [ ] Parser implementation
- [ ] Code generators (SQL, API, UI)
- [ ] VSCode syntax highlighting
- [ ] Validation tools
- [ ] Runtime interpreter
- [ ] Migration tools

## License

MIT License - Copyright (c) 2025 Saken Tukenov

## Contributing

Contributions welcome! This is an experimental DSL project. Feel free to:
- Propose syntax improvements
- Add more module examples
- Implement parsers and generators
- Report issues or suggest features

## Related Projects

- Domain-Driven Design (DDD)
- Model-Driven Architecture (MDA)
- Low-code/No-code platforms
