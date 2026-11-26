# PROG101 Assignment 1: FloodWatch SL

**Course:** PROG101 Principles of Programming Logic and Design, Limkokwing University of Creative Technology, Sierra Leone
**Examiner:** Elijah Fullah
**Student:** [Your Name] (ID: [Your Student ID])

## Project summary

FloodWatch SL is a **logical design** (no source code) for a community flood early warning system for Freetown's flood-prone settlements such as Kroo Bay, Susan's Bay, Regent and Kissy Brook. It turns rainfall readings, river level readings and verified community reports into a colour-coded risk level (GREEN, YELLOW, ORANGE, RED) and sends SMS alerts so that people with basic phones get warning in time.

## Problem

Freetown floods every rainy season, and the 14 August 2017 Regent mudslide and floods showed how deadly late or missing warnings can be. Residents of informal settlements often have no reliable, simple way to know when danger is close.

## Repository contents

| File | Description |
|------|-------------|
| `PROG101_Report.docx` | Full report (rationale, algorithm, pseudocode, flowcharts, modules, outputs, references) |
| `pseudocode.txt` | Complete pseudocode for all modules and functions |
| `flowcharts/` | Main flowchart, ClassifyRisk flowchart, SendAlerts flowchart (PNG) |
| `README.md` | This file |

## Design highlights

- **Computational thinking:** decomposition, pattern recognition, abstraction, algorithm design
- **Decision structures:** nested IF / ELSE IF for risk classification, SELECT CASE for messages
- **Repetition structures:** WHILE (monitoring cycle, SMS retries), FOR EACH (zones, reports), FOR (subscribers)
- **Modular design:** Main, Initialise, ProcessZone, ValidateReading, CountCommunityReports, ClassifyRisk, BuildAlertMessage, SendAlerts, SubmitCommunityReport
- **Boolean logic:** AND / OR combinations of five flags (rainHigh, rainMed, riverHigh, riverMed, manyReports)

## SDGs supported

SDG 11 (Sustainable Cities and Communities), SDG 13 (Climate Action), SDG 9 (Industry, Innovation and Infrastructure), SDG 17 (Partnerships for the Goals).

## Open source and Digital Public Good

The design is intended to be released under an open licence (for example MIT or Apache 2.0) so that district councils, NGOs and universities can adapt it and so it can be assessed against the Digital Public Goods Standard.

## Author

[Your Name], PROG101, Semester 01 (September 2026 to January 2027)
