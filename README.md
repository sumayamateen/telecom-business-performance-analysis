# Telecom Business Performance Analysis: Five Questions for the Board

**PostgreSQL · Excel · Power BI** | Business simulation by DataSimHQ | Kilele Mobile, Kenya | Jan 2025 to Jun 2026

![Kilele Mobile Dashboard Summary](Power%20BI%20Dashboard/06_Board_Pack_Summary.png)
## Business problem
The Chief Commercial Officer needed to check five numbers before a board meeting: active subscribers, a new night bundle, failed wallet withdrawals, network capacity and a win-back campaign.

## Key findings
| Question | Finding |
|---|---|
| How many subscribers are really active? | **30,716, not 33,235.** 2,519 (7.6%) counted as active only because of free promo credits. |
| Did the night bundle add revenue? | **No sign that it did.** Adopters' average monthly spend fell 33% (KES 1,058 to 710) while non-adopters stayed near flat (561 to 549). |
| Why do Coast withdrawals fail on payday? | **18.4% fail for lack of agent float**, against 2.6% to 3.0% elsewhere. Coast sub-agents are capped at KES 30,000; other regions start at 60,000. |
| Is the Nyanza network fine? | **Not in Kisumu town.** All 24 live sites averaged above 95% busy-hour use (99.2% overall) in Jan–Jun 2026. The Nyanza average of 85.3% hides this. |
| Did the win-back campaign work? | **No measurable effect.** Contacted and holdout groups converted at 8.52% vs 8.53% (wave 1) and 8.49% vs 8.47% (wave 2). |

## Recommendations
1. Count a subscriber as active only after network use or customer payment in the last 90 days.
2. Review night bundle pricing before extending it to more customers.
3. Raise the Coast sub-agent float limit to at least KES 60,000, with a higher limit around payday.
4. Deliver the six overdue Kisumu sites (about 6,700 GB a day of design capacity).
5. Do not repeat the win-back offer. Test a redesigned one tied to a paid action, with a holdout group.

## Data and grain
40,000 sampled subscribers (a 1-in-275 sample) over 18 months. Money is in KES.

| Table | One row is |
|---|---|
| `subscribers` | one subscriber |
| `usage_monthly` | one subscriber in one month |
| `bundle_purchases` | one purchase |
| `kilelepay_transactions` | one wallet transaction |
| `site_daily` | one site on one day |

## Limitations
- Subscriber and money figures are sample figures, not scaled to the whole operator.
- Night bundle adopters chose themselves, so the spend drop is not proof of cause.
- Saturation and customer loss in Kisumu move together; this does not prove one caused the other.
- Some dashboard and workbook totals differ from the SQL figures because of different filters or definitions. The figures above come from SQL.
- Data is simulated, and the database is not included.

## Repository structure
```
sql/       six PostgreSQL scripts, numbered by question
excel/     five audit workbooks
powerbi/   dashboard export (PDF)
images/    dashboard and summary screenshots
```

## Dashboard pages

### **Active Subscriber Base**

![Active subscriber base](Power%20BI%20Dashboard/01_Subscriber_Active_Base.png)

### **Night Bundle Impact**

![Night bundle impact](Power%20BI%20Dashboard/02_Uski_Launch_Review.png)

### **Agent Float Failures**

![Agent float failures](Power%20BI%20Dashboard/03_Kilelepay_Liquidity_Audit.png)

### **Network Audit**

![Network Audit](Power%20BI%20Dashboard/04_Kisumu_Network_Audit.png)

### **Win-back Campaign**

![Win-back campaign](Power%20BI%20Dashboardd/05_Rudi_Nyumbani_Campaign.png)

[Full dashboard PDF](Power%20BI%20Dashboard/Board_Pack_Dashboard_2026-06-30.pdf)
