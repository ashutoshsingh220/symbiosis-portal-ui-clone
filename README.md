# Symbiosis Examination Portal UI Clone

A front-end academic portal project built with **HTML, CSS, and JavaScript** that recreates the experience of a university-style examination and results website.

This project includes:
- a landing portal flow
- PRN-based result access simulation
- semester-wise result viewing
- a student results dashboard
- exam rules access through PDF

The site is designed as a **static portal-style web interface** with navigation, form interactions, and controlled result access logic.

## Overview

The project simulates a student examination portal where users can:
- enter a PRN to access the result area
- navigate between timetable, results, convocation, and examination rules
- open semester result PDFs
- interact with a student-facing results screen

It is a good showcase project for:
- front-end UI replication
- academic portal interface design
- DOM manipulation with JavaScript
- controlled navigation and access-flow simulation

## Features

- Multi-page academic portal structure
- PRN-based login simulation
- Semester selection and result-opening flow
- Custom retry / server-busy style interaction logic
- PDF-based result and examination rule viewing
- Institutional portal-inspired layout with branding assets

## Tech Stack

- HTML5
- CSS3
- JavaScript

## Project Structure

- `index.html`  
  Redirect entry point to the main portal page.

- `forms/resultview.html`  
  Main examination portal page with results login, timetable section, convocation section, and exam rules access.

- `student.html`  
  Student result dashboard with semester selection and result-opening flow.

- `style.css`  
  Shared styling for the portal UI.

- `results/`  
  Semester result PDF files.

- `exam_rules.pdf`  
  Examination rules document opened from the portal.

- `logo.png`, `rightlogo.png`  
  Branding assets used in the header.

## How It Works

### Main Portal Flow
- The user opens the site through `index.html`
- The page redirects to `forms/resultview.html`
- The user enters a PRN in the results login section
- The portal uses JavaScript logic to simulate controlled access behavior

### Student Result Flow
- After the allowed PRN flow succeeds, the user reaches `student.html`
- The student selects a semester
- For semesters 1 to 4, the corresponding PDF opens directly
- Semester 5 includes an additional seat number verification flow

## Run Locally

Because this is a static front-end project, you can run it directly in a browser.

### Option 1
Open:

```text
index.html
```

### Option 2
Use VS Code Live Server for a cleaner local preview.

## Why This Project Is Useful

This project demonstrates:
- practical front-end structuring of a real-world style portal
- JavaScript-based access flow handling
- PDF linking and resource organization
- UI recreation for institutional / dashboard-style websites

## Resume-Ready Description

**Symbiosis Examination Portal UI Clone | HTML, CSS, JavaScript**

- Developed a multi-page academic examination portal interface inspired by a university results website using HTML, CSS, and JavaScript.
- Implemented PRN-based result access simulation, semester-wise result navigation, and PDF-based document viewing.
- Built student-facing result workflows with controlled access logic, semester selection, and validation behavior.
- Designed a structured portal-style UI with navigation sections for results, timetable, convocation, and examination rules.

## Important Note

This project is a **front-end academic portal simulation / UI clone** created for learning and development purposes.

It is not an official university portal and should be presented as:
- a UI/UX recreation project
- a static educational web application
- a front-end practice project

## Suggested GitHub About Text

`A front-end academic examination portal UI clone built with HTML, CSS, and JavaScript.`

## Suggested GitHub Topics

- `html`
- `css`
- `javascript`
- `frontend`
- `web-development`
- `ui-clone`
- `portal-ui`
- `academic-portal`
- `results-portal`

