# Cascading Analytics Dashboard - Advanced Power BI Project
## Provost-Level Academic, Enrollment & Financial Insights
  
**Project Type:** Business Intelligence & Analytics Engineering  
**Domain:** Higher Education Analytics  
**Primary Tool:** Microsoft Power BI  

---

## Project Overview
This project delivers an **enterprise-style cascading analytics dashboard** designed to support **provost-level and academic leadership decision-making**. The solution enables users to navigate seamlessly from **university-wide executive summaries** down to **college, department, and course-level insights**, ensuring consistent metrics, controlled drill-downs, and actionable visibility across academic operations.

The dashboard emphasizes **data modeling rigor, metric governance, and role-aware storytelling**, transforming raw institutional data into a scalable decision-support system.

---

## Business Problem
Academic leadership requires timely, accurate, and consistent insights into:
- Enrollment trends and capacity planning
- Student retention and academic performance
- Financial health and resource allocation
- DEI and institutional effectiveness metrics

Traditional static reports fail to provide the **multi-level, interactive analysis** required by different stakeholders. This project addresses that gap by implementing a **cascading BI architecture** that supports progressive disclosure of information while maintaining metric consistency.

---

## Key Objectives
- Build a **provost-level executive dashboard** with high-level KPIs
- Enable **drill-through analysis** from university → college → department → course
- Design a **robust semantic model** using star/snowflake schemas
- Ensure **metric standardization and governance** across all views
- Support data-driven academic and financial decision-making

---

## Data Architecture & Modeling

### Data Model
The dashboard is built on a **star/snowflake schema** optimized for analytics and performance.

**Fact Tables**
- `FactEnrollment`
- `FactStudentSnapshot`
- `FactFinanceSummary`

**Dimension Tables**
- `DimStudent`
- `DimCourse`
- `DimDepartment`
- `DimCollege`
- `DimTerm / Date`

### Modeling Principles
- Clearly defined grain for each fact table
- Validated one-to-many relationships
- Conformed dimensions for consistent cross-fact analysis
- Optimized model for performance and scalability

---

## Analytics & BI Techniques Implemented

### Data Preparation
- Power Query transformations (cleaning, standardization, validation)
- Data type enforcement and normalization
- Time intelligence preparation (Year, Term, YearMonthSort)

### DAX & Measures
- Key performance indicators (KPIs)
- Year-over-Year (YoY) growth metrics
- Retention and persistence rates
- Enrollment distribution and trend metrics
- Financial summary measures

### Dashboard Design Patterns
- Cascading slicers
- Drill-through pages
- Cross-filtering logic
- Progressive disclosure
- Page-level navigation
- KPI cards and gauges
- Executive summary vs detailed analytical views

---

## Dashboard Structure

### 1. Executive / Provost View
- University-wide KPIs
- High-level enrollment, retention, and financial indicators
- Trend analysis for strategic oversight

### 2. College-Level View
- Comparative analysis across colleges
- Enrollment and performance distribution
- Resource and outcome alignment

### 3. Department-Level View
- Department-specific performance metrics
- Course demand and capacity insights
- Retention and progression analysis

### 4. Course-Level View
- Detailed course enrollment and outcomes
- Identification of high-impact and at-risk courses
- Support for curriculum and scheduling decisions

---

## Tools, Technologies & Concepts

### Business Intelligence Tools
- Microsoft Power BI Desktop
- Power Query (Data Transformation & Preparation)
- Power BI Model View (Relationship & Schema Management)
- DAX (Data Analysis Expressions)

### Data Modeling & Analytics Engineering
- Dimensional Modeling (Star / Snowflake Schema)
- Fact & Dimension Table Design
- Grain Definition and Validation
- Conformed Dimensions
- Semantic Layer Design

### Analytical & BI Concepts
- KPI Definition and Metric Governance
- Single Source of Truth for Metrics
- Time Intelligence (YoY, trend analysis)
- Drill-through and Cross-filtering Analytics
- Progressive Disclosure for Executive Dashboards
- Decision-Oriented Dashboard Design
- Self-Service Analytics Enablement
- Executive & Stakeholder Reporting

---

## Key Outcomes
- Delivered a **scalable, multi-level BI solution** for academic leadership
- Enabled consistent metrics across all organizational levels
- Improved visibility into enrollment, retention, and financial performance
- Demonstrated advanced BI, data modeling, and analytics engineering skills

---

## Reproducibility & Governance
- Centralized semantic model ensures metric consistency
- Measures defined once and reused across dashboards
- Clear separation between data preparation and presentation layers

---

## Future Enhancements
- Role-level security (RLS) for stakeholder-specific access
- Incremental refresh for large datasets
- Integration with additional institutional systems
- Predictive enrollment and retention modeling

---


