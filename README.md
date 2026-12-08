# Student Performance Analysis

An Excel project by Ritik Kumar Koli, built during the Data Analytics internship at Pluto Academy. It looks at what is linked to better and worse exam scores among 1,000 students, and finds the students who may need extra support.

![Dashboard](Dashboard.png)

## What this is
A public student performance dataset (1,000 students, exam scores in Math, Reading and Writing, plus gender, parental education, lunch type and whether the student took a test preparation course). I wanted to answer a simple question a school principal might ask: **which factors go with higher scores, and who is at risk of falling behind?**

## The data
| Property | Value |
|---|---|
| Records | 1,000 students |
| Original columns | 8 (gender, race/ethnicity, parental education, lunch, test preparation, math, reading, writing score) |
| Missing values | 0 |
| Duplicate records | 0 |

## What I did
1. **Checked the data:** row and column counts, data types, missing values and duplicates (the `Data Exploration` sheet).
2. **Added calculated columns** in the `Clean Data` sheet:
   - Total Score and Average Score
   - **At Risk** flag: Yes if the student scored below 50 in at least one subject
   - **Performance** band from the average score: Poor (below 50), Average (50 to 69), Good (70 to 84), Excellent (85 and above)
3. **Built pivot tables** for scores by test preparation, gender and parental education, and for at-risk counts.
4. **Calculated the correlation** between the three subject scores.
5. **Made a one-page dashboard** with the KPIs, charts and key findings, and a **Principal Report** sheet with findings and recommendations.

## Key numbers
| Measure | Value |
|---|---|
| Students | 1,000 (518 female, 482 male) |
| Average Math / Reading / Writing | 66.1 / 69.2 / 68.1 |
| Average total score (out of 300) | 203.3 |
| At-risk students | 188 (18.8%) |

Performance bands: Average 438, Good 343, Excellent 116, Poor 103.

## Key findings
**1. Test preparation goes with higher scores.**
Only 358 students (35.8%) completed the course, and they scored higher in every subject.

| | Math | Reading | Writing | Total |
|---|---|---|---|---|
| Completed | 69.7 | 73.9 | 74.4 | 218.0 |
| None | 64.1 | 66.5 | 64.5 | 195.1 |

Their at-risk rate was also much lower: 10.1% against 23.7% for students who did not take the course.

**2. Parental education matters.**
Average of the three subjects, by parental education level: master's degree 73.6, bachelor's 71.9, associate's 69.6, some college 68.5, some high school 65.1, high school 63.1. At-risk rate is highest for high school (25.0%) and some high school (25.7%) parents, and lowest for master's (10.2%).

**3. Gender differences depend on the subject.**
Female students score higher in Reading (72.6 vs 65.5) and Writing (72.5 vs 63.3). Male students score higher in Math (68.7 vs 63.6). The at-risk rate is slightly higher for male students (20.5%) than female students (17.2%).

**4. Subject scores move together.**
Reading and Writing are very strongly correlated (0.95). Math has a strong link with both Reading (0.82) and Writing (0.80). A student who is weak in one subject is often weak in the others.

**5. 188 students (18.8%) are at risk.**
Each of them scored below 50 in at least one subject.

**Also in the data (not yet on the dashboard):** students on free or reduced lunch have a much higher at-risk rate (31.3%) than students on standard lunch (11.9%).

## Recommendations (from the Principal Report)
- Run regular test preparation sessions before exams, and make them easy to join.
- Give at-risk students remedial classes, mentoring and regular progress checks. This is the most impactful step, because early help is easier than fixing a failing grade later.
- Hold regular parent-teacher meetings, and give guidance to parents, especially where parental education is lower.

## Limits
- The data is a public dataset, not data from a real school I worked with.
- These are patterns, not proof of cause. For example, students who take the preparation course may also be more motivated.
- The at-risk rule uses one cut-off (below 50 in any subject). A different rule would give a different list.
- There is no time dimension, so I cannot say how scores change over a school year.

## Files
- [Dashboard.png](Dashboard.png): screenshot of the final dashboard
- [Project_02_Student_Performance_Analysis.xlsx](Project_02_Student_Performance_Analysis.xlsx): full workbook. Sheets: Raw Data, Clean Data, Data Exploration, Pivot Tables, Charts, Correlation, At-Risk Analysis, Dashboard, Principal Report

## Author
Ritik Kumar Koli
Data Analytics Intern, Pluto Academy
