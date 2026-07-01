# digital-forensics-usb-incident-investigation

# Digital Forensics & Steganography Incident Investigation

## Overview
This project simulates and investigates a suspicious USB incident from a digital forensics perspective. The investigation focused on identifying hidden files, disguised file types, metadata inconsistencies, steganography, and malicious script behavior.

## Objectives
- Analyze suspicious files inside a simulated USB environment.
- Identify file type mismatches and renamed files.
- Investigate hidden files and metadata manipulation.
- Detect sensitive data hidden inside an image using steganography.
- Analyze a suspicious Bash script and desktop launcher.
- Document findings and recommend remediation steps.

## Tools Used
- Linux Command Line
- file
- stat
- strings
- grep
- unzip
- steghide
- Bash

## Investigation Summary
The investigation identified multiple suspicious indicators, including renamed files, hidden files, inconsistent timestamps, a ZIP archive disguised as a document, hidden data embedded inside an image, and a Bash script designed to delete files from the simulated USB directory.

## Key Findings
- A document file was disguised as another file type.
- Hidden files were discovered during directory analysis.
- Metadata inconsistencies suggested possible tampering.
- Sensitive data was hidden inside an image using steganography.
- A suspicious executable script was identified as destructive.
- A desktop launcher was used to make the script appear like a normal report file.

## Skills Demonstrated
- Digital forensics investigation
- File signature analysis
- Metadata analysis
- Steganography detection
- Bash script analysis
- Incident documentation
- Evidence-based reporting

## Disclaimer
This project was completed in a controlled lab environment for educational purposes only. No real data or real systems were involved.
