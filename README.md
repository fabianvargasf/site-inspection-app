# Site Inspection App

A mobile app that replaced a multi-sheet Excel file for inspecting driving test sites in Costa Rica. I built it in 2026 for the General Directorate of Road Safety Education (DGEV), as my university community service project.

This repository is a case study. The app and its data belong to the institution, so the source files and inspection records are not published here. The screenshots show test data, and the site name was replaced.

## Screenshots

| Home | Sections | Risk detail | Automatic score |
|---|---|---|---|
| ![Home screen with buttons to start or view inspections](screenshots/home.png) | ![Inspection sections, all marked as completed](screenshots/sections.png) | ![Detail of a risk with level, corrective action, and status](screenshots/risk.png) | ![Evaluation screen with a score of 100 and points by area](screenshots/evaluation.png) |

The app is in Spanish, the language its users work in.

## The problem

Inspectors recorded each visit in an Excel file with several sheets, often from a phone while walking the site.

- Nothing checked the data, so invalid values went unnoticed
- Photos were linked by hand, cell by cell
- The score had to be worked out from the spreadsheet

## What I built

- **Guided inspections:** forms for facilities, power, internet, computer lab, and driving track, plus a risk log
- **Data validation:** each field accepts only the right type of value
- **Photo evidence:** pictures taken with the phone are saved with their inspection
- **Automatic scoring:** a 0 to 100 score by area, with overall, practical, and theory results
- **Connection warnings:** the app tells the inspector when there is no internet and data cannot be saved

## How it works

```mermaid
flowchart LR
  A[Inspector's phone] --> B[Power Apps canvas app]
  B --> C[Power Fx: validation and scoring]
  B <--> D[SharePoint lists: 9 related lists]
  E[Microsoft Entra ID] --> B
```

| Layer | Technology |
|---|---|
| Interface | Power Apps canvas app, 15 screens |
| Logic | Power Fx |
| Data | SharePoint Online, 9 lists |
| Sign-in | Microsoft Entra ID |

## Decisions

- **Power Apps instead of a custom web app:** the institution already had Microsoft 365, so there was no extra cost, and sign-in was already solved.
- **Scoring inside the app instead of Power Automate:** inspectors see the result right away, even while filling in the form.
- **One list per section:** each section is saved on its own and linked to its inspection.

## Results

- An inspection can be completed from start to finish on a phone, without the Excel file
- The automatic score was checked against the original spreadsheet using a sample inspection
- An inspector tested the app, and his feedback changed the navigation, the photo album, and the evaluation screen
- I delivered a user manual and a technical manual

## Known limitations

- It needs an internet connection to save data
- Exporting reports and sending notifications are future improvements

## My role

I worked on the project from start to finish: requirements with an inspector, data model, app, testing, and documentation. It took 154 hours between September and December 2026.

[Fabián Vargas on GitHub](https://github.com/fabianvargasf) · [LinkedIn](https://www.linkedin.com/in/fabianvargasf)
