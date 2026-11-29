# IT3040 - ITPM Assignment 1: Transliteration Accuracy Testing

## 📌 Project Overview
This project automates the testing of the Chat Sinhala transliteration tool available at [pixelsuite.com/chat-translator](https://www.pixelsuite.com/chat-translator).  
It contains **50 test cases** designed to fail (i.e., the system produces incorrect output) covering 24 Singlish input types as specified in the assignment.

The automation uses **Playwright** with Python to:
- Read test cases from an Excel file (`Assignment 1 - Test cases.xlsx`)
- Input each Singlish phrase into the web application
- Capture the actual Sinhala output
- Compare with expected output and mark status (Pass/Fail)

## 📁 Repository Structure
├── test_automation.py
├── Assignment 1 - Test cases.xlsx
├── requirements.txt
└── README.md

## 🛠️ Prerequisites
- **Python 3.11 or 3.12** installed ([python.org](https://python.org))
- **Google Chrome** (recommended) or any Chromium-based browser
- **Git** (optional, for cloning)

## 📦 Installation & Setup

### 1. Clone or download the repository
```bash
git clone <https://github.com/anujaananda/ITPM-Assignment-test-automation>
cd D:\IT23808966\test_automation\test_automation

## Install required Python packages
    pip install playwright openpyxl

## Install Playwright browsers
    playwright install

 ## Running the Tests  
 python "IT23808966_test_automation.py" --excel "IT23808966_Assignment 1 - Test cases.xlsx" --header-row 1 --input-col "Input" --expected-col "Expected output" --actual-col "Actual output" --status-col "Status" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 10000 --retry-wait-ms 3000 --retries 12 --type-delay-ms 150 --slow-mo-ms 500 --save-every 1 --keep-open  

## 👨‍💻 Author
- Registration Number: **IT23808966**
- Course: BSc (Hons) in Information Technology, Year 3
- Module: IT3040 – ITPM
