# IT Request Triage Automation

**Turning a manual request spreadsheet into an organized, self-monitoring queue for a small IT team, using Google Workspace.**

![Status](https://img.shields.io/badge/status-approved%20%26%20going%20live-brightgreen) ![Platform](https://img.shields.io/badge/platform-Google%20Workspace-blue) ![Focus](https://img.shields.io/badge/focus-process%20automation%20%26%20privacy-purple)

---

## Overview

I manage IT for a multi-site human services organization supported by a four-person IT team. People we serve, their support staff, and family members call our remote support agents when something breaks, and the agent submits an IT request through a Google Form. Everything after that was manual.

This project replaced that manual follow-through with an automated queue that sorts and flags requests, reminds the team about open work, notifies the right people, and keeps a clean record of finished work, while protecting the personal information of the people we serve.

> This is a write-up of the design and process. The code is intentionally not published.

## Status

| Stage | When |
|-------|------|
| Built and tested on a test copy of the sheet | Nov – Dec 2026 |
| Demoed to the IT team; approved for day-to-day use, with requested changes | Dec 2026 |
| All requested changes built and tested | Dec 2026 |
| Live rollout | Dec 2026 |
| 2-week follow-up to collect results and feedback | Dec 22, 2026 |

## The Problem

Requests already arrived in a shared sheet through the form. The gap was everything after that:

- Status was tracked by hand in one long, unsorted list
- Nothing reminded the team about requests that had stalled
- Repeat requests about the same issue weren't connected
- Finished work had no consistent record of who resolved it or how long it took

## Tools

| Tool | Purpose |
|------|---------|
| Google Forms | Request intake by remote support agents |
| Google Sheets | Active queue, resolved records, and a simplified view |
| Google Apps Script | Automation, triggers, and email |
| Gmail | Confirmations, notices, and reminders |

## How It Works

### Intake
- Agents submit the form: the individual's name, county (dropdown), issue type (dropdown of our equipment and common issues), troubleshooting already tried, and notes.
- Each request gets an ID (REQ-0001, REQ-0002, ...) and lands in an **Active Queue** tab automatically.

### Triage
- **IT assigns priority** (Low, Medium, High, Urgent) after the request comes in. Agents no longer choose it.
- New requests show **"Needs priority"** and stay at the top until IT sets one.
- Urgent requests are color-coded red.
- All open requests for the same person are **grouped together**, while each one is still worked separately.
- **Duplicate detection** flags a new request when the same person already has an open request for the same issue type.

### Follow-up reminders
- Every open request gets **repeating reminders until it's resolved**: every 3 days for local counties and every 7 days for all other counties, regardless of priority.
- Reminders go to **each IT team member's email** and list the request number, county, priority, and issue type, never names.

### Email notifications
- **Confirmation** to the agent who submitted the request (request number only, no personal details)
- **New request notice** to the IT team
- **Status change notice** to the submitter and the senior IT manager every time the status changes

### Records and views
- Setting a request to **Resolved** moves it to a **Resolved** tab with the date, who resolved it, and days to resolve.
- A **Simple View** tab gives a read-only, table-style view (branded header, striped rows) showing name, county, issue, days in queue, and troubleshooting. People with multiple requests are shaded in alternating purples so groups don't blend together, and urgent rows stay red. I added this because a teammate wanted a less busy screen.
- Back-end tracking columns are hidden to keep the sheet clean.

### Data protection
- Only **Priority, Status, and IT notes** can be edited. Everything that comes from the form or the automation is locked, and the Resolved tab and Simple View are fully locked.
- Reminder and notice emails leave names out; details stay in the access-controlled sheet.
- The form collects no client identifiers beyond name and county.

## Workflow

```
Agent takes call → Form submitted → Request ID assigned → Active Queue
   → Confirmation to agent  +  New request notice to IT
   → "Needs priority" at top → IT sets priority (Urgent = red)
   → Grouped with the person's other open requests, duplicate check
   → IT works the request; every status change notifies submitter + senior manager
   → Reminders every 3 days (local) / 7 days (other counties) until resolved
   → Resolved → moved to Resolved tab with date, resolver, days to resolve
```

## How I Approached It

- **Requirements first.** I mapped the existing manual process and its gaps before building anything.
- **Designed with the users.** Remote agents and the IT team both use this sheet, so I kept the agents' form simple and moved decisions like priority to IT.
- **Tested before go-live.** I built everything on a test copy with a written test checklist, and used a test mode so every email went only to me during testing.
- **Stakeholder review.** I demoed the system to the team. They approved it and asked for changes: IT-assigned priority, county-based reminders, grouping by person, confirmation and status emails, and reminders to individual team members. I implemented all of them.
- **Privacy and access control.** Locked form-fed columns and records, and kept names out of every email.
- **Documentation.** I wrote a non-technical setup guide with a test checklist and go-live steps.

### Real issues found and fixed during testing

| Issue | Fix |
|-------|-----|
| Resolving two grouped requests back to back moved the wrong row | Tracked each request by its ID instead of its row position |
| Re-running the one-time import of old requests created duplicates | Made the import skip anything already in the sheet, plus a cleanup that merged the copies without losing data |
| The county answer wasn't being captured because of how the question was worded | Matched the form question more flexibly |

## Results

*Coming soon.* The system is going live now, and I'll add real results and team feedback after the 2-week follow-up on December 22, 2026.

## Related Tooling: IT Team Task Tracker

Alongside triage, I built a task tracker in Google Sheets at my senior manager's request, so he could assign work to each team member and track progress in one place. It has a main Tasks tab, automatically filled personal tabs for each team member, color-coded status dropdowns, and a Completed tab that keeps a history. Team members can only change their own task status, while the manager keeps full control.

## What I Learned

- **Map the current process before automating.** Checking the form's settings showed intake was already automated, which pointed me to the real gap: follow-through.
- **Design for everyone who touches the system.** The agents' form stays quick, and IT makes the judgment calls.
- **Test on a copy, with emails redirected.** Every real bug in this project was caught before anyone depended on the system.
- **Stakeholder feedback makes it better.** The team's requested changes, like county-based reminders and the Simple View, made the tool fit how we actually work.
- **Privacy is a design choice.** Deciding up front what each email and each user can see kept personal information where it belongs.

---

*Part of my IT and cybersecurity portfolio. All organization-specific and personal data has been removed, and the source code is intentionally not published.*
