# Center for Children and Families: Attendance Tracker

## Introduction
This project is partnered with the Center for Children and Familes at UTD, and our focus is on building an attendance tracker for the Play With Me Program. The Play With Me program is a program targeted at children ages 0-3 and their parents, and aims to foster strong parent-child relationships through semi-structured play.

## Wiki Contribution Guide
Create a wiki page for your semester if it doesn't exist yet, also if you haven't authenticated your machine using an ssh key you can do that [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)

1. You can then clone this wiki locally
```bash
git clone github.com:UTDallasEPICS/Center-for-Children-and-Families-Attendance-Tracker.wiki.git
```
2. Make your changes then commit and push

For markdown use this [cheat sheet](https://www.markdownguide.org/cheat-sheet/)

For any files/images you include in your changes store them in an assets folder for your semester *Eg. Fall25/*

## Conceptual Overview

The purpose of this project is 
- Provide a streamlined way to track attendance of interns and families
- Integrate with their existing database to automate updates
- Provide an interface for interns to upload work

### USER/ROLES

## Student Intern

Student Interns are UTD students who support program delivery on-site.

**Interns can:**
- Clock in and clock out for their own shifts.
- View their own attendance history and total hours.
- Check in and check out participants during program sessions at their assigned site.
- View participant and family information needed during active work hours.
- Submit absence requests for upcoming shifts.

---

## Student Worker

Student Workers provide additional operational support at a program site.

**Student Workers can:**
- Do everything a Student Intern can do.
- Help manage participant check-in and check-out during program time.
- View live attendance for interns and participants at their assigned site.
- Access basic site information such as program times and location details.

---

## Site Manager

Site Managers oversee day-to-day operations at a specific site.

**Site Managers can:**
- Do everything a Student Worker can do at their assigned site.
- View live attendance status for all interns, student workers, and participants at their site.
- Review attendance history and patterns (for example, repeated absences).
- Approve or deny intern and student worker absence requests.
- Receive alerts when participants miss required days or when interns are late or absent.
- View and track which parent or guardian dropped off a participant each day.

---

## Admin (CCF Program Admin)

Admins are CCF staff who manage the overall system and all sites.

**Admins can:**
- Do everything a Site Manager can do across all sites.
- Create, edit, and deactivate user accounts (interns, student workers, site managers, admins).
- Assign roles and site placements for interns and student workers.
- View participant and family information across all sites when required for coordination.
- Configure site-level settings such as schedules, program times, and alert rules.
- Access system-wide attendance summaries and reports for program evaluation.

## Functional Requirements

### Attendance Tracking Functionality

### Intern Reflection Functionality

### Login Functionality

### Database Integration Functionality

### System Administration Functionality

## Tech Stack
- Frontend/Backend - Nuxt.js
- Database - **Confirm with project partner**
- Testing - **To be decided**
