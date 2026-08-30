# Desktop User Onboarding & Skip Tracing Architecture

## 1. Overview
This document outlines the user onboarding flow and skip tracing intelligence suite implemented for the YouMeOS Desktop application.

```mermaid
graph TD
    subgraph OnboardingFlow["Sovereign User Onboarding Wizard"]
        Step1["Step 1: Profile & Handle (@handle.youmeos)"]
        Step2["Step 2: Credential Verification (Graduation & License)"]
        Step3["Step 3: Core Features Tour (Skiptracing & Websites)"]
        Step4["Step 4: Verification Summary & WebTop Launch"]
        Step1 --> Step2 --> Step3 --> Step4
    end

    subgraph SkipTracingSuite["Skip Tracing Intelligence Engine"]
        SearchInput["Multi-Vector Search Input (Name, Location, School, Purpose)"]
        ComplianceGate["FCRA / DPPA Permissible Purpose Gating"]
        OSINTCorrelation["OSINT Cross-Match (USPS CASS, Alumni, State Boards)"]
        ResultsHUD["Intelligence HUD: Contact Vectors, Deeds, PII Redaction & Audit Log"]
        SearchInput --> ComplianceGate --> OSINTCorrelation --> ResultsHUD
    end
```

---

## 2. Onboarding Flow Architecture

### 2.1 State Management (`useOnboardingState.ts`)
* **Profile Setup:** Captures local WordPress/BlackBOX authentication username, public federated w⁴ network handle (`@alias.youmeos`), full name, email, phone, role, and organization.
* **Academic Graduation Verification:** Tracks university/college institution, degree conferred, major, graduation year, diploma ID, and automated verification status stamps.
* **Professional Licensure Verification:** Tracks license category (State Bar, Medical, Private Investigator, CPA, Engineering), issuing jurisdiction, license number, expiration date, and verified active board seals.
* **Platform Tour:** Introduces Skip Tracing, Sovereign Website hosting (FrankenPHP/Caddy), Yellow Links directory authority, and COMPASS superpowers (Questbook CRM, Bomb Bag).

---

## 3. Skip Tracing Intelligence Suite

### 3.1 State & Search Engine (`useSkiptraceState.ts`)
* **Search Parameters:**
  * Target Full Name (First, Middle, Last, Aliases)
  * Last Known Address, City, State, ZIP code
  * Educational Institution and estimated graduation year
  * Permissible Purpose certification (Legal Due Diligence, Debt Recovery, Alumni Verification, Fraud Prevention, Location Services)
  * Search Mode (Standard vs Deep Multi-Bureau Scan)

### 3.2 Result Vectors & Confidence Grading
* **Confidence Rating:** Correlation index (e.g., 97% Match Confidence) evaluating cross-source consistency.
* **Contact Vectors:** Verified phone numbers with line type (Mobile, Landline, VoIP), telecom carrier lookup, active status, and DNC (Do-Not-Call) flags. Verified email addresses with deliverability ratings. Standardized CASS current address with tenure history.
* **Public Records & Associations:** Property warranty deeds with estimated valuations, corporate LLC filings, vehicle titles, and associated kinship network (spouses, siblings, associates).

### 3.3 Data Privacy, Accuracy & Compliance Guards
* **Permissible Purpose Requirement:** Certified user purpose required before executing search queries.
* **PII Redaction & Masking:** Sensitive data points (SSN, complete DOB) are masked by default with an audited unmask toggle.
* **Immutable Audit Trail:** Local node audit log recording timestamps, operator IDs, search purpose codes, and SHA-256 query hashes.
* **Export Controls:** Support for redacted summary text and structured JSON data export.
