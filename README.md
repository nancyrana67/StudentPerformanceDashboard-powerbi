<div align="center">

# 🎓 Student Performance Dashboard

**An interactive Power BI report that brings student scores, attendance and behaviour into one view.**

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/Language-DAX-0078D4?style=for-the-badge)
![Data](https://img.shields.io/badge/Data-4%20CSV%20files-2E7D32?style=for-the-badge)
![Records](https://img.shields.io/badge/Records-137.5K-8E24AA?style=for-the-badge)

*1,000 students · 12 classes · 5 subjects · 3 terms · 100,000 attendance records · 6,500 behaviour records*

</div>

---

## 📑 Table of Contents

1. [Overview](#-overview)
2. [Dashboard Preview](#-dashboard-preview)
3. [Business Questions Answered](#-business-questions-answered)
4. [Dataset](#-dataset)
5. [Data Model](#-data-model)
6. [DAX Measures & Calculated Columns](#-dax-measures--calculated-columns)
7. [Visuals & Interactivity](#-visuals--interactivity)
8. [Key Findings](#-key-findings)
9. [Data Notes & Assumptions](#-data-notes--assumptions)
10. [How to Use This Project](#-how-to-use-this-project)
11. [Project Structure](#-project-structure)
12. [Future Improvements](#-future-improvements)

---

## 📌 Overview

Schools usually keep marks, attendance registers and discipline notes in separate places, so it is hard to see how they relate. This project combines **four datasets** into a single Power BI data model and presents them on **one dashboard page** that principals, class teachers and coordinators can filter by **class, section, subject and term**.

| | |
|---|---|
| **Tool** | Microsoft Power BI Desktop |
| **Report file** | `StudentPerformanceD0.pbix` |
| **Report page** | *Student performance Dashboard* (1920 × 1080, fit-to-page) |
| **Theme** | Fluent 2 base theme with custom icons and Cambria headings |
| **Data sources** | 4 CSV files (Students, Scores, Attendance, Behavior) |
| **Model** | Star-style: one `Students` dimension filtering three fact tables |

---

## 🖼️ Dashboard Preview

> 📷 **<img width="769" height="428" alt="output" src="https://github.com/user-attachments/assets/297895c7-c5bc-4e86-b990-b3848ad17061" />
** export the report page as an image and save it as `images/dashboard.png`, then uncomment the line below.

<!-- ![Dashboard](images/dashboard.png) -->

### Page layout

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ 🎓  Student Performance Dashboard                                  📅  Date │ HEADER
├───────────────────────────────────┬──────────────────────────────────────────┤
│  [Class]        [Subject]         │  ┌────────────┐ ┌──────────┐ ┌──────────┐│
│  [Term]         [Section]         │  │   Total    │ │   Avg    │ │   Avg    ││ KPI CARDS
│        SLICERS                    │  │  Students  │ │  Score   │ │Attendance││
│                                   │  └────────────┘ └──────────┘ └──────────┘│
├───────────────────────────────────┴───────┬────────────────┬─────────────────┤
│  Average score by subject & class         │  Performance   │  Behaviour type │
│  (clustered column)                       │  by subject    │  distribution   │ CHARTS
│                                           │  (treemap)     │  (donut)        │
├───────────────────────────────────────────┼────────────────┴─────────────────┤
│  Performance trend by term                │  Student summary by score        │
│  (line chart)                             │  (table + conditional formatting)│
└───────────────────────────────────────────┴──────────────────────────────────┘
```

---

## 🎯 Business Questions Answered

- 📊 How is the school performing overall, and how does performance differ by **subject**, **class** and **term**?
- ✅ What is the average **attendance rate**, and does it vary by class or section?
- 🚦 Which students fall in the **High / Medium / Low** performance bands?
- 🧑‍🏫 What kinds of **behaviour** are recorded most often, and how do positive and negative behaviours compare?
- 🔎 Which individual students or subjects need attention (red) or deserve recognition (green)?

---

## 🗂️ Dataset

Four CSV files, all linked by `StudentID`.

### 1. `Students` — dimension table

| Column | Type | Description |
|---|---|---|
| `StudentID` | Text | Unique ID (`S0001` to `S1000`), **primary key** |
| `Name` | Text | Student's full name |
| `Gender` | Text | Male or Female |
| `Class` | Whole number | Grade 1 to 12 |
| `Section` | Text | A, B or C |

**1,000 rows** · 525 male / 475 female · 70 to 99 students per class · Section A 352, B 318, C 330

### 2. `Scores` — fact table

| Column | Type | Description |
|---|---|---|
| `StudentID` | Text | Foreign key to `Students` |
| `Subject` | Text | Math, Science, English, History, Geography |
| `ExamType` | Text | Unit Test, Mid Term, Final Exam |
| `Score` | Whole number | Marks obtained (0 to 100) |
| `MaxScore` | Whole number | Maximum marks (always 100) |
| `Term` | Text | Term 1, Term 2, Term 3 |

**30,000 rows** · exactly 30 score records per student

### 3. `Attendance` — fact table

| Column | Type | Description |
|---|---|---|
| `StudentID` | Text | Foreign key to `Students` |
| `Date` | Date | Attendance date (16 Jun 2024 to 16 Jun 2025) |
| `Status` | Text | Present or Absent |
| `Reason` | Text | Free-text reason, filled only on *Absent* rows |

**100,000 rows** · exactly 100 records per student · 90,048 Present / 9,952 Absent

### 4. `Behavior` — fact table

| Column | Type | Description |
|---|---|---|
| `StudentID` | Text | Foreign key to `Students` |
| `Date` | Date | Date the behaviour was recorded |
| `BehaviorType` | Text | Disruptive, Late, Helpful, Participative, Absent without notice |
| `Notes` | Text | Free-text teacher note |

**6,500 rows** · 3 to 10 records per student (6.5 on average)

---

## 🔗 Data Model

```mermaid
erDiagram
    Students ||--o{ Scores     : "StudentID"
    Students ||--o{ Attendance : "StudentID"
    Students ||--o{ Behavior   : "StudentID"

    Students {
        text StudentID PK
        text Name
        text Gender
        int  Class
        text Section
    }
    Scores {
        text StudentID FK
        text Subject
        text ExamType
        int  Score
        int  MaxScore
        text Term
        calc ScorePct "calculated column"
        calc PerformanceCategory "calculated column"
    }
    Attendance {
        text StudentID FK
        date Date
        text Status
        text Reason
    }
    Behavior {
        text StudentID FK
        date Date
        text BehaviorType
        text Notes
    }
```

**Relationships:** each is **one-to-many**, `Students[StudentID]` (one side) to the same column in each fact table, with **single-direction** filtering. Selecting a class or section in a slicer therefore filters scores, attendance and behaviour together.

> ⚠️ `Subject` and `Term` exist only in `Scores`, so those two slicers filter score visuals only. Attendance and behaviour respond to **Class** and **Section**.

---

## 🧮 DAX Measures & Calculated Columns

### Calculated columns (`Scores` table)

Calculated columns are computed once when data is loaded, row by row.

```DAX
Score % =
DIVIDE ( Scores[Score], Scores[MaxScore] )
```

```DAX
Performance Category =
VAR p = DIVIDE ( Scores[Score], Scores[MaxScore] )
RETURN
    IF ( p >= 0.8, "High",
        IF ( p >= 0.4, "Medium", "Low" ) )
```

| Category | Rule |
|---|---|
| 🟢 **High** | score ≥ 80% |
| 🟡 **Medium** | 40% ≤ score < 80% |
| 🔴 **Low** | score < 40% |

### Measures used by the visuals

Measures recalculate on every filter or slicer change.

```DAX
Avg Score =
AVERAGE ( Scores[Score] )
```

```DAX
Avg Score % =
DIVIDE ( SUM ( Scores[Score] ), SUM ( Scores[MaxScore] ) )
```

```DAX
Total Students =
DISTINCTCOUNT ( Students[StudentID] )
```

```DAX
Avg Attendance % =
AVERAGEX ( VALUES ( Students[StudentID] ), [Attendance %] )
```

### Supporting measures

```DAX
Total Attendance Days = COUNTROWS ( Attendance )
```
```DAX
Present Days =
CALCULATE ( COUNTROWS ( Attendance ), Attendance[Status] = "Present" )
```
```DAX
Attendance % =
DIVIDE ( [Present Days], [Total Attendance Days] )
```
```DAX
Max Score (Possible) = MAX ( Scores[MaxScore] )
```
```DAX
Highest Score Achieved = MAX ( Scores[Score] )
```
```DAX
Behavior Count = COUNTROWS ( Behavior )
```

### Summary

| Name | Table | Type |
|---|---|---|
| `Score %` | Scores | Calculated column |
| `Performance Category` | Scores | Calculated column |
| `Avg Score` | Scores | Measure |
| `Avg Score %` | Scores | Measure |
| `Total Students` | Behavior | Measure |
| `Avg Attendance %` | Attendance | Measure |
| `Total Attendance Days`, `Present Days`, `Attendance %` | Attendance | Measures |
| `Max Score (Possible)`, `Highest Score Achieved` | Scores | Measures |
| `Behavior Count` | Behavior | Measure |

---

## 📊 Visuals & Interactivity

### KPI cards

| Card | Field | Shows |
|---|---|---|
| 👥 Total Students | `Total Students` | Distinct students in the current selection |
| 📝 Avg Score | `Avg Score` | Mean marks out of 100 |
| ✅ Avg Attendance | `Avg Attendance %` | Mean of each student's attendance rate |

### Charts and table

| Visual | Type | Fields | Purpose |
|---|---|---|---|
| **Average score by subject & class** | Clustered column | Axis `Subject` · Values `Avg Score` · Class via legend or slicer | Compare subjects and classes |
| **Performance by subject** | Treemap | Group `Subject` · Values count of `Performance Category` | Subject share of scored records |
| **Behaviour type distribution** | Donut | Legend `BehaviorType` · Values `Behavior Count` | Mix of behaviour types |
| **Performance trend by terms** | Line | Axis `Term` · Values `Avg Score %` | Term-over-term trend |
| **Student summary by score** | Table | `StudentID`, `Section`, `Subject`, `Avg Score`, `Avg Score %` | Student-wise detail |

### Conditional formatting

The `Avg Score %` column in the table uses a **red-to-green colour scale**:

| Value | Colour |
|---|---|
| 40% or lower | 🔴 red (`#de6a73`) |
| 80% or higher | 🟢 green (`#54E597`) |
| In between | blended gradient |

### Slicers

| Slicer | Field | Filters |
|---|---|---|
| Class | `Students[Class]` | Everything |
| Section | `Students[Section]` | Everything |
| Subject | `Scores[Subject]` | Score visuals |
| Term | `Scores[Term]` | Score visuals |

All visuals are **cross-filtering**, so clicking a donut slice or a chart bar filters the other visuals on the page.

---

## 🔍 Key Findings

*Computed directly from the four CSV files.*

### 📝 Scores

| Metric | Value |
|---|---|
| Overall average score | **49.87 / 100** |
| Highest subject average | Math, **50.78** |
| Lowest subject average | Geography, **49.24** |
| Best term | Term 3, **50.26** (Term 1: 49.73, Term 2: 49.62) |
| Best class average | Class 3, **50.79** |
| Lowest class average | Class 12, **48.93** |
| Records scoring above 80 | **19.4%** |
| Records scoring below 40 | **39.9%** |
| Student overall averages | range from **33.8%** to **68.9%** |

| Subject | Avg Score |
|---|---|
| Math | 50.78 |
| Science | 49.96 |
| English | 49.82 |
| History | 49.55 |
| Geography | 49.24 |

### ✅ Attendance

| Metric | Value |
|---|---|
| Overall attendance | **90.05%** |
| Absent records | 9,952 of 100,000 |
| Section A / B / C | 90.40% / 90.01% / 89.71% |

### 🧑‍🏫 Behaviour

| Behaviour type | Records | Share |
|---|---|---|
| Disruptive | 1,333 | 20.5% |
| Late | 1,302 | 20.0% |
| Helpful | 1,299 | 20.0% |
| Participative | 1,294 | 19.9% |
| Absent without notice | 1,272 | 19.6% |

Positive behaviours (Helpful + Participative) make up **39.9%** of records; negative ones (Disruptive + Late + Absent without notice) make up **60.1%**.

---

## 📝 Data Notes & Assumptions

- **Scores are evenly spread from 0 to 100** (standard deviation about 29), and averages for subject, term and class all sit close to 50. Differences between groups are small, so the dashboard's value lies in the framework; with real school data the contrasts will be clearer.
- **No student averages above 80%** across all subjects, so the green end of the colour scale appears only at the level of individual exam records (for example when `Subject` or `Term` is in the table).
- **`MaxScore` is always 100**, so `Avg Score` and `Avg Score %` give the same picture here. `Avg Score %` is kept so the report still works if exams with different maximums are added.
- **96 rows in `Scores` are exact duplicates** (same student, subject, exam type, term and score). With no unique exam ID they cannot be told apart from genuine repeat results, so they are kept.
- **`Attendance[Reason]`** is blank for every *Present* row by design.
- **`Subject` and `Term` slicers** do not filter attendance or behaviour, because those tables have no such columns.
- **The date in the header** is a static text box, not a live value.

---

## 🚀 How to Use This Project

1. **Install** [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. **Download** this repository.
3. **Open** `StudentPerformanceD0.pbix`.
4. If Power BI shows a data-source error, go to **Home → Transform data → Data source settings** and point each query to the matching file in the `data/` folder.
5. Click **Refresh**, then use the slicers to explore.

### Rebuilding from scratch

1. **Get Data → Text/CSV**, load the four files.
2. Set `Attendance[Date]` and `Behavior[Date]` to the **Date** type.
3. In **Model view**, create the three one-to-many relationships from `Students[StudentID]`.
4. Add the calculated columns and measures from the [DAX section](#-dax-measures--calculated-columns).
5. Build the visuals listed under [Visuals & Interactivity](#-visuals--interactivity).

---

## 📁 Project Structure

```
student-performance-dashboard/
├── README.md
├── StudentPerformanceD0.pbix
├── data/
│   ├── Students_-_Students_csv.csv
│   ├── Scores_-_Scores_csv.csv
│   ├── Attendance_-_Attendance_csv.csv
│   └── Behavior_-_Behavior_csv.csv
└── images/
    └── dashboard.png
```

---

## 🔮 Future Improvements

- 📅 Add a proper **Date table** and a monthly trend for attendance and behaviour
- 🏆 **Top 10 / Bottom 10 students** view
- 🔗 **Drill-through page** with a full profile for one student
- 📈 Scatter chart of **attendance vs score** to test whether they move together
- 🗓️ Make the header date **dynamic** with `TODAY()`
- 🔐 **Row-level security** so each class teacher sees only their own class
- 💬 Custom **tooltips** and **bookmarks** for quick switching between views

---

<div align="center">

**Built with Power BI and DAX** · If you found this useful, consider giving the repo a ⭐

</div>
