# EduGap – Education Performance Gap Analyzer

A web app that analyzes a student's marks, attendance and study hours to identify weak subjects.

## Problem
It is hard to identify which subjects and learning difficulties are lowering academic performance.

## Features
- Record subjects, target marks, attendance, study hours and difficult topics
- Record exam, test and assignment marks
- Subject ranking and performance gaps
- Mark trend charts
- Relationship between attendance and marks
- Next mark estimate
- Print / PDF report and backup export / import

## How to use
1. Add a subject in the **Subjects** tab.
2. Enter marks in the **Marks** tab.
3. View results in the **Dashboard** or **Report** tab.

## Calculations
- Subject score = Exam 60% + Test 20% + Assignment 20% (weights are rescaled if a type is missing)
- Gap = target mark − subject score (minimum 0)
- Gap 0 = Target met, up to 10 = Almost there, above 10 = Weak
- Estimate = simple linear trend, needs 3 or more marks
- Relationship = Pearson correlation, needs 3 or more subjects

## Technology
HTML, CSS, JavaScript, SVG, localStorage

## Limitations
- For a single student. No login or server.
- Data is saved only in that browser.
- The estimate is not an AI prediction.
- Correlation does not prove a cause.
