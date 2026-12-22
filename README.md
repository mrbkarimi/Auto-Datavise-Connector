# Auto Datavise Connector (StructAuto)

The Windows program that runs your [Auto Datavise](https://mystructauto.com/datavise/) analyses on your own PC. You work in the browser, and the connector does the calculations.

[![Launch Web App](https://img.shields.io/badge/Execute-Web%20App-0078D4?style=for-the-badge)](https://mystructauto.com/datavise/)

## What Auto Datavise does

- Prepares your data: missing values, outliers, new features and feature selection
- Draws 19 types of exploratory chart
- Trains and tunes 13 regression models, with blending and stacking
- Explains the results with SHAP, partial dependence and robustness tests
- Predicts new records, finds clusters and writes a PDF report

## Set up

1. Register on the [Auto Datavise page](https://mystructauto.com/datavise/) with your email address. Requests are reviewed, and you receive your Datavise key by email when yours is approved.
2. Download the installer from [Releases](https://github.com/mrbkarimi/Auto-Datavise-Connector/releases/latest) and run it. Python and administrator rights are not needed.
3. Start **StructAuto Datavise Connector** from the Start menu and paste your key. The first start can take a minute.
4. Keep the connector's window open. When the web page says "Connector online", choose an Excel or CSV file and begin.

The installer is not digitally signed, so Windows may say that the publisher is unknown. The release notes give the file's SHA-256 fingerprint, so you can check your download:

```powershell
Get-FileHash .\StructAuto_Datavise_0.2.0_Setup.exe
```

## Requirements

- Windows 10 or 11, 64-bit
- About 2.5 GB of free disk space
- An internet connection and an approved Datavise key

## Your data

Your data file is never uploaded. The web page receives column names, statistics, metrics and charts, and a scatter chart contains the values of the points it shows. The website deletes these results after a day. Finished analyses are saved in `Documents\StructAuto_Datavise` on your PC.

Keep your Datavise key private. Do not include it in screenshots or issues.

## About this repository

This repository holds the installer and these instructions. It does not contain the source code.

Developed by **M. Reza B. Karimi, Structural Engineer**. © 2026 M. Reza B. Karimi. All rights reserved.
