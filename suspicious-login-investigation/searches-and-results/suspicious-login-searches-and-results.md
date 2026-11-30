# Suspicious Login Investigation – Searches and Results

## Project Environment

- **Organization:** Fictional Lakeshore Community Bank
- **Tool:** Splunk
- **Dataset:** `lakeshore_auth_logs.csv`
- **Index:** `bank_lab`
- **Time range:** October 14, 2026 to October 22, 2026

## Investigation Summary

This project documents a suspicious login investigation using Splunk Search Processing Language (SPL). The investigation examines failed login attempts, MFA denials, successful logins from non-active accounts, employee account status, and successful logins from suspicious or known-bad IP addresses.

The project also includes a monitoring dashboard and two scheduled alerts to help identify authentication activity that may require further investigation.

---

## Search 1 – Failed Logins

**Objective:** Identify failed login attempts by user and source IP address.

**SPL Search:**

```spl
index=bank_lab action=failure
| stats count by user src_ip
```

**Results:**

- Total failed-login events: 97
- User/IP combinations returned: 38
- Highest count: `kwilliams` from `192.0.2.88`, with 12 failed attempts.
- The IP `203.0.113.45` appeared across multiple user accounts, with 3 failed attempts for each listed account.

**Observation:**

The results show repeated failed login attempts across multiple accounts. The source IP `203.0.113.45` appeared against many different users, which warrants investigation for possible password-spraying activity. The account `kwilliams` also had 12 failed attempts from `192.0.2.88` and should be reviewed.

---

## Search 2 – Successful Logins After MFA Denials

**Objective:** Identify MFA-denied events and check whether a successful login occurred afterward from the same user and source IP.

**First SPL Search – MFA Denials:**

```spl
index=bank_lab reason=mfa_denied
| stats count by user src_ip
```

**MFA Denial Results:**

- User: `kwilliams`
- Source IP: `192.0.2.88`
- MFA-denied events: 12

**Follow-up SPL Search – Successful Login:**

```spl
index=bank_lab user="kwilliams" src_ip="192.0.2.88" action=success
| table _time user src_ip app
| sort _time
```

**Successful Login Result:**

- Matching successful login events: 1
- User: `kwilliams`
- Source IP: `192.0.2.88`
- Raw event timestamp: `2026-10-20 23:35:28`
- Splunk displayed time: October 21, 2026, 3:35:28 AM
- Application: `online_banking`
- Authentication method: `mfa_push`
- Country: United States
- Device: mobile

**Observation:**

Twelve MFA-denied events and one successful login were identified for the same user and source IP. This activity warrants further investigation to understand the authentication sequence and determine whether the successful login was legitimate.

---

## Search 3 – Successful Logins from Non-Active Accounts

**Objective:** Identify successful login events associated with employee accounts that are not marked as active.

**SPL Search:**

```spl
index=bank_lab action=success
| lookup employee_directory.csv user OUTPUT full_name department job_role account_status
| where account_status!="active"
| table _time user full_name department job_role account_status src_ip app
| sort _time
```

**Results:**

- Successful login events from non-active accounts: 4
- User: `rpatel` (Raj Patel)
- Account status: `terminated`
- Source IP: `198.51.100.77`
- Application: `teller_portal`

**Event Timestamps:**

- October 19, 2026, 12:47:03
- October 19, 2026, 17:15:40
- October 20, 2026, 13:02:18
- October 20, 2026, 20:30:55

**Observation:**

Four successful login events were identified for Raj Patel, whose account was marked as terminated. All four events came from the same source IP and accessed the teller portal. These logins should be investigated because the account should no longer be active.

---

## Search 4 – Employee Account Status Summary

**Objective:** Review the number of employee accounts in each account-status category.

**SPL Search:**

```spl
| inputlookup employee_directory.csv
| stats count by account_status
```

**Results:**

| Account Status | Number of Accounts |
|---|---:|
| active | 18 |
| on_leave | 1 |
| terminated | 1 |
| **Total** | **20** |

**Observation:**

The employee directory contains 20 accounts. Eighteen are active, one is on leave, and one is terminated. This summary helps identify accounts that may require additional access monitoring.

---

## Search 5 – Successful Logins from Suspicious IP Addresses

**Objective:** Identify successful login events associated with IP addresses classified as suspicious or known-bad in the IP reputation lookup.

**SPL Search:**

```spl
index=bank_lab action=success
| lookup ip_reputation.csv src_ip OUTPUT reputation network_owner geo_country notes
| where reputation="known_bad" OR reputation="suspicious"
| table _time user src_ip reputation network_owner geo_country app
| sort _time
```

**Results:**

The search returned five successful login events from suspicious or known-bad IP addresses.

- **jmartinez:** Four events from `203.0.113.45`, marked `known_bad`, associated with Bulletproof Hosting (fictional), Romania.
- **kwilliams:** One event from `192.0.2.88`, marked `suspicious`, associated with Anon VPN Exit (fictional), United States.

**Observation:**

Successful logins from these IP addresses should be investigated further because the IP reputation data identifies them as suspicious or known-bad.

---

## Dashboard – Lakeshore Login Watch

**Dashboard Name:** `Lakeshore Login Watch`

**Dashboard Panels:**

| Panel | Visualization | Result |
|---|---|---:|
| Failed Logins | Single Value | 97 |
| Hourly Failed Logins | Line Chart | Hourly trend |
| Suspicious Successful Logins | Table | 5 events |
| Time Range Picker | Dashboard control | All Time |

**Dashboard Purpose:**

The dashboard provides a centralized view of failed login activity and successful logins from suspicious or known-bad IP addresses. It helps an analyst monitor authentication activity and identify events that may need further investigation.

---

## Alerts

### Alert 1 – Password-Spray-Detection

**Objective:** Identify source IP addresses associated with failed login attempts against multiple user accounts.

**SPL Search:**

```spl
index=bank_lab action=failure
| stats dc(user) as users_targeted count as failed_attempts by src_ip
| where users_targeted>=5
```

**Alert Configuration:**

- Schedule: Every 5 minutes
- Trigger condition: Number of Results is greater than 0
- Trigger action: Add to Triggered Alerts
- Severity: High
- Trigger mode: Once

**Trigger Record:**

- Status: Triggered
- Trigger time: November 30, 2026, 21:09:32 UTC
- Display mode: Digest

**Purpose:**

This alert identifies source IP addresses associated with failed login attempts against five or more distinct user accounts. It helps flag potential password-spraying activity for investigation.

### Alert 2 – Non-Active Account Login Detection

**Objective:** Identify successful login events associated with terminated or on-leave employee accounts.

**SPL Search:**

```spl
index=bank_lab action=success
| lookup employee_directory.csv user OUTPUT full_name account_status
| where account_status="terminated" OR account_status="on_leave"
| table _time user full_name account_status src_ip app
```

**Alert Configuration:**

- Schedule: Every 5 minutes
- Trigger condition: Number of Results is greater than 0
- Trigger action: Add to Triggered Alerts
- Severity: High
- Trigger mode: Once

**Trigger Record:**

- Status: Triggered
- Trigger time: November 30, 2026, 21:13:00 UTC
- Display mode: Digest

**Purpose:**

This alert identifies successful login events associated with terminated or on-leave employee accounts. It helps flag potentially unauthorized account access for investigation.

---

## Project Conclusion

This Splunk project demonstrates the use of SPL searches, lookup tables, authentication event analysis, dashboard monitoring, and scheduled alerts to investigate potentially suspicious login activity.

The investigation identified repeated failed login attempts, MFA denials followed by a successful login, successful logins associated with a terminated account, and successful logins from IP addresses classified as suspicious or known-bad.

These findings demonstrate how security monitoring and investigation techniques can help identify authentication events that require additional review.
