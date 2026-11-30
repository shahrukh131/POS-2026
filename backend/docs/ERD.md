# Entity-Relationship Diagram

Source of truth: [`prisma/schema/*.prisma`](../prisma/schema/) plus the hand-written CHECK constraints in
[`migrations/*_add_check_constraints`](../prisma/schema/migrations/20261120180812_add_check_constraints/migration.sql) and
[`migrations/*_add_outlet_code`](../prisma/schema/migrations/20261121090000_add_outlet_code/migration.sql).

PostgreSQL 16 · 8 tables · 1 enum. Column names are snake_case in the DB and camelCase in JS (Prisma `@map`).

```mermaid
erDiagram
    OUTLETS ||--o{ OUTLET_MENU_ITEMS : "has assigned"
    MENU_ITEMS ||--o{ OUTLET_MENU_ITEMS : "assigned to"
    OUTLET_MENU_ITEMS ||--o| INVENTORY : "stock for (composite FK)"
    OUTLETS ||--o| OUTLET_RECEIPT_COUNTERS : "numbers receipts"
    OUTLETS ||--o{ SALES : "makes"
    SALES ||--|{ SALE_ITEMS : "contains"
    MENU_ITEMS ||--o{ SALE_ITEMS : "sold as"
    OUTLETS ||--o{ INVENTORY_LOGS : "has"
    MENU_ITEMS ||--o{ INVENTORY_LOGS : "tracked in"
    SALES ||--o{ INVENTORY_LOGS : "causes"

    OUTLETS {
        int id PK
        varchar(100) name UK
        varchar(10) code UK "CHECK ^[A-Z]{2,10}$"
        varchar(255) location "nullable"
        timestamptz created_at
    }
    MENU_ITEMS {
        int id PK
        varchar(50) sku UK
        varchar(150) name
        decimal(10_2) base_price "CHECK >= 0"
        boolean is_active "default true"
        timestamptz created_at
    }
    OUTLET_MENU_ITEMS {
        int id PK
        int outlet_id FK "UK(outlet_id, menu_item_id)"
        int menu_item_id FK
        decimal(10_2) price_override "nullable, CHECK >= 0"
        boolean is_available "default true"
    }
    INVENTORY {
        int id PK
        int outlet_id FK "UK + composite FK -> outlet_menu_items"
        int menu_item_id FK
        int quantity "default 0, CHECK >= 0"
        timestamptz updated_at
    }
    OUTLET_RECEIPT_COUNTERS {
        int outlet_id PK "FK -> outlets"
        int last_number "default 0, CHECK >= 0"
    }
    SALES {
        int id PK
        int outlet_id FK "UK(outlet_id, receipt_number)"
        varchar(30) receipt_number "e.g. DHA-000001"
        uuid client_id UK "nullable, idempotency key"
        decimal(12_2) total_amount "CHECK >= 0"
        timestamptz created_at
    }
    SALE_ITEMS {
        int id PK
        int sale_id FK
        int menu_item_id FK
        int quantity "CHECK > 0"
        decimal(10_2) unit_price "price at time of sale"
        decimal(12_2) line_total
    }
    INVENTORY_LOGS {
        int id PK
        int outlet_id FK
        int menu_item_id FK
        enum change_type "RESTOCK | SALE | ADJUSTMENT"
        int quantity_change "+100 or -2"
        int balance_after
        int sale_id FK "nullable"
        varchar(255) note "nullable"
        timestamptz created_at
    }
```

> Mermaid doesn't allow commas in a type, so `decimal(10_2)` here means `DECIMAL(10,2)`.

## Foreign keys & delete behaviour

There are no DELETE endpoints. The rules below only matter for manual or DB-level changes.

| FK | References | On delete |
|---|---|---|
| `outlet_menu_items.outlet_id` | `outlets.id` | CASCADE |
| `outlet_menu_items.menu_item_id` | `menu_items.id` | CASCADE |
| `inventory (outlet_id, menu_item_id)` | `outlet_menu_items (outlet_id, menu_item_id)` | CASCADE |
| `outlet_receipt_counters.outlet_id` | `outlets.id` | CASCADE |
| `sales.outlet_id` | `outlets.id` | RESTRICT |
| `sale_items.sale_id` | `sales.id` | CASCADE |
| `sale_items.menu_item_id` | `menu_items.id` | RESTRICT |
| `inventory_logs.outlet_id` / `menu_item_id` | `outlets.id` / `menu_items.id` | RESTRICT |
| `inventory_logs.sale_id` | `sales.id` | SET NULL |

The **composite FK** on `inventory` means stock can exist only for an item that is assigned to that outlet (business rule 12).
`RESTRICT` on sales and logs keeps financial history from being removed by accident.

## CHECK constraints (hand-written SQL, invisible to Prisma)

| Constraint | Rule |
|---|---|
| `chk_inventory_qty_nonneg` | `inventory.quantity >= 0` (never negative stock) |
| `chk_base_price_nonneg` | `menu_items.base_price >= 0` |
| `chk_price_override_nonneg` | `outlet_menu_items.price_override IS NULL OR >= 0` |
| `chk_sale_qty_pos` | `sale_items.quantity > 0` |
| `chk_total_nonneg` | `sales.total_amount >= 0` |
| `chk_last_number_nonneg` | `outlet_receipt_counters.last_number >= 0` |
| `chk_outlet_code_format` | `outlets.code ~ '^[A-Z]{2,10}$'` |

A violation returns `409 CONSTRAINT_VIOLATION` with `details.constraint`.

## Unique keys & indexes

| Index | Serves |
|---|---|
| `outlets.name` UQ, `outlets.code` UQ | Duplicate checks; receipt prefix |
| `menu_items.sku` UQ | Duplicate check, lookup by SKU |
| `outlet_menu_items (outlet_id, menu_item_id)` UQ | Outlet menu (leading `outlet_id`), assignment lookup, composite FK target |
| `inventory (outlet_id, menu_item_id)` UQ | Stock read / atomic deduct |
| `inventory_logs (outlet_id, menu_item_id, created_at)` | Stock history, newest first |
| `sales (outlet_id, receipt_number)` UQ | Receipt uniqueness per outlet |
| `sales (outlet_id, created_at)` | Revenue report by outlet + date range |
| `sales.client_id` UQ | Offline-sync idempotency |
| `sale_items (sale_id)` | Load a sale's items |
| `sale_items (menu_item_id)` | Top-items aggregation |
