# 🗓️ Data Analyst Career Guide: Your First 90 Days & Beyond

> **Role:** Data Analyst | **Goal:** Understand exactly what you'll be expected to do, step-by-step, from day one through ongoing work

---

## Table of Contents
1. [Week 1: Getting Your Bearings](#week-1-getting-your-bearings)
2. [Week 2-4: First Real Work](#week-2-4-first-real-work)
3. [Ongoing: Your Regular Rhythm](#ongoing-your-regular-rhythm)
4. [Core Skills You'll Use Daily](#core-skills-youll-use-daily)
5. [What Makes a Good Analyst](#what-makes-a-good-analyst-vs-just-an-okay-one)
6. [Common First-Month Mistakes](#common-first-month-mistakes)
7. [Your First 90-Day Checklist](#your-first-90-day-checklist)

---

## Week 1: Getting Your Bearings

### Day 1-2: Setup & Access
- Get access to databases, data warehouses, BI tools (Tableau, Power BI, Looker), and company systems
- Install required software: SQL clients, Python/R environments, Excel, Git
- Read documentation: data dictionaries, existing reports, KPI definitions
- Meet stakeholders: who asks for what data, how often, and why

### Day 3-5: Explore the Data Landscape
- **Run exploratory queries** on the main databases — understand table structures, relationships, data volume
- **Identify data quality issues** — missing values, duplicates, inconsistent formats, broken pipelines
- **Document what you find** — create your own notes on data sources, refresh schedules, known issues
- **Review existing dashboards/reports** — understand what the business currently measures

---

## Week 2-4: First Real Work

### Step 1: Receive a Request
A stakeholder (marketing, sales, operations, product) asks: *"Can you show me X?"*

Common first requests:
- "How many customers signed up last month?"
- "What's our churn rate?"
- "Which product is selling best by region?"
- "Why did revenue drop last week?"

### Step 2: Clarify the Question
Before touching data, you must clarify:
- **What exactly** do they mean? (Define terms: "active user," "revenue," "churn")
- **Why** do they need this? (Context changes the approach)
- **By when** do they need it?
- **In what format?** (Dashboard, Excel, slide, email summary)
- **Who else** will see this? (Changes how detailed you need to be)

### Step 3: Find the Data
- Query the database to locate relevant tables
- Check if the data exists, is fresh, and is trustworthy
- If data is missing or dirty, **document the gaps** before proceeding

### Step 4: Clean the Data
This is where your Excel, SQL, and Python skills come in:
- Handle missing values (fill, flag, or explain why they're missing)
- Remove or explain duplicates
- Fix data types (dates as dates, numbers as numbers)
- Standardize text (country names, categories, product codes)
- Validate against source systems

### Step 5: Analyze
- Calculate metrics, trends, comparisons
- Segment data (by region, time, customer type, product)
- Look for patterns, anomalies, correlations
- Ask: *"What story does this data tell?"*

### Step 6: Build the Output
Depending on the request:
- **Excel/Google Sheets** — for quick one-off analysis
- **SQL view** — for recurring data pulls
- **Dashboard** (Tableau/Power BI/Looker) — for ongoing monitoring
- **Presentation** — for executive audiences
- **Written summary** — for email or Slack updates

### Step 7: Validate & QC
- Double-check numbers (does this make sense?)
- Compare with last period's report (is the change realistic?)
- Test edge cases (what happens with new data?)
- Have someone else review if it's high-stakes

### Step 8: Deliver & Explain
- Present findings in plain language (no jargon)
- Explain limitations ("This excludes X because...")
- Include context ("Revenue is down, but new signups are up — here's why...")
- Offer next steps ("If you want to dig deeper into Y, I can...")

### Step 9: Document Everything
- Save your queries, code, and methodology
- Update the data dictionary if you found new fields
- Note any data quality issues you discovered
- Store work in shared drives/repos with clear naming

---

## Ongoing: Your Regular Rhythm

### Daily
- Check automated reports for errors or anomalies
- Respond to ad-hoc data requests (usually via Slack/email)
- Monitor data pipeline health (are ETL jobs running on time?)
- Quick sanity checks on key metrics

### Weekly
- **Refresh dashboards** and standard reports
- **Attend stakeholder meetings** — understand what decisions are being made
- **Clean up ad-hoc work** — save reusable queries/views
- **Track your requests** — what did you work on, how long did it take?

### Monthly
- **Deep-dive analysis** — trends, cohort analysis, forecasting
- **Data quality audits** — check for drift, schema changes, broken sources
- **Process improvement** — automate repetitive reports, build reusable templates
- **Present findings** to leadership or cross-functional teams

### Quarterly
- **Strategic analysis** — ROI studies, market sizing, customer segmentation
- **Tool evaluation** — is our BI stack still working for us?
- **Documentation review** — update data dictionaries, onboard new team members
- **Skill development** — learn new tools, techniques, or domain knowledge

---

## Core Skills You'll Use Daily

| Skill | When You'll Use It |
|-------|-------------------|
| **SQL** | Every day — pulling data, joining tables, building views |
| **Excel** | Quick analysis, sharing with non-technical stakeholders, data cleaning |
| **Python/R** | Complex cleaning, automation, statistical modeling, forecasting |
| **BI Tools** | Building dashboards, self-service reporting |
| **Statistics** | A/B tests, significance testing, trend analysis |
| **Communication** | Explaining findings, pushing back on bad requests, presenting |
| **Domain Knowledge** | Understanding what the numbers actually mean for the business |

---

## What Makes a Good Analyst vs. Just an Okay One

| Okay Analyst | Good Analyst |
|-------------|-------------|
| Takes the request and builds exactly what's asked | Asks *why* and suggests better ways to answer the real question |
| Delivers numbers | Delivers **insights** with context and recommendations |
| Cleans data silently | **Documents** data quality issues and flags them to stakeholders |
| Builds one-off reports | Builds **reusable** templates, views, and automation |
| Works in isolation | Collaborates with engineers, product, marketing, sales |
| Waits for requests | **Proactively** surfaces interesting findings |
| Uses one tool | Picks the right tool for the job (SQL, Python, Excel, BI) |

---

## Common First-Month Mistakes

1. **Cleaning data without documenting** — later you won't remember why you excluded those rows
2. **Building complex dashboards before understanding the business** — start simple, iterate
3. **Not validating outputs** — always sanity-check your numbers against known sources
4. **Over-engineering** — sometimes a simple Excel table is the right answer
5. **Ignoring data quality** — if the data is broken, say so. Don't pretend it's fine.
6. **Working without version control** — save your SQL queries and Python scripts in Git
7. **Not asking "so what?"** — always connect data back to business decisions

---

## Your First 90-Day Checklist

### Month 1: Learn
- [ ] Map all data sources and refresh schedules
- [ ] Understand the company's top 5 KPIs and how they're calculated
- [ ] Build relationships with key stakeholders
- [ ] Complete 5-10 ad-hoc requests successfully
- [ ] Document data quality issues you've found

### Month 2: Build
- [ ] Automate one manual report (SQL view, scheduled Python script, or dashboard)
- [ ] Create a reusable data cleaning template
- [ ] Build your first dashboard or improve an existing one
- [ ] Present findings to a non-technical audience

### Month 3: Optimize
- [ ] Identify and fix a data quality issue that was causing bad decisions
- [ ] Propose a new metric or analysis that the business wasn't tracking
- [ ] Train a stakeholder to self-serve basic data (dashboard access, Excel template)
- [ ] Document your work so someone else can maintain it

---

> **The bottom line:** Your job is to turn messy, confusing data into clear, actionable answers. The tools (SQL, Python, Excel, Tableau) are just how you get there. The real value is your ability to ask the right questions, find the truth in the data, and explain it so people can make better decisions.

---

**Version:** 1.0 | **Last Updated:** 2024 | **Maintained by:** [Your Name] | Amanam Teaches
