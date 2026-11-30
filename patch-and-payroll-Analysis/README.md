# Patch and Payroll Analysis | Splunk

## Project Overview

In this project, I used Splunk to analyze patch installation events and payroll-related logs. I wrote SPL searches to identify failed installations, endpoints missing patch check-ins, and payroll errors.

## Tools Used

- Splunk Cloud
- Search Processing Language (SPL)
- CSV lookup files
- Splunk Dashboards and Alerts

## What I Worked On

- Analyzed failed patch installations by device model.
- Identified endpoints with no matching patch-agent check-in events.
- Reviewed payroll events over time.
- Investigated payroll errors by endpoint.
- Created searches, dashboards, and alert rules to monitor the results.

## Key Findings

- Found 61 failed patch installation events in the search results.
- Identified 12 endpoints with no matching patch-agent check-in events.
- Found 87 payroll error events in the payroll error count search.
- Identified the Vantage 5200 as the model with the highest failed installation count in the results.

## What I Learned

This project helped me practice SPL, analyze log data, investigate endpoint-related issues, and use dashboards and alerts to monitor events.

## Project Evidence

### SPL Searches and Results

**Questions 5 and 6 – Patch Installation Analysis**

![Questions 5 and 6](Screenshot%202026-11-23%20145727.png)

**Question 7 – Failed Installations by Model**

![Question 7](Screenshot%202026-11-23%20150428.png)

**Question 8 – Payroll Error Analysis**

![Question 8](Screenshot%202026-11-23%20153543.png)

### Alerts

**Question 11 – Splunk Alerts**

![Question 11](Screenshot%202026-11-23%20145211.png)

### Dashboards

**Question 12 – Splunk Dashboards**

![Question 12](Screenshot%202026-11-23%20144933.png)
