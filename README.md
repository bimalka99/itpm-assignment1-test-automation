# ITPM Assignment 1 - Playwright Test Automation

## Setup Instructions

### 1. Install prerequisites
- Python 3.11 or 3.12
- Google Chrome (optional)

### 2. Install dependencies
Run the following commands:

pip install --upgrade pip  
pip install playwright openpyxl  
playwright install  

### 3. Run the test script

py test_automation.py --excel "Assignment 1 - Test cases.xlsx" --url "https://www.pixelsuite.com/chat-translator"

### 4. Results
- Results will be automatically saved in the Excel file under:
  - Actual output
  - Status

## Files included
- test_automation.py
- Assignment 1 - Test cases.xlsx
