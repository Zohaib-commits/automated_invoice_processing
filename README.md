# Automated Invoice Processing Workflow

## 🛑 The Problem
For many years, Chartered Accountants and finance teams have faced the tedious task of manually entering data from invoices. This traditional approach to data entry is fundamentally flawed:
- **Error-Prone:** Human fatigue leads to transcription errors that can skew financial data.
- **Time-Consuming:** Days are wasted on repetitive typing instead of strategic financial analysis.
- **Stress & Delays:** Bottlenecks in data entry cause stressful payment delays and can result in serious compliance issues.

## 💡 The Solution
The **Invoice Processing Workflow** is a modern, fully-automated pipeline designed to completely eliminate manual invoice data entry. Built entirely on an automation engine, it intelligently extracts information from uploaded invoices, organizes the data, and automatically manages the files themselves.

### How It Works (The Technical Flow)
1. **Automated Trigger:** The workflow actively monitors a designated "Unprocessed" Google Drive folder for newly uploaded invoices (e.g., JPG, PNG).
2. **Intelligent Document Parsing:** When a new file is detected, it is securely uploaded to the **LlamaIndex Parsing API** (LlamaParse), which extracts the complex semi-structured document data into Markdown format.
3. **AI-Powered Data Extraction:** A Language Model (integrated via Groq/Langchain) acts as a specialized Information Extractor. It intelligently navigates the parsed text to pull exactly the necessary fields such as `Invoice Number`, `Invoice Date`, `Due Date`, `Vendor Name`, and `Tax Amount`.
4. **Instant Spreadsheet Integration:** The structured extracted data is instantly and accurately appended as a new row to a designated "Tax Info" Google Sheet.
5. **Smart Document Management:** Upon successful processing, the workflow downloads the original invoice and re-uploads it into a "Processed Documents" folder, finally deleting the original file from the active incoming folder. 

### Key Features
- **Zero-Touch Automation:** From entering a folder to populating a spreadsheet, everything happens behind the scenes.
- **LLM-Based Flexibility:** Handles complex variations in different invoice structures like a human would.
- **Built-in Document Filing:** Acts as a file manager by moving completed invoices into an archived state right after the data is secured.

## 🚀 The Benefits
Implementing this workflow fundamentally transforms the invoice management process:
- **Eliminate Repetitive Tasks:** Free yourself from hours of manual data entry.
- **100% Accuracy:** Achieve highly accurate data extraction and reduce human error.
- **Accelerate Operations:** Process invoices instantly to prevent payment delays and streamline compliance.
- **Valuable Time Saved:** Empower accountants to focus on higher-value, strategic work rather than administrative administration.

---
*This repository contains the exported JSON workflow designed to tackle one of the most common bottlenecks in the accounting profession!*
