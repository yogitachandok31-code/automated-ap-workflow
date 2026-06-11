# Invoice to Purchase Order: AI-Driven Document Automation

## 📌 Project Overview
In modern corporate finance and supply chain operations, manual data entry from financial documents is time-consuming and prone to human error. This project demonstrates an automated workflow designed to extract critical information from invoices and streamline the reconciliation process with Purchase Orders (POs). 

Using an AI-powered data extraction platform (Nanonets), this agent automates the ingestion of unstructured invoice documents, extracts key structured fields, and maps them efficiently for financial reporting and processing.

## 🚀 Key Features & Capabilities
* **Automated Data Extraction:** Successfully parses unstructured financial documents (e.g., PDFs, Word docs) to capture critical transaction details.
* **Intelligent Field Mapping:** Automatically extracts and organizes:
  * **Invoice Details:** Invoice Number (`INV-2026-001`) and Invoice Date (`09 June 2026`).
  * **Buyer Details:** Corporate Name (`XYZ Enterprises Ltd.`), Address, and tax identifiers (GSTIN).
  * **Line-Item Breakdown:** Captures detailed item descriptions, quantities, unit prices, and total amounts (e.g., Office Chairs, Office Desks).
  * **Tax & Totals Calculation:** Automatically processes sub-totals, tax additions (GST @ 18%), and final invoice amounts.
* **Process Efficiency:** Reduces manual processing time from minutes to seconds per document, minimizing data entry lag and errors.

## 🛠️ Tools & Technologies Used
* **Automation Platform:** Nanonets AI Agents
* **Document Formats:** PDF / DOCX (`Invoice_to_Purchase_Order.docx`)
* **Data Fields Managed:** Invoice Meta-data, Vendor/Buyer Profiles, Itemized Financial Tables

## 📸 Workflow & Platform Interface

Below is a snapshot of the AI Agent in action, successfully processing a live invoice and preparing the structured output:

<img width="1920" height="1140" alt="Invoice_to_Purchase_Order" src="https://github.com/user-attachments/assets/d03047e5-9efb-427e-afa8-7a055cb127c5" />

## 💼 Business Impact & Use Case
This automation pipeline is highly scalable and directly applicable to corporate environments, specifically within:
* **Accounts Payable (AP) Departments:** Speeding up vendor payment approvals.
* **Procurement & Supply Chain:** Instantly verifying incoming invoices against existing Purchase Orders.
* **Financial Auditing:** Ensuring clean, structured, and easily searchable digital data trails for compliance.
