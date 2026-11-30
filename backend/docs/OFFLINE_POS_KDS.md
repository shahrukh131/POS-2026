# Offline POS & KDS (design)

> **Status: design only.** The server side that this design relies on already exists: `sales.client_id` (UUID, UNIQUE), and
> `POST /api/outlets/:outletId/sales` returns **200 with the existing sale** when a `clientId` is re-sent, or
> **409 `CLIENT_ID_CONFLICT`** when another outlet already used it. The web POS already sends a `clientId` and reuses it on
> retry (see `frontend/FRONTEND_README.md`). The rest of this document is not built.

Related: [SCALING_AND_EVOLUTION.md](SCALING_AND_EVOLUTION.md) · [BUSINESS_RULES.md](BUSINESS_RULES.md) (rules 20, 25–28)

---

## 1. Goals

| Goal | How |
|---|---|
| Keep selling with no internet | Local menu cache + local sale queue |
| Never create a sale twice on sync | Client-generated `clientId` UUID per sale; the server is idempotent on it |
| Kitchen keeps working offline | POS ↔ KDS over the outlet LAN, with no cloud dependency |
| HQ stays the source of truth | Menu, prices and assignments come only from HQ. Sales flow up |

## 2. Local storage on the POS (IndexedDB)

| Store | Content | Refreshed |
|---|---|---|
| `menu` | `GET /api/outlets/:id/menu` result (items, effective price, stock estimate), plus `fetchedAt` | On start, every few minutes online, and after a sync |
| `outbox` | Pending sales `{ clientId, items, createdAtLocal, localReceipt, status, attempts, lastError }` | Written at checkout, removed on server ack |
| `sales` | Acked sales with the server `receiptNumber` (receipt reprint, shift totals) | On ack |
| `meta` | `terminalId`, last sync time, reserved receipt block (§4) | — |

Checkout while offline:
1. Validate against the cached menu (item present, price from cache).
2. Generate `clientId = crypto.randomUUID()` and write the sale to `outbox` **before** printing. The write is durable even if
   the tab closes.
3. Decrement the local stock estimate (only for UI, so the cashier sees "low/out").
4. Print a provisional receipt (§4) and send the order to the KDS (§6).

## 3. Sync

- A background loop (Service Worker / `online` event / timer) sends `outbox` entries **in FIFO order, one at a time**:
  `POST /api/outlets/:outletId/sales { clientId, items }`.
- Retry with exponential backoff + jitter on network errors and 5xx. The **same `clientId`** is reused for every retry, so the
  server can never create a second sale.

| Server response | POS action |
|---|---|
| **201** | Created. Store `receiptNumber`, drop from outbox |
| **200** | Already created earlier (the ack was lost). Same as 201 |
| **409 `INSUFFICIENT_STOCK`** | Conflict (§5). Move to `needsReview`, keep the sale locally, alert the manager |
| **400 `ITEM_NOT_SELLABLE`** / **404 `NOT_ASSIGNED`** | Menu changed while offline (§5). Move to `needsReview` |
| **409 `CLIENT_ID_CONFLICT`** | Should not happen with random UUIDs. Log and alert |
| 5xx / network | Keep in outbox, back off |

After a sync, re-fetch the menu to correct the local stock estimate.

## 4. Receipt numbers offline

Today's receipt numbers (`DHA-000001`) are issued by the server inside the sale transaction, gapless per outlet. Offline, the
POS can't get one. There are two options:

| Option | Format | Trade-off |
|---|---|---|
| **A. Per-terminal provisional number** (recommended) | `DHA-T1-000123` printed offline. The server number is assigned on sync and both are stored | Simple. The customer receipt differs from the final number (needs a `provisional_receipt` column) |
| B. Reserved block | While online the terminal reserves e.g. 500 numbers from the outlet counter | Final numbers can be printed offline, but unused numbers in a block leave gaps (breaks today's "gapless" rule) |

## 5. Conflict handling

| Conflict | Policy |
|---|---|
| **Price changed** at HQ while offline | Today the server prices each sale itself (rule 21). For offline sync, extend the request with the price the customer **paid**, and record it. The server checks it against the price valid at `createdAtLocal` and flags differences for review, not rejection |
| **Item deactivated / unassigned** while offline | The sale really happened. Accept it on an "offline sync" path that records it and flags it, instead of the online 400/404 |
| **Not enough stock** on sync | Online, rule 20 rejects short sales. Offline, the food was already served, so rejecting the sale would lose revenue data. Accept it, let stock go to 0 (a CHECK keeps it ≥ 0), record the shortfall in an `ADJUSTMENT`/`OFFLINE_SHORTFALL` log, and alert HQ. This is a deliberate trade-off: the online path stays strict, the offline path records reality |
| **Duplicate send** | Handled by `clientId` (200 replay) |
| **Clock skew** | Store both `createdAtLocal` and server `created_at`. Reports use the local time for offline sales |

The tolerant paths (price, deactivated, shortfall) would be a separate endpoint or an `offline: true` flag, so the strict
online rules stay unchanged.

## 6. POS ↔ KDS while offline

```
 ┌──────────┐   WebSocket (LAN)   ┌──────────────┐   WebSocket   ┌──────────┐
 │  POS 1   │ ───────────────────▶│  Outlet hub  │──────────────▶│  KDS     │
 │  POS 2   │ ◀─── ack / status ──│ (POS host or │◀── bump/ready─│ (kitchen)│
 └──────────┘                     │  edge box)   │               └──────────┘
                                  └──────┬───────┘
                                         │ when internet is back
                                         ▼
                                    HQ API (sync)
```

- **Hub**: a small Node process on the main POS machine or a Raspberry Pi-class edge box. It runs a WebSocket server (or MQTT
  broker) on the LAN and is found by mDNS (`fnb-hub.local`) or a static IP.
- **Events**: `order.created { clientId, items, table, note }`, `order.status { clientId, status: ACCEPTED|COOKING|READY|SERVED }`.
  `clientId` is the order ID end to end.
- **Delivery**: the hub writes every event to a local log (SQLite) before broadcasting. The KDS **acks** each event. On
  reconnect, the KDS sends its last seen sequence number and the hub **replays** what it missed. Handlers are idempotent by
  `clientId` + status.
- **No internet needed** between POS and KDS. When the internet returns, the hub (or each POS) syncs sales through §3. Kitchen
  timing events can be uploaded for reporting later.
- Online, the same flow works. Optionally, the cloud fans `SaleCreated` out to the KDS, but the LAN path stays primary so
  internet blips never stop the kitchen.

## 7. What the server would need (not built)

1. An offline-sync variant of create-sale (`offline: true`, `createdAtLocal`, `paidUnitPrice`, `provisionalReceipt`) with the
   tolerant rules in §5.
2. A `needs_review` flag on sales and a HQ view for flagged sales.
3. Optional `POST /api/outlets/:outletId/sales/batch` that takes up to N outbox entries, each still idempotent by `clientId`.
