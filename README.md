# 🏨 Hotel Booking Analysis Dashboard (Power BI)

## 📌 Project Overview
This project analyzes **hotel booking data** using **Power BI** to uncover meaningful insights about booking patterns, customer behavior, revenue generation, and hotel performance.

The hospitality industry is highly competitive, and hotels must leverage data to improve **guest experience, optimize operations, and increase revenue**.  
This dashboard transforms raw booking data into **interactive visualizations and actionable insights**.

---

# 🎯 Business Objective
The primary objective of this project is to:

- Understand hotel booking trends
- Analyze cancellation behavior
- Study guest demographics
- Identify revenue patterns
- Evaluate customer booking channels
- Support data-driven decision making for hotel management

---

# 📂 Dataset Overview

The dataset contains detailed information about hotel reservations.

### Key Data Categories

**1. Hotel Type**
- City Hotel
- Resort Hotel

**2. Booking Details**
- Booking cancellation status
- Lead time
- Arrival dates
- Stay duration

**3. Guest Information**
- Number of adults
- Number of children
- Number of babies
- Meal plans

**4. Market Segment**
- Distribution channel of bookings
- Booking sources

**5. Revenue Metrics**
- Average Daily Rate (ADR)
- Total Revenue

**6. Booking Status**
- Reservation status
- Special requests
- Reservation status date

---

# 🧹 Data Cleaning & Transformation

Data preparation was performed using **Power Query**.

### Transformations Applied

- Removed unnecessary columns:
  - `agent`
  - `company`

- Created new calculated columns:

| Column | Description |
|------|-------------|
| Total Kids | Children + Babies |
| Total Stay | Weekend Nights + Week Nights |
| Total Revenue | Total Stay × ADR |
| Total Members | Adults + Total Kids |

These transformations helped create meaningful metrics for analysis.

---

# 📊 Measures Created (DAX)

The following **Power BI measures** were created:

| Measure | Formula |
|-------|--------|
| Total Booking | `COUNT(hotel[hotel])` |
| Total Cancellations | `CALCULATE(COUNT(hotel[is_canceled]), hotel[is_canceled] = 1)` |
| Cancellation Rate | `(Total Cancellations / Total Booking) * 100` |
| Average ADR | `AVERAGE(hotel[adr])` |
| Average Lead Time | `AVERAGE(hotel[lead_time])` |
| Total Revenue | `SUM(hotel[Total Revenue])` |

---

# 📈 Dashboard Visualizations

The Power BI dashboard contains multiple interactive visualizations.

---

## 1️⃣ KPI Cards
Key business metrics displayed at the top:

- Total Bookings
- Total Cancellations
- Total Revenue

These metrics provide a quick snapshot of hotel performance.

---

## 2️⃣ Booking Status Matrix

A **matrix visualization** showing:

- Reservation year
- Reservation month
- Reservation status

Status categories include:
- Check-Out
- Cancelled
- No Show

This helps analyze booking trends over time.

---

## 3️⃣ Average Lead Time (Line Chart)

Displays how far in advance customers book hotels.

Insights:
- Seasonal booking patterns
- Customer planning behavior

---

## 4️⃣ Monthly Booking Trend (Scatter Plot)

Shows the total bookings per month.

This visualization helps identify:
- Peak booking months
- Low demand periods
- Outliers

---

## 5️⃣ Revenue by Market Segment (Column Chart)

Displays total revenue generated from different booking sources.

Examples:
- Travel Agents
- Online Platforms
- Direct Bookings

Helps evaluate **marketing channel effectiveness**.

---

## 6️⃣ Guests by Quarter (Stacked Column Chart)

Shows the number of:

- Adults
- Kids

for each quarter of the year.

Helps understand **family vs business travel trends**.

---

## 7️⃣ Average ADR by Room Type (Bar Chart)

Displays average daily rate by assigned room type.

This helps analyze:
- Pricing strategy
- High-value room categories

---

## 8️⃣ Customer Type Distribution (Pie Chart)

Shows the proportion of different customer types:

- Transient
- Transient Party
- Group
- Contract

Helps understand customer segments.

---

## 9️⃣ Distribution Channel Contribution (Donut Chart)

Shows the proportion of bookings from different channels.

Example insights:
- Majority of bookings from travel agencies
- Online channels contribution

---

## 🌍 Customer Location Map

A **bubble map** visualizes customer origins by country.

Key insights:
- Highest bookings from European countries
- Major contributions from Portugal and Spain

The bubble size represents the number of bookings from each country.

---

# 🎛 Dashboard Interactivity

The dashboard includes **slicers for dynamic filtering**:

- Hotel Type
- Reserved Room Type
- Year

Users can interact with the dashboard to explore specific data segments.

---

# 🎨 Dashboard Customization

The dashboard includes:

- Structured layout
- Custom background
- Interactive slicers
- Clean visualization formatting
- Easy-to-understand insights

---

# 📊 Key Insights

Some insights derived from the analysis:

- A large proportion of bookings are **transient customers (~70%)**
- Most bookings come through **travel agencies**
- **European countries dominate hotel reservations**
- Certain room types generate **higher ADR**
- Booking patterns vary across months and seasons

---

# 🛠 Tools & Technologies

- **Power BI**
- Power Query
- DAX (Data Analysis Expressions)
- Data Visualization
- Business Intelligence

---

# 📷 Dashboard Preview

<p align="center">
<img src="images/hotel_dashboard.png" width="900">
</p>

---

# 📁 Repository Structure
