# Inventory

Parts on hand, stored as simple tables — one file per category. Split
categories further only when needed. Owner workflow and checklists:
[`LLAMAS.md`](../LLAMAS.md).

| Category | File |
| --- | --- |
| Boards | [boards.md](boards.md) |
| Displays | [displays.md](displays.md) |
| Power | [power.md](power.md) |
| Parts | [parts.md](parts.md) |

## Columns

| Column | Meaning |
| --- | --- |
| `item` | snake_case item slug; put vendor name, SKU, and PID in `notes` |
| `qty` | Quantity on hand |
| `status` | e.g. available, in use, reserved, broken |
| `location` | Where the part is stored |
| `notes` | Variants, voltage, pin count, anything useful |
| `library` | Optional link to a library concept note |

Add rows as parts are acquired.
