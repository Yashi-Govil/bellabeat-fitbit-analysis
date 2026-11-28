# Bellabeat Case Study | Fitbit Activity Analysis

I analysed Fitbit activity data from 35 users in April 2016 to answer one question for Bellabeat: **When are users most active, and how could those patterns guide app reminders and weekly challenges?**

## Data and approach

I used Microsoft Excel to check for duplicates, standardise dates and times, and summarise activity using PivotTables and charts. The cleaned dataset contained 970 daily records and 22,682 hourly records. I analysed the two datasets separately because the daily totals did not always match the sum of the corresponding hourly records.

## Key findings

- **Weekly pattern:** Saturday had the highest average daily step count (8,033), while Sunday had the lowest (6,564).
- **Hourly pattern:** The hour starting at 7 PM had the highest average step count (603), followed closely by noon (593).
- **Steps and sedentary time:** Users who averaged more steps generally recorded fewer sedentary minutes, though the relationship was modest (r = −0.35). Some users averaged over 12,000 steps per day and still recorded more than 1,000 sedentary minutes per day.

## Recommendations for Bellabeat

- **Test reminder timing.** Compare an optional 7 PM walking reminder with a noon reminder and measure how many users take a walk in the following hour.
- **Pilot a Sunday walking challenge.** Sunday had the lowest average step count in this sample. Compare Sunday steps for users offered the challenge with those of a similar group who receive no invitation.

## Project files

- [Excel workbook](Bellabeat_Analysis.xlsx) — cleaned data, PivotTables, and charts
- [Case study report](Bellabeat_Case_Study.pdf) — methods, findings, and limitations
- [Presentation](Bellabeat_Presentation.pdf) — visual summary and recommendations

## Data source and limitations

I used the Fitbit Fitness Tracker Data shared by Möbius on Kaggle. The analysis covers one month in 2016, and some users had incomplete records. These patterns suggest ideas to test with Bellabeat customers. The sample itself consists of Fitbit users.

## Capstone certificate

I completed this case study as part of the Google Data Analytics Professional Certificate. [Verify my capstone course certificate on Coursera](https://coursera.org/verify/FGTP0QDEJ6LO).

**Author:** Yashi Govil
