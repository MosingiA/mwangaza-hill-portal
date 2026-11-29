# Mwangaza Hill Portal

A sample school portal for a fictional Nairobi school, built as a single-page front-end demo with plain HTML, CSS and JavaScript (no frameworks, no build step).

**Live demo:** https://YOUR-USERNAME.github.io/mwangaza-hill-portal/

## What it does

- **Student:** results with grades and class position, weekly timetable, attendance calendar, notices.
- **Parent:** the same results and attendance for their child, plus a Fees page with a simulated M-Pesa payment.
- **Teacher:** class register, mark entry with live grades and class statistics, personal timetable, posting notices.
- Light and dark themes, responsive down to phone width, keyboard accessible.

## Demo logins

The sign-in form is pre-filled. Password for every role: `demo123`.

| Role | Sign-in |
| --- | --- |
| Student | `MHA/2024/0318` |
| Parent | `0712 345 678` |
| Teacher | `pkamau` |

## Run locally

Open `index.html` in a browser. No install needed.

## Notes

- The school, the people, the marks and the amounts are all made up.
- Data lives in memory, so everything resets when the page is refreshed.
- The M-Pesa flow is a simulation. No money moves and nothing is sent to Safaricom.
- Sign-in is a front-end demo, not real security.

## Roadmap

- Node/Express and SQLite backend with real authentication
- Daraja (M-Pesa) sandbox STK push
- Tests and GitHub Actions
- Report-card PDF export
