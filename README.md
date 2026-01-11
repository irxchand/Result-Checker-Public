
# Result-Checker
Contains Result Checker for SIT and SAII by using just the name of the student.
Subject: README – Automated Result Checker (SIT & SAII)

# Automated Result Checker – SIT & SAII

## Overview

This project automates **PRN lookup** and **result PDF retrieval** for **Symbiosis Institute of Technology (SIT)** and **Symbiosis Academy of International Education (SAII)** using **GUI automation**.

It eliminates manual seat-number trial-and-error by:

* Resolving **PRN from student name** (exact + fuzzy matching)
* Calculating **seat number ranges intelligently**
* Automatically submitting seat numbers and downloading result PDFs

---

## Project Structure

```
.
├── Result Checker SIT.py
├── Result Checker SAII.py
├── SIT Student Details.xlsx
├── SAII Student Details.xlsx
```

---

## Files Description

### 1. `Result Checker SIT.py`

Automates result checking for **SIT branches**.

**Supported Branches**

* civil
* cse
* entc
* mech
* aiml
* rna

**Modes**

* **Name → PRN Mode**
* **Result Mode**

  * Accurate (full branch range)
  * Fast (optimized seat window)

Uses `SIT Student Details.xlsx` for name → PRN resolution. 

---

### 2. `Result Checker SAII.py`

Automates result checking for **SAII programs**.

**Supported Branches**

* bba
* bsc

**Modes**

* **Name → PRN Mode**
* **Result Mode**

  * Accurate
  * Fast

Uses `SAII Student Details.xlsx` for name → PRN resolution. 

---

### 3. `SIT Student Details.xlsx`

Excel mapping file with columns:

* `Sr.No`
* `Name`
* `PRN`

Required for SIT automation. Must be in the **same directory** as the SIT script.

---

### 4. `SAII Student Details.xlsx`

Excel mapping file with columns:

* `Sr.No`
* `Name`
* `PRN`

Required for SAII automation. Must be in the **same directory** as the SAII script.

---

## How It Works (Logic Summary)

1. **Name Normalization**

   * Lowercase + strip
2. **Exact Match Attempt**

   * Single substring match → direct PRN
3. **Fuzzy Match Fallback**

   * Uses `rapidfuzz.token_sort_ratio`
   * Confidence ≥ 50 required
4. **Seat Range Estimation**

   * Uses student `Sr.No`
   * Applies branch-specific offsets
   * Dynamically expands search window
5. **GUI Automation**

   * Inputs PRN
   * Iterates seat numbers
   * Submits and downloads PDFs

---

## Prerequisites

Install dependencies:

```bash
pip install pyautogui pandas rapidfuzz keyboard openpyxl
```
Give your inputs and before pressing enter for the last input (time), Open the Results Website in full screen, keep the cmd/ide window in such a way that the input buttons are visible and then press enter.

**System Requirements**

* Windows OS
* Screen resolution unchanged during execution
* Target result webpage must already be open and visible

---

## Usage Instructions

Run the script:

```bash
python "Result Checker SIT.py"
# OR
python "Result Checker SAII.py"
```

### Step 1: Select Mode

```
Name-PRN (n)
Result (r)
```

### Step 2 (Result Mode): Select Speed

```
Accurate (a)
Fast (f)
```

### Step 3: Provide Inputs

* Branch
* Student Name
* Wait time between attempts (seconds)

---

## Important Notes (Read Carefully)

* **Do NOT touch mouse or keyboard during execution**
* Screen scaling or resolution changes will break automation
* Incorrect branch input terminates execution
* Excel file names **must not be changed**
* GUI coordinates are hardcoded

---

## Limitations

* Website UI change will require coordinate recalibration
* Cannot distinguish between multiple identical names
* Designed strictly for current SIT/SAII formats

---

## Intended Use

Academic automation and internal assistance only.
Not designed for public deployment or misuse.

---

## Author

Ishaan Chand and Dharmit Shah
