# Project Pulse: AI Project Status and Risk Early-Warning Agent

A self-initiated project that flags project risks early and drafts the weekly status report. The project manager reviews and sends it.

## Problem
Chasing updates, spotting risks and writing status reports takes time, and warning signs can be missed.

## How it works
1. The project manager maintains tasks in Google Sheets
2. Apps Script rates each open task Red, Amber or Green
3. Gemini drafts the summary, risks, mitigations and next actions
4. A Gmail draft is created for review
5. Counts are saved to a History tab
6. A weekly trigger runs it every Friday

## Risk rules
- **Red:** blocked or overdue
- **Amber:** no update for over 7 days, late to start, or due within 5 days and under 50% complete
- **Green:** none of the above

## Benefits for project managers
- Less manual report preparation
- Consistent, explainable risk ratings
- Earlier visibility of blockers and stale tasks

## Tools
Google Sheets, Apps Script, Gemini 3.1 Flash-Lite, Gmail

## Limitations
Prototype using fictitious data. It flags warning signs and does not predict outcomes. AI text needs human review.
