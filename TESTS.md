**English** | [Español](TESTS.es.md)

# 04 · Seven manual checks

**November 26, 2026 · Administrative console**  
I recorded these outputs during the original session. Names and dance styles are omitted. These are historical observations, not a new automated test run.

| Purchased | Remaining | Observed message |
| ---: | ---: | --- |
| 1 | 1 | Individual lesson pending |
| 1 | 0 | Individual lesson completed. Consider follow-up |
| 5 | 5 | Package has not started |
| 10 | 7 | Active package with seven lessons left |
| 15 | 2 | Early renewal reminder for staff |
| 20 | 1 | Last lesson reminder |
| 20 | 0 | Package complete. Ask about renewal |

## Where to resume

1. **Known issue.** The form accepted 20 as a dance style. Reject blank and numeric-only answers, then ask again.
2. **Input boundaries.** Check text instead of a number, an unsupported package, a negative balance and a balance above the purchase. Zero should remain valid.
3. **Two purchases.** A student has three lessons left and buys five. Eight is a valid combined balance even though it exceeds five. Decide how to store separate expiry dates and which credit to consume first.
4. **Reduce duplication.** Preserve the individual-lesson rule and replace repeated package branches with shared logic. Repeat all seven checks afterward.

---

[Overview](README.md) · [Design](DESIGN.md) · [Timeline](HISTORY.md) · [Python](PYTHON.md) · [Tests](TESTS.md)
