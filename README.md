# Predictive Learning Analytics for Workforce Training

## Project Overview

This project explores workforce training outcomes using an HR analytics dataset. The goal is to evaluate training effectiveness, identify patterns across programs and departments, and test whether employee, training, and workforce variables can predict strict training success.

This project is designed as a Learning Analytics and People Analytics portfolio project.

## Research Questions

1. What is the overall strict training pass rate?
2. Do pass rates differ by training program, training type, or department?
3. Do engagement, satisfaction, work-life balance, and employee rating differ by training outcome?
4. Can machine learning models predict strict training success?
5. What are the limitations and ethical considerations of using HR data for prediction?

## Dataset

The dataset includes employee, training, and HR-related variables such as:

- Training Outcome
- Training Program Name
- Training Type
- Department Type
- Employee Status
- Engagement Score
- Satisfaction Score
- Work-Life Balance Score
- Current Employee Rating
- Training Duration
- Training Cost
- Age
- Tenure at Training

The dataset contains 2,845 records and 28 original columns.

## Target Variable

The original `Training Outcome` column includes:

- Completed
- Incomplete
- Passed
- Failed

For this project, I created a strict success variable:

```text
training_success = 1 if Training Outcome is "Passed"
training_success = 0 for all other outcomes
