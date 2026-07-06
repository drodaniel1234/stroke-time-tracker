# Stroke Time Tracker

[Live Demo](https://drodaniel1234.github.io/stroke-time-tracker-v1.3/)

A lightweight, front-end-only workflow tool designed for stroke and telestroke physicians to securely log real-time clinical timestamps across multiple active cases simultaneously.

## 🎯 The Clinical Problem
Managing concurrent acute stroke codes (e.g., "door-to-needle" times) creates significant cognitive load. Standard EHR interfaces are often too clunky for rapid, real-time logging during an emergency, leading to documentation delays or inaccurate timestamping. 

## 💡 The Solution
This tracker provides a frictionless, immediate interface to log critical telestroke milestones on the fly:
* Time Paged
* Returned Page
* CT Reviewed
* TNK Decision Time
* Time to Transfer

## 🔒 Architecture & Security
* **Front-End Only:** Built with HTML/Vanilla JS. 
* **Zero PHI Risk:** There is no backend, no database, and no data retention. Refreshing or closing the browser clears the state completely, acting as a secure, ephemeral scratchpad for the physician.

## 🚀 Usage
Simply open the `index.html` file in any modern browser, or visit the live deployment link above.

## 🔮 Future Roadmap: The Automated Stroke Copilot Pipeline
Currently, this tool functions as a standalone, secure scratchpad. The ultimate clinical objective is to integrate this front-end interface into a comprehensive, zero-duplicate data entry workflow:

1. **Real-Time Capture:** The physician logs timestamps using this tool during the acute code.
2. **Automated Documentation:** The captured metrics securely pipe into the EHR to auto-populate the final Telestroke Note.
3. **Quality Extraction:** Downstream tools, like the *Telestroke Quality Metric Extractor*, seamlessly pull those validated timestamps directly from the note for hospital reporting.

This closed-loop system is designed to eliminate the retrospective charting burden, minimize cognitive load, and ensure high-fidelity data capture from the bedside to the administrative dashboard.

## Disclaimer
This repository contains experimental prototype code intended solely for research, demonstration, and educational purposes. It is not an FDA-cleared medical device, nor is it a substitute for independent clinical judgment. All final clinical determinations remain the strict responsibility of the treating physician. Do not use this software for direct patient care.
