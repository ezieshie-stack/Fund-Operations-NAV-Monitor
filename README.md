# Fund Operations NAV and Exceptions Monitor (Power BI)

A three-page Power BI report for a fund operations team. It answers three questions: is each fund's NAV published on
time, is it correct, and where are the exceptions coming from? Practice project on simulated data for 8 fictional funds.

![NAV Oversight page](docs/nav-oversight.png)

**Report:** [PDF of all three pages](Fund_Ops_Monitor.pdf) · [Power BI file](Fund_Ops_Monitor.pbix). The file opens in
Power BI Desktop (free) with the data already loaded. To refresh it, set the `DataFolder` parameter (Transform data,
Manage Parameters) to the folder holding the four CSV files from [data/](data/). There is no online version.

| Funds | Daily NAV rows | Exceptions | Corporate actions | Period |
|---|---|---|---|---|
| 8 (mutual, pooled, labour-sponsored) | 1,896 (237 business days each) | 767 | 60 | 1 Jan to 30 Nov 2026 |

## The problem

A fund accounting team publishes a net asset value (NAV) for every fund every business day, with a cut-off of 18:00.
A late NAV holds up unitholders and distributors. A wrong one means repricing. The team also works a daily queue of
exceptions (stale prices, cash breaks, missing trades and so on) and books corporate actions such as dividends and
splits. A manager needs to see in one place where things are slipping and which items to chase first.

## What I did

1. **Cleaned the data in Power Query.**
   - Made fund IDs match across files (trimmed spaces, upper case).
   - Removed 6 duplicate NAV rows (1,902 to 1,896).
   - Turned the impact column from text like "$4,079.08" into numbers.
   - Replaced 15 blank exception owners with "Unassigned", so those rows still count and show as unowned work.
   - Checked the result: every fund has 237 business days, and a left anti join found 0 rows without a matching fund.
2. **Built a star schema.** Fund and Date dimensions (a DAX date table, marked as the date table) and three fact
   tables: daily NAV, exceptions, corporate actions. 6 one-to-many relationships, single direction.
3. **Wrote the measures in DAX.** NAV is a balance, so it can't be added up across days. Latest NAV uses CALCULATE
   with LASTNONBLANK to take the last day in whatever period is shown. A NAV break is flagged when the published unit
   price differs from NAV divided by units by more than 1 basis point. The aged-exception measure counts open items
   more than 2 days old at a fixed snapshot date of 30 November 2026, the last day of the data, because the report is
   a point-in-time snapshot.
4. **Built three pages.**
   - **NAV Oversight:** headline cards, month-end NAV by fund type, breaks by fund, and a fund table with ranking,
     data bars and red, amber and green on-time colours.
   - **Exceptions:** cards, exceptions by month and by type, a fund-by-type heat map, and the open items list,
     oldest first.
   - **Fund Detail:** a drill-through page. Right-click any fund to see its daily unit price, its exceptions and
     its corporate actions.
5. **Checked every number** in the report against totals calculated straight from the clean source files.

## The result

| What the report shows | Evidence |
|---|---|
| NAV is mostly on time, but not always right | 95.6% of NAVs published by 18:00 (84 late of 1,896); 84 breaks over 1 basis point |
| The two smallest funds cause the most exceptions | The two labour-sponsored funds raise 338 of 767 exceptions (44%), though they are 2 of 8 funds and the smallest by NAV |
| June was the worst month | 113 exceptions in June, against 48 to 78 in every other month |
| Stale prices and cash breaks lead | Stale price 214, cash break 203, missing trade 166, corporate action not applied 98, FX rate difference 86 |
| Corporate actions are booked late too often | 78.3% booked on or before the effective date |
| There is a backlog to chase | 18 exceptions open at 30 November, 14 of them older than 2 days; the oldest was opened on 8 January |

**What I'd tell the team:** start with the two labour-sponsored funds and with stale prices, which together account for
most of the queue, and clear the 14 aged items first.

![Exceptions page](docs/exceptions.png)

![Fund Detail drill-through page](docs/fund-detail.png)

## Data

Simulated data for this practice project. All funds, managers, securities, people and figures are fictional. The raw
files in [data/](data/) include the problems the cleaning steps fix (mismatched IDs, duplicates, dollar signs in
numbers, blank owners).

| File | Rows | What it holds |
|---|---|---|
| funds.csv | 8 | Fund ID, name, type, manager, launch date |
| nav_daily.csv | 1,902 (1,896 after cleaning) | Daily NAV, units, published unit price, publish time |
| exceptions.csv | 767 | Type, severity, impact, opened and resolved times, owner, root cause, status |
| corporate_actions.csv | 60 | Security, action type, terms, effective date, booked date |

## My role

I built the whole report myself in Power BI Desktop: the Power Query cleaning, the data model, the DAX measures and
all three pages.

## Technical detail

**Model:** Funds and Date (dimensions); NAV, Exceptions and CorporateActions (facts). Calculated columns: Calc NAVPU,
Break Flag, Published Late.

**Measures (19):** NAV Rows, Total NAV, Latest NAV, Latest NAVPU, NAV MoM %, NAV Breaks, On-Time %, On-Time Colour,
Exceptions, Open Exceptions, Aged Open (over 2 days), Exceptions YTD, Total Impact, Avg Hours to Resolve,
% of Exceptions, High Severity %, CA Booked On Time %, Fund Rank by Exceptions, and Latest NAV ($), a display measure.
Four of these are in the model but not shown on a report page: NAV MoM %, Exceptions YTD, High Severity % and
CA Booked On Time %. The 78.3% corporate actions figure comes from the last of them.

```DAX
Latest NAV =
CALCULATE ( [Total NAV], LASTNONBLANK ( 'Date'[Date], [NAV Rows] ) )

Fund Rank by Exceptions =
RANKX ( ALL ( Funds ), [Exceptions] )
```

**Report features used:** synced slicers across pages, cross-filtering, conditional formatting (field-value colours,
data bars, gradient heat map), a visual-level filter (open items only), drill-through with a back button, and a
display measure so the card and the table can show NAV in different number formats.
