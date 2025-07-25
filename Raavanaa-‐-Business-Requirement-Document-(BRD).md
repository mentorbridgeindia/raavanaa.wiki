# Raavanaa - Business Requirements Document (BRD)

## Overview
**Raavana** is a unified platform built to connect institutions, students, and recruiters through a skill-driven ecosystem. The system simplifies recruitment, empowers students to showcase their skills, and enables institutions to manage and highlight talent efficiently.



## Modules Breakdown
### 1. **Admin (Institution) Module**

#### Purpose

The Admin module empowers institutional administrators to manage their branded subdomain app, students, departments, recruitment drives, and reporting.

#### Core Features

* Create and manage institution profile
* Customize theme, logo, and appearance
* Manage departments/groups
* Post and manage recruitment drives
* Define eligibility criteria
* Send drive notifications and reminders
* View and manage drive applications
* Create recruiter credentials
* Mark drive status (In Progress, Completed)
* Post updates to social media
* View dashboards (drives summary, success metrics)

#### Functional Requirements

* Admin can create groups (departments)
* Admin can launch a recruitment drive with rounds, dates, and descriptions
* Admin can approve/reject applications
* Admin can assign recruiters
* Admin receives real-time drive statistics

---

### 2. **Student Module**

#### Purpose

This module supports student onboarding, resume management, skill tracking, drive applications, and personalized growth recommendations.

#### Core Features

* Create and manage profile
* Upload resume (auto-parsed to update profile)
* Apply to eligible drives
* Receive AI-based suggestions for self-intro and resume
* View drive status and results
* Explore resume templates and download in DOC
* Choose and publish a portfolio site (from given templates)
* Get learning suggestions (YouTube, Udemy, etc.)

#### Functional Requirements

* Student receives email alerts for drive invites
* Resume parser reads uploaded resumes and updates skills, experience, etc.
* Students can preview their application status and progress
* Portfolio pages can be shared via public link

---

### 3. **Recruiter Module**

#### Purpose

To enable recruiters to evaluate, score, and shortlist candidates using data-driven tools.

#### Core Features

* Recruiter login (temporary credential)
* View candidate list per drive
* See skill matrix of candidates
* Provide scores and feedback (visible only to recruiters)
* ATS score generation for resumes (if JD is provided)
* View profile snapshots with resume

#### Functional Requirements

* Recruiters access drive-specific pages using credentials
* AI-powered insights provide candidate analysis
* Recruiters mark application statuses (e.g., Shortlisted, Not Fit)
* Can compare applicants with JD

---

## Advantages by Stakeholder

### 🎓 For Students

* Builds a strong online skill profile
* Improves chances of shortlisting via ATS support
* Personalized learning and resume suggestions
* Downloadable resume templates
* Public portfolio creation

### 🏫 For Institutions

* Simplifies campus recruitment process
* Offers central control of departments and drives
* Builds institutional branding via theme and logo control
* Provides performance metrics and insights

### 🧑‍💼 For Recruiters

* One-stop portal to screen and score candidates
* Reduces manual filtering with AI and ATS tools
* View candidate insights before interviews
* Shortlisting becomes data-driven

---

## Next Steps

This BRD serves as the foundational document for design and implementation. Further detailing can be done in the Functional Requirements Specification (FRS), UI wireframes, and Data Flow Diagrams (DFDs).
