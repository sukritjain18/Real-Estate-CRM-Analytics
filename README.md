<h1 align="center">🏢 Real Estate CRM Analytics</h1>

<p align="center">
  Channel partner segmentation, sales funnel performance and conversion drivers, built in Power BI.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/DAX-0078D4?style=flat" alt="DAX">
  <img src="https://img.shields.io/badge/Power%20Query-217346?style=flat" alt="Power Query">
  <img src="https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white" alt="Excel">
</p>

---

## 📌 Overview

A resale property brokerage in Delhi NCR receives buyers through **channel partners (CPs)**, who are property brokers. This project cleans a CRM export, models it in Power BI and answers three questions:

- 🔻 Where does the funnel lose the most buyers, and why?
- 🤝 Which CPs should the team prioritise, coach or reactivate?
- 🛠️ What CRM changes would improve conversion and reduce forfeitures?

---

## 📊 Dashboard

| Page | What it shows |
|---|---|
| **Funnel Overview** | Scheduled → done → revisit → offer → booked → registered, plus forfeits and visit outcomes |
| **Conversion Drivers** | Conversion by locality and RM, feedback reasons, outcomes by token size |
| **CP Performance** | CP segments, visits vs conversion scatter, CP leaderboard |

---

## 🗂️ Data

The data is a fictional sample of a CRM export, provided in `CRM Sample Data.xlsx` with three sheets:

| Sheet | What it contains | Each row is |
|---|---|---|
| `Visits` | Site visit records: visit date and status, buyer feedback, offers, bookings, token paid and registration | One scheduled site visit |
| `CP_Master` | Details of each channel partner (broker): type, city, team size and experience | One channel partner |
| `Properties` | Listed properties: locality, configuration (such as 2BHK or 3BHK) and price | One property |

| File | What it contains | Each row is |
|---|---|---|
| `visits.csv` | Site visit records: visit date and status, buyer feedback, offers, bookings, token paid and registration | One scheduled site visit |
| `cp_master.csv` | Details of each channel partner (broker): type, city, team size and experience | One channel partner |
| `properties.csv` | Listed properties: locality, configuration (such as 2BHK or 3BHK) and price | One property |

---

## 🧹 Approach

**Data preparation (Power Query)**
- Removed 60 exact duplicate visit rows (2,770 → 2,710)
- Standardised locality capitalisation across 11 localities
- Labelled missing RM as "Unassigned" and missing feedback as "Not recorded"
- Added funnel flag columns, day-count columns and a token size band

**Model and measures (DAX)**
- `CP_Master` and `Properties` filter `Visits` through one-to-many relationships
- Measures for funnel stages, conversion and forfeit rates, and time to book

**CP segmentation.** Each CP falls into the first group it matches:

| Segment | Rule |
|---|---|
| 😴 Dormant | No visit since 24 Sep 2026 (60 days before the data ends), or none at all |
| ⚠️ High visits, low bookings | 20+ visits and under 3% conversion |
| ⚡ Fast closer | 2+ bookings, averaging 10 days or less to book |
| 💎 Hidden potential | Under 20 visits, 1+ booking, 15%+ conversion |
| ➖ Other | Everyone else |

---

## 📄 Detailed Analysis

For the full analysis, including CP profiling, funnel findings, data gaps and the five-point action plan with CRM changes, see `Analysis_Report.pdf`.

---

## 📁 Repository Structure

```
Real-Estate-CRM-Analytics/
├── README.md
├── Analysis_Dashboard.pbix
├── Analysis_Report.pdf
└── CRM Sample Data.xlsx
```

---

## 📝 Notes

- The data is a **fictional sample** created for an analyst assignment, not real company data.
- Impact figures in the report are planning targets built on stated assumptions, not forecasts.
- Revisit and CP-segment effects show association, not proven cause.

---

## 🛠️ Tools

Power BI · DAX · Power Query · Excel
