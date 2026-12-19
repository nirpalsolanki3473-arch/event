# Event Management Data Analysis

An end-to-end data analytics portfolio project that explores event operations, ticket bookings, attendee activity, venue performance, and payment transactions using **MySQL** and **Power BI**.

The project uses a relational event-management database and an interactive two-page Power BI report to turn operational records into business-focused metrics.

---

## Table of Contents

- [Project Overview](#project-overview)
- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Tools and Technologies](#tools-and-technologies)
- [Database Structure](#database-structure)
- [Dataset Information](#dataset-information)
- [SQL Analysis](#sql-analysis)
- [Power BI Dashboard](#power-bi-dashboard)
- [Key Metrics](#key-metrics)
- [Business Questions](#business-questions)
- [Insights and Interpretation](#insights-and-interpretation)
- [How to Run the Project](#how-to-run-the-project)
- [Repository Structure](#repository-structure)
- [Skills Demonstrated](#skills-demonstrated)
- [Limitations and Future Improvements](#limitations-and-future-improvements)

---

## Project Overview

Event organizers need to understand how their events are performing, how many tickets are being booked, which venues are attracting activity, and how payments are progressing.

This project analyzes an event-management dataset containing information about:

- Events and their schedules
- Venues and venue capacities
- Event organizers
- Attendees
- Ticket bookings and booking statuses
- Payment amounts, dates, and payment statuses

The data is stored in a relational MySQL database. SQL is used to retrieve, join, aggregate, and analyze the data. Power BI is used to present important metrics and trends through an interactive report.

## Business Problem

An event-management business may have operational data spread across events, venues, attendees, tickets, and payments. Without combining these records, it can be difficult to answer questions such as:

- Which events have the highest booking activity?
- Which venues have the highest ticket activity?
- How much revenue has been recorded from paid transactions?
- How many bookings are booked, pending, or cancelled?
- How are payment amounts changing over time?
- Which organizers generate the highest paid revenue?
- How much of the available event seating capacity is occupied?

The goal of this project is to use SQL and Power BI to make these questions easier to investigate.

## Project Objectives

1. Design and work with a relational database for event operations.
2. Connect related records using primary keys and foreign keys.
3. Analyze ticket bookings and booking statuses.
4. Examine payment amounts and payment statuses.
5. Compare event and venue performance.
6. Calculate operational KPIs using Power BI measures.
7. Build an interactive two-page dashboard with slicers and multiple visual types.
8. Practice translating business questions into SQL queries and dashboard metrics.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| MySQL 8 | Relational database and SQL analysis |
| MySQL Workbench | Database creation, query execution, and validation |
| SQL | Joins, aggregations, subqueries, window functions, CASE expressions, and date functions |
| Microsoft Power BI | Data modelling, DAX measures, visualizations, and interactive reporting |
| DAX | KPI and calculated-measure logic in Power BI |

---

## Database Structure

The database is named `prf_expanded` and contains six related tables.

| Table | Description | Important columns |
|---|---|---|
| `venues` | Stores venue details and capacity | `venueid`, `venuename`, `venuelocation`, `capacity` |
| `organizer` | Stores event organizer information | `organizerid`, `organizername`, `contactemail`, `phonenumber` |
| `attendees` | Stores attendee information | `attendeeid`, `name`, `email`, `phonenumber` |
| `events` | Stores event details, dates, prices, and seat information | `eventid`, `eventname`, `eventdate`, `venueid`, `organizerid`, `ticketprice`, `totalseats`, `availableseats` |
| `tickets` | Stores ticket bookings and booking status | `ticketid`, `eventid`, `attendeeid`, `bookingdate`, `status` |
| `payments` | Stores payment transactions | `paymentid`, `ticketid`, `amountpaid`, `payments_status`, `paymentdate` |

### Table Relationships

- One venue can host multiple events.
- One organizer can manage multiple events.
- One event can have multiple ticket records.
- One attendee can make multiple ticket bookings.
- A ticket can be associated with a payment record.

The SQL schema defines primary keys and foreign-key relationships. Several foreign keys use `ON DELETE SET NULL`.

**Simplified relationship flow:**

`venues` → `events` ← `organizer`

`events` → `tickets` ← `attendees`

`tickets` → `payments`

---

## Dataset Information

The SQL script includes initial sample records followed by a larger synthetic-data expansion for portfolio analysis.

| Table | Target records |
|---|---:|
| Venues | 30 |
| Organizers | 25 |
| Attendees | 2,000 |
| Events | 300 |
| Tickets | 5,000 |
| Payments | 5,000 |

These are the target counts stated in the SQL script. Run the final row-count verification queries in MySQL to confirm the actual counts.

### Data Note

The expanded records are **synthetic practice data**, not verified real-world company transactions. Findings from this dataset should therefore be treated as illustrative.

---

## SQL Analysis

The SQL file covers database creation, data insertion, data modification, relational querying, and business-oriented analysis.

### SQL Concepts Used

- Database and table creation
- Primary keys and foreign keys
- `INSERT`, `UPDATE`, and `DELETE`
- `SELECT`, `WHERE`, `ORDER BY`, and `LIMIT`
- Filtering with `AND`, `OR`, `BETWEEN`, and `IN`
- Pattern matching and text functions
- Aggregate functions such as `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX`
- `GROUP BY` and `HAVING`
- `INNER JOIN`, `LEFT JOIN`, and `RIGHT JOIN`
- `UNION`
- Subqueries and nested queries
- `CASE` expressions
- Window functions including `RANK()` and cumulative calculations
- Date functions including `MONTH()`, `DATEDIFF()`, and `DATE_FORMAT()`
- Null handling with `COALESCE()`
- Table constraints

### Examples of Business Analysis Performed

1. Find events and venues in a selected location.
2. Identify highly booked events.
3. Find attendees with recent bookings.
4. Compare event seat availability with total capacity.
5. Identify bookings with pending payment status.
6. Count attendees or tickets for each event.
7. Calculate payment totals by event.
8. Find events with attendance above the average event-level total.
9. Identify attendees who booked more than one event.
10. Identify organizers managing multiple events.
11. Rank events by payment amount.
12. Calculate cumulative attendee totals across events.
13. Categorize events by remaining seat availability using `CASE`.
14. Categorize payment records by payment status.
15. Verify the final number of records in each table.

---

## Power BI Dashboard

The Power BI report contains two pages designed to provide an overview of event operations, followed by a more detailed financial and venue performance analysis.

### Page 1 — Event & Booking Overview

This page focuses on event activity, attendee and ticket counts, booking status, and payment trends.

**KPI Cards**
- Total Attendees
- Total Events
- Total Tickets
- Total Recorded Payment Amount

**Visuals**
- Ticket Booking Status — Donut Chart
- Monthly Revenue / Payment Amount Trend — Line Chart
- Revenue by City — Clustered Column Chart
- Top 10 Events by Ticket Bookings — Clustered Bar Chart

**Slicers**
- Ticket Status
- Payment Status
- Event Month

### Page 2 — Revenue & Venue Performance

This page focuses on payment performance, organizer contribution, venue activity, and seat occupancy.

**KPI Cards and Metrics**
- Average Ticket Price
- Paid Revenue
- Booked Seats
- Total Payments
- Refunded Amount
- Seat Occupancy versus an 80% target

**Visuals**
- Revenue by Organizer — Clustered Column Chart
- Payment Status — Pie Chart
- Tickets by Venue — Clustered Bar Chart
- Seat Occupancy versus 80% Target — Gauge

**Slicers**
- Event Month
- Venue Name
- Event Name

### Interactivity

The report includes slicers so users can explore the report by event month, venue, event, ticket status, and payment status, depending on the page.

Use the slicers to investigate how the displayed KPIs and charts change under different selections.

### Dashboard Screenshots

#### Page 1 — Event & Booking Overview

![Event and Booking Overview Dashboard](https://raw.githubusercontent.com/nirpalsolanki3473-arch/event/main/Screenshot%202026-12-18%20152550.png)

[View screenshot on GitHub](https://github.com/nirpalsolanki3473-arch/event/blob/main/Screenshot%202026-12-18%20152550.png)

#### Page 2 — Revenue & Venue Performance

![Revenue and Venue Performance Dashboard](https://raw.githubusercontent.com/nirpalsolanki3473-arch/event/main/Screenshot%202026-12-19%20152952.png)

[View screenshot on GitHub](https://github.com/nirpalsolanki3473-arch/event/blob/main/Screenshot%202026-12-19%20152952.png)

---

## Key Metrics

| Metric | What it represents |
|---|---|
| Total Events | Count of event records |
| Total Attendees | Count of attendee records |
| Total Tickets | Count of ticket records |
| Paid Revenue | Payment amount associated with paid transactions |
| Refunded Amount | Payment amount associated with refunded transactions, as defined by the report measure |
| Total Payments | Payment transaction count or total, according to the report measure definition |
| Average Ticket Price | Average event ticket price |
| Seat Occupancy % | Occupied seats compared with total seats |
| Seat Target | Target used by the seat-occupancy gauge |

**Metric Interpretation Note:** The Page 1 `Total Revenue` card is based on the sum of `payments.amountpaid`. For a strict collected-revenue KPI, use the `Paid Revenue` measure filtered to `payments_status = "Paid"`. The Page 2 report also includes a separate `Refunded Amount` card. Payment status should be considered when interpreting all payment-related totals.

---

## Business Questions

This project can be used to explore the following questions:

1. How many events are included in the database?
2. How many attendees and ticket records are available?
3. What is the distribution of booked, pending, and cancelled tickets?
4. Which events have the highest number of ticket bookings?
5. Which cities generate the highest recorded payment amounts?
6. How does payment amount change month by month?
7. Which organizers contribute the most paid revenue?
8. Which venues have the highest ticket activity?
9. What is the total refunded amount?
10. What is the seat occupancy percentage compared with the target?
11. Which attendees have booked multiple events?
12. Which events have high, moderate, or low remaining-seat availability?

---

## Insights and Interpretation

The dashboard is structured to help a user investigate:

- **Booking performance:** Compare ticket statuses and identify events with high booking activity.
- **Financial performance:** Review paid revenue and refunded amounts, and compare payment activity over time.
- **Geographical performance:** Compare recorded payment amounts across venue locations.
- **Organizer performance:** Identify organizers associated with higher paid revenue.
- **Venue performance:** Compare ticket activity across venues.
- **Capacity utilization:** Monitor seat occupancy against the selected target.

Because the dataset is synthetic, the dashboard should be used to demonstrate analytical methods and interactive reporting. Add quantified findings only after checking the final dashboard values and validating the relevant SQL calculations.

---

## How to Run the Project

### Requirements

- MySQL 8 or a compatible MySQL version
- MySQL Workbench
- Microsoft Power BI Desktop

### Step 1 — Clone or Download the Repository

```bash
git clone https://github.com/nirpalsolanki3473-arch/finalsql.git
```

Alternatively, download the repository as a ZIP file from GitHub.

### Step 2 — Open the SQL Script

1. Open MySQL Workbench.
2. Open `Event_Management_Analysis_FULL_Expanded(1).sql`.
3. Review the script before executing it.
4. Execute the database creation, table creation, and initial insert statements.
5. Execute the synthetic-data expansion section after the initial setup.

**Important:** The expansion section is intended to run after the original schema and insert statements. Do not run the expansion section repeatedly on the same database, because it inserts records with fixed IDs and may cause duplicate-key errors.

### Step 3 — Verify the Database

Select the `prf_expanded` database and run the final row-count verification query included at the end of the SQL script.

Confirm that the actual counts match the target counts documented in the expansion comments.

### Step 4 — Open the Power BI Report

1. Open `event.pbix` in Power BI Desktop.
2. If Power BI requests database credentials or a data-source connection, configure the MySQL connection for your local database.
3. Confirm that the report visuals load correctly.
4. Check the measures and slicer interactions.
5. Save the report after updating the data source or making corrections.

---

## Repository Structure

```text
Event-Management-Data-Analysis/
│
├── README.md
├── Event_Management_Analysis_FULL_Expanded(1).sql
└── event.pbix
```

If your GitHub repository uses different filenames, update the names in this section to match the actual files.

---

## Skills Demonstrated

- Relational database design
- SQL querying and data retrieval
- Data aggregation and grouping
- Multi-table joins and relationship analysis
- Subqueries and nested queries
- Window functions and ranking
- Date and text functions
- Conditional logic with `CASE`
- Null handling
- Data validation and row-count checks
- Power BI data modelling
- DAX measures and KPI creation
- Interactive dashboard development
- Business-focused data analysis and communication

---

## Limitations and Future Improvements

Potential next steps to strengthen the project:

- Add a dedicated calendar/date table in Power BI.
- Review and document all DAX measures.
- Ensure paid revenue, pending amount, and refunded amount are calculated separately and labelled correctly.
- Validate seat occupancy calculations against ticket statuses and event seat fields.
- Add a data-quality section to check duplicate bookings, missing relationships, and inconsistent statuses.
- Add a dedicated event-level profitability analysis if cost data becomes available.
- Replace synthetic data with a documented public dataset or clearly labelled real-world data where licensing permits.
- Add additional dashboard screenshots when new report pages or major improvements are completed.
- Add a short section with verified findings and recommendations after validating the final report.

---

## Author

**Nirpalsinh Solanki**  
Aspiring Junior Data Analyst

GitHub: [nirpalsolanki3473-arch](https://github.com/nirpalsolanki3473-arch)

---

*This project was developed for learning and portfolio demonstration purposes. The expanded dataset is synthetic, and business interpretations should be treated accordingly.*
