# Malaysia Public Transport Ridership Dashboard

A Power BI dashboard and case study on daily public transport ridership in Malaysia. It tests where and when a transit operator should focus capacity: which modes carry the most riders, and how much demand drops at weekends.

![Dashboard overview](images/01_case_study.png)

## Business question

> Where and when should a Malaysian transit operator focus capacity and service planning: which modes carry the most riders, and how much does demand drop at weekends?

- **Decision-maker:** Head of Operations / Network Planning
- **Test window:** 1 Jan 2024 to 31 Mar 2026, using services that report for the whole window (excludes LRT Shah Alam)
- **Trend views:** four core rail lines (LRT Ampang, MRT Kajang, LRT Kelana Jaya, Monorail), 1 Jan 2019 to 31 Oct 2026

The question and decision rule were locked on 2026-11-30, before the analysis.

## Hypothesis and decision rule

Rail carries the majority of daily ridership and has a much higher weekday than weekend ridership. Bus ridership is lower and varies less across the week.

| Hypothesis is **supported** if all three hold | Hypothesis is **challenged** if any one holds |
|---|---|
| Rail holds more than 50% of total ridership | Rail share is 50% or lower |
| Rail weekday average is at least 1.5x its weekend average | Rail weekday/weekend ratio is below 1.5x |
| Bus weekday/weekend ratio is closer to 1.0 than rail's | Bus gap is as large as rail's |

## Key findings (test window)

| Test | Result | Outcome |
|---|---|---|
| Rail share of total ridership | 78.5% | Pass |
| Rail weekday/weekend ratio | 1.483 (1,034,194 weekday vs 697,202 weekend) | Fail (below 1.5x) |
| Bus weekday/weekend ratio | 1.345 (277,790 weekday vs 206,491 weekend) | Pass |

**Verdict: hypothesis challenged, narrowly.** The rail ratio misses the 1.5x threshold by about 0.017, and one failed criterion is enough under the locked rule.

**Recommendation: prioritise weekday peak capacity on rail.** Rail carries 78.5% of ridership, its weekday average is about 48% above its weekend average, and bus shows a smaller gap. No mode shows a case for shifting service toward weekends. Because the data holds daily totals only, confirm peak-hour demand before committing capacity.

## Dashboard pages

| Page | What it shows |
|---|---|
| Case Study | Business question, test window, decision rule, results and verdict |
| Case Study 2 | Recommendation, caution, limits and data source |
| Year-on-Year | Mode summary (share of ridership and weekday/weekend ratio, all services); annual totals with year-on-year and month-on-month change for the four core rail lines (LRT Ampang, LRT Kelana Jaya, MRT Kajang, KL Monorail); weekday vs weekend averages by mode |
| Trend: 7-Day Average | 7-day average daily ridership for the four core rail lines (LRT Ampang, LRT Kelana Jaya, MRT Kajang, KL Monorail), 1 Jan 2019 to 31 Oct 2026. These lines report for the whole period, so the trend is not distorted by new services entering the data |
| Trend: Bus vs Rail | 7-day average daily ridership for Bus and Rail, 1 Jan 2024 to 31 Oct 2026, excluding LRT Shah Alam. Starts in 2024 because every other service is reporting by then, so the lines are not distorted by new services entering the data |

![Year-on-Year page](images/03_year_on_year.png)
![7-day average trend](images/04_trend_7_day_average.png)
![Bus vs Rail trend](images/06_trend_bus_vs_rail.png)

## Data

- **Source:** "Daily Public Transport Ridership" (`ridership_headline`) on [data.gov.my]([DATASET URL]), published by Prasarana and KTMB, updated monthly
- **Licence:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Coverage:** 1 Jan 2019 to 31 Oct 2026 (2,861 daily rows), 14 services in a wide file (date plus one column per service)
- **Downloaded:** 2026-11-23

### When each service starts reporting

| Services | First reported |
|---|---|
| LRT Ampang, MRT Kajang, LRT Kelana Jaya, Monorail | 1 Jan 2019 |
| KTM ETS, KTM Intercity, KTM Komuter Utara | 15 Oct 2020 |
| Buses (RKL, RKN, RPN) | 1 Jan 2022 |
| MRT Putrajaya | 16 Jun 2022 |
| KTM Tebrau | 19 Jun 2022 |
| KTM Komuter | 10 Sep 2023 |
| LRT Shah Alam | 1 Apr 2026 (no data for 1-31 May 2026, cause unknown) |

## Data preparation (Power Query)

1. Loaded the CSV, promoted headers and set data types.
2. **Fixed a source error:** the row for 14 Jan 2019 was labelled 2019-01-01, creating a duplicate date. Dates were rebuilt from row order (`Date.AddDays(#date(2019,1,1), [Index])`) and the last date was verified as 31 Oct 2026.
3. Unpivoted the service columns into `date`, `Attribute`, `Value` (40,054 rows = 2,861 days x 14 services).
4. **Kept nulls as nulls.** A blank means "not reported", never zero. Reporting days are counted with a count of `Value`.
5. Built a `service_coverage_check` query (first date, last date and row count per service). It is not loaded to the model.

## Data model

| Table | Purpose |
|---|---|
| `ridership_daily` (fact) | Daily ridership per service: `date`, `Attribute` (service), `Value` |
| `service_lookup` (dimension) | `service_name`, `service_code`, `mode`, `mode_group`, `operator`, `region` |
| `date_table` (dimension) | Calculated table (1 Jan 2019 to 31 Dec 2026): `date`, `year`, `month_num`, `month_name`, `year_month`, `weekday_num`, `weekday_name`, `day_type` (Weekday/Weekend), `ytd_flag` |
| `_measures` | DAX measures |

It is a star schema with two active one-to-many relationships, each filtering from the dimension to the fact table in a single direction:

| From (many) | To (one) |
|---|---|
| `ridership_daily[Attribute]` | `service_lookup[service_code]` |
| `ridership_daily[date]` | `date_table[date]` |

![Data model](images/05_model_view.png)

**Key measures:** total ridership, average daily ridership, share of window, weekday and weekend averages, weekday/weekend ratio, MoM %, YoY % (including a Jan-Oct like-for-like version for 2026 year-to-date), 7-day moving average, reporting days.

## Design decisions

- Total ridership jumps when new services enter the data (Oct 2020, Jan 2022, Jun 2022, Sep 2023, Apr 2026). That is new reporting, not demand, so trend and growth views use the four core rail lines.
- 2026 totals cover Jan-Oct only, so the plain year-on-year figure for 2026 (-15.2%) compares a partial year with a full year. The like-for-like Jan-Oct comparison is +2.4%.
- Share by mode uses a fixed window (1 Jan 2024 to 31 Mar 2026) and excludes LRT Shah Alam.
- 2026 is year to date (Jan-Oct). Year-on-year comparisons use Jan-Oct against Jan-Oct, never a partial year against a full year.
- Weekend is defined as Saturday and Sunday (`day_type` in `date_table`). There is no public holiday flag, so a public holiday that falls on Monday to Friday counts as a weekday. This slightly lowers the weekday average and so slightly understates the weekday/weekend gap.
- `ytd_flag` in `date_table` marks dates up to the latest reporting day (31 Oct) in each year, so 2026 year-to-date is compared like for like with the same Jan-Oct span of earlier years.

## Limitations

1. Daily totals only: no station, hour or direction detail.
2. Services start reporting at different dates, so jumps in the total reflect new reporting, not demand.
3. LRT Shah Alam is not reported for 1-31 May 2026 (cause unknown). This falls after the test window, so it does not affect the 1.483 result.
4. Ridership counts trips, not unique people.
5. The 1.5x threshold was set before the analysis (locked 2026-11-30).

## Repository structure

```
.
├── 01_raw/          Source CSV (01_raw_ridership_headline_2026-11-23)
├── 03_dashboard/    my_transport_ridership_dashboard.pbix
├── 04_docs/         Project log and case study notes
├── 05_exports/      Exported PDF of the dashboard
├── images/          Screenshots used in this README
└── README.md
```

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows).
2. Open `03_dashboard/my_transport_ridership_dashboard.pbix`.
3. If Power BI cannot find the data, go to **Transform data > Data source settings** and point the source to `01_raw/01_raw_ridership_headline_2026-11-23.csv`.

[ADD: link to published report, if any]

## Credits and licence

- Data: Prasarana and KTMB via data.gov.my, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The data was filtered and analysed by me; all figures are my own calculations.
- Dashboard and documentation: no licence specified. The CC BY 4.0 licence above applies to the source data only.

## Author

Zurie Ismail | [LinkedIn](https://www.linkedin.com/in/zurie-i-8b1a36452) | [GitHub](https://github.com/zi-analytics)
