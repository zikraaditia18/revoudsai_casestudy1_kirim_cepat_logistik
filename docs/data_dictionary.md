# kirim_cepat_delivery_events — Data Dictionary

**Source:** Kirim Cepat order-management export, last quarter (1 June – 30 August 2026, 13 weeks).
**Intended grain:** one row per delivery order.

## Original columns

| Column | Type | Meaning |
|---|---|---|
| order_id | text | Order identifier, intended to be unique per order |
| courier_partner | text | Last-mile courier: Antar Jaya, Kilat Express, Mitra Kirim |
| city | text | Operating city: Jakarta, Surabaya, Bandung, Medan (as entered by hub staff) |
| promised_time | datetime (YYYY-MM-DD HH:MM:SS, WIB) | Delivery time promised to the customer at checkout |
| actual_time | datetime (WIB) | Time the courier scanned the package as delivered. Blank if no delivery scan exists |
| distance_km | number (float) | Route distance from hub to customer, km |
| package_type | text | Document, Small, Medium, Large |

## Derived columns (created during cleaning)

| Column | Type | Meaning |
|---|---|---|
| delivery_time_min | number | actual_time − promised_time, in minutes. Positive = late, negative/zero = on time |
| on_time | boolean | True if actual_time <= promised_time (Definition 1) |
| week | number | Week index (1–13) based on promised_time (Definition 3) |

## Key definitions
- **On time:** actual_time <= promised_time (strict).
- **Blank actual_time:** dropped from the on-time calculation (Definition 2).
- **Week assignment:** based on promised_time (Definition 3).
