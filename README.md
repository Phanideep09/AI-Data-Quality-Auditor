# AI Data Quality Auditor

### Automated Data Profiling, Quality Assessment & Decision Support

**Version:** 1.0 Beta  
**Status:** Functional Prototype | Tested | Locally Hosted

## 📌 Project Overview

AI Data Quality Auditor is an automated data-quality assessment tool built using **n8n, JavaScript, and Telegram**.

Users can upload CSV or Excel datasets through a Telegram bot and receive a structured HTML report identifying data-quality issues, potential risks, and recommended corrective actions.

The tool helps users understand dataset health before using data for reporting, analytics, ETL pipelines, or machine-learning preparation.

The current implementation uses deterministic, rule-based analysis rather than an external AI model.

## 🎯 Problem Statement

Poor data quality can lead to:

- Incorrect business reports
- Misleading analytical insights
- Duplicate records
- Missing or invalid values
- Data transformation failures
- Unreliable downstream calculations

Manual data profiling can be repetitive and time-consuming.

This project automates common data-quality checks and presents the findings in an understandable report.

## 🚀 Key Features

### 1. Dataset Upload
- CSV file support
- Excel `.xlsx` support
- Telegram-based interface
- File-size validation up to 10 MiB
- Unsupported file rejection
- Empty dataset handling

### 2. Data Profiling
- Total records and columns
- Column type inference
- Column role identification
- Missing-value analysis
- Unique-value counts
- Empty and constant column detection

### 3. Data Quality Validation
- Exact duplicate detection
- Candidate identifier analysis
- Numeric format validation
- Date validation
- Mixed date-format detection
- Potential reversed date sequences

### 4. Statistical Analysis
- Numeric minimum and maximum
- Mean and median
- Standard deviation
- Quartiles
- IQR-based outlier detection

Outliers are treated as review flags, not automatically classified as incorrect data.

### 5. Data Quality Scoring

The scoring engine evaluates five dimensions:

| Dimension | Configured Weight |
|---|---:|
| Completeness | 25% |
| Uniqueness | 20% |
| Validity | 25% |
| Consistency | 15% |
| Integrity | 15% |

Only assessed dimensions contribute to the final weighted score.

Unassessed dimensions are excluded, and assessment coverage is reported separately.

### 6. Risk Assessment

The tool classifies observed data-quality risk into:

- Low Risk
- Medium Risk
- High Risk
- Critical Risk

Risk classification is based on implemented validation rules.

### 7. Prioritized Recommendations

The system generates:

- High-priority recommendations
- Medium-priority recommendations
- Low-priority recommendations
- Suggested corrective actions
- Explanations of potential business impact

### 8. HTML Audit Report

The generated report includes:

1. Executive Summary
2. Key Findings
3. Data Quality Score
4. Risk Assessment
5. Prioritized Recommendations
6. Analytics & AI Readiness
7. Missing Value Analysis
8. Duplicate Analysis
9. Statistical Anomalies
10. Column Health
11. Detailed Quality Observations
12. Strong Numeric Relationships
13. Methodology & Limitations

The HTML report is responsive and can be opened on desktop and mobile browsers.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| JavaScript | Data profiling and validation |
| Telegram Bot API | Dataset upload and report delivery |
| HTML5 | Report structure |
| CSS3 | Responsive report styling |
| Cloudflare Tunnel | HTTPS access to local n8n |
| JSON | Data exchange between workflow nodes |

No external AI API is required.

## 🏗️ System Architecture

The workflow follows this sequence:

1. Telegram Trigger receives an uploaded file.
2. Input validation checks the file type and size.
3. Telegram downloads the file.
4. A Switch node routes CSV and XLSX files separately.
5. Extract From File converts the dataset into JSON records.
6. An IF node checks for usable data rows.
7. JavaScript Data Quality Engine performs profiling and validation.
8. Scoring Engine calculates quality scores and recommendations.
9. HTML Generator creates the audit report.
10. Convert to File creates the downloadable HTML document.
11. Telegram sends the report to the originating chat.

Invalid or empty datasets follow separate error-message paths.

## ⚙️ Installation and Setup

### Prerequisites

- Node.js compatible with the selected n8n version
- n8n
- Telegram account
- Telegram bot created using BotFather
- Cloudflare Tunnel
- Internet connection

### Local Execution

Start n8n:

    n8n start

Start Cloudflare Tunnel in a separate terminal:

    cloudflared tunnel --url http://localhost:5678

Configure n8n's public webhook URL to match the active Cloudflare HTTPS address.

Restart n8n after changing its webhook environment configuration.

Import the sanitized workflow JSON into n8n.

Configure Telegram API credentials securely.

Publish the workflow to enable automatic Telegram triggering.

### Using the Tool

1. Open the configured Telegram bot.
2. Upload a supported CSV or XLSX dataset.
3. Wait for the workflow to process the file.
4. Download the generated HTML audit report.
5. Review the findings and recommended actions.

Manual workflow execution is not required after successful publication.

## 🧪 Testing and Validation

The following scenarios were tested during development:

| Test Scenario | Result |
|---|---|
| Valid CSV processing | Passed |
| Valid XLSX processing | Passed |
| Missing-value detection | Passed |
| Exact duplicate detection | Passed |
| Empty CSV handling | Passed |
| Empty XLSX handling | Passed |
| Unsupported file rejection | Passed |
| Automatic Telegram triggering | Passed |
| Multiple-user report separation | Passed |
| HTML report delivery | Passed |
| Restart regression test | Passed |

### Controlled Accuracy Test

Test dataset: `AccuracyTest.csv`

| Metric | Expected | Actual |
|---|---:|---:|
| Records | 5 | 5 |
| Columns | 3 | 3 |
| Missing cells | 2 | 2 |
| Missing percentage | 13.33% | 13.33% |
| Exact duplicate rows | 1 | 1 |
| Duplicate percentage | 20% | 20% |

**Observed Quality Score:** 89.53/100  
**Assessment Coverage:** 70%

The score was verified against the configured weighted scoring formula.

These tests validate selected functional scenarios, not every possible dataset or business rule.

## 🔐 Security and Data Privacy

The workflow includes basic input validation and Telegram credential-based integration.

Successful production execution-data saving has been disabled to reduce unnecessary retention of uploaded records.

Important considerations:

- Previous execution history may still contain dataset records.
- Failed execution and temporary binary-data retention depend on n8n configuration.
- Telegram handles uploaded documents according to its own platform policies.
- File extensions are validated, but comprehensive malware scanning is not implemented.
- User authorization restrictions are not currently implemented.
- Sensitive or confidential datasets should not be uploaded without appropriate safeguards and authorization.

The public repository must not contain API tokens, encryption keys, credentials, real user datasets, or local n8n database backups.

## ⚠️ Known Limitations

1. The application currently runs on a local machine.
2. n8n and Cloudflare Tunnel must remain running.
3. Cloudflare Quick Tunnel URLs can change.
4. The current XLSX workflow does not automatically audit every worksheet.
5. Column types are inferred from observed values and names.
6. Business-specific accuracy rules are not independently verified.
7. Referential integrity is not assessed without explicit relationship rules.
8. AI/ML readiness cannot be fully assessed without a defined use case.
9. Concurrent-user capacity has not been load-tested.
10. Production security hardening is incomplete.

## 🔮 Potential Future Improvements

- Persistent cloud deployment
- Multi-sheet Excel processing
- User authorization
- Stronger file-content validation
- Configurable business validation rules
- Improved monitoring and error handling

These are potential enhancements, not implemented features.

## 📊 Project Status

**AI Data Quality Auditor v1.0 Beta**

The current version has completed initial functional testing and controlled accuracy validation.

It is suitable for demonstration and further controlled testing with synthetic datasets.

It is not yet intended for unrestricted public use or processing sensitive production data.

## 👩‍💻 Author

**Phanideep Reddy**

Software Engineering | Data Quality | Data Validation | Test Automation

## 📄 Disclaimer

This tool provides automated, rule-based data-quality observations.

Its scores and recommendations do not guarantee business accuracy, regulatory compliance, or suitability for a particular analytical or machine-learning use case.
