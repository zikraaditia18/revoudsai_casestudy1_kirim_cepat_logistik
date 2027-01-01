# Decision Brief — Kirim Cepat Courier Reliability

**Prepared for:** Head of Operations / COO, Kirim Cepat
**Date:** January 2027
**Analysis period:** 1 June to 30 August 2026 (13 weeks)
**Data:** 26,949 cleaned delivery records (from 27,387 raw)

---

## The Decision
Which courier should Kirim Cepat rely on, and where is delivery performance weak enough to act on, before committing to costly moves like switching partners or adding fleet?

## Success Metric
On-time rate = (number of on-time orders / number of orders with a delivery scan) × 100%, tracked per courier, per city, and per week. Orders without a delivery scan are excluded from the denominator.

## Key Findings

| Finding | Evidence |
|---|---|
| Kilat Express is the most reliable courier | 75.5% on-time (10,043 orders), vs Mitra Kirim 71.7% and Antar Jaya 69.8% |
| The Kilat vs Antar Jaya gap is real, not chance | Two-proportion z-test: z = 8.88, p < 0.0001, 95% CI +4.4 to +6.9 pp |
| The weakness is specific to Antar Jaya in Surabaya | Antar Jaya 58.6% in Surabaya vs 72 to 76% in other cities; Kilat stays at 75.5% in Surabaya |
| Performance is stable, not self-correcting | On-time rate held at 66 to 76% across all 13 weeks, no rising or falling trend |
| The whole system is weak | All couriers sit in the low to mid 70s: about 1 in 4 orders is late |

## Practical Size
If Antar Jaya matched Kilat's rate, about 542 of its 9,605 orders would have arrived on time instead of late over this 13-week period. The gap is 5.6 percentage points: real and meaningful, but not large enough to end a partnership outright.

## Recommendation
1. **Shift Antar Jaya's Surabaya volume to Kilat Express.** The highest-impact action: it moves the worst courier-city combination (58.6%) to a courier proven reliable there (75.5%).
2. **Have Antar Jaya review its Surabaya operation** (routing, hub, staffing), rather than ending the partnership, since Antar Jaya performs acceptably in other cities.
3. **Treat the system-wide ~25% late rate as a separate, broader issue** beyond courier choice.

## Re-check
- Re-check Surabaya's on-time rate one month after shifting volume, targeting the 72 to 76% seen in other cities.
- Escalate to a formal service review if Antar Jaya's Surabaya on-time rate stays below 65%.

## Limitations
Observational, synthetic data covering one 3-month period. It shows which courier-city combinations underperform, not why. On-time is defined strictly (no grace period), and cost, distance, and package type are not weighted. Numbers should be re-validated on real operational data before acting.

---
*Full analysis and code: see `notebooks/casestudy1_kirim_cepat_analysis.ipynb`.*
