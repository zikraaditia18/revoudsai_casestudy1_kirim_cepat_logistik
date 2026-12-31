# kirim_cepat_delivery_events — data dictionary

**Source:** Kirim Cepat order-management export, last quarter (1 June – 30 August 2026, 13 weeks).
**Intended grain:** one row per delivery order.

| Column | Type | Meaning |
|---|---|---|
| order_id | text | Order identifier, intended to be unique per order |
| courier_partner | text | Third-party courier that handled the last mile: Antar Jaya, Kilat Express, Mitra Kirim |
| city | text | Operating city: Jakarta, Surabaya, Bandung, Medan (as entered by hub staff) |
| promised_time | datetime (YYYY-MM-DD HH:MM:SS, WIB) | Delivery time promised to the customer at checkout |
| actual_time | datetime (WIB) | Time the courier scanned the package as delivered. Blank if no delivery scan exists |
| distance_km | number | Route distance from hub to customer, km |
| package_type | text | Document, Small, Medium, Large |

**Definitions you will need to decide and state in your brief:**
- What counts as "on time"?
- How should orders without a delivery scan be treated?
- How do you identify the week an order belongs to?

The export has not been cleaned. Check the grain, the key and every column before trusting it.
