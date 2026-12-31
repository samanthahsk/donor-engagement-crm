# Donor Engagement CRM — Microsoft 365 Blueprint (v2)

> **Stack:** SharePoint Lists · Power Automate (Standard Connectors) · Microsoft Forms · Outlook · Teams · Excel · Word  
> **Extra Cost:** **$0** beyond your existing Microsoft 365 Business, Enterprise, or Nonprofit license (no Azure subscription, no Dataverse, and no Power Automate Premium connectors required).  
> **Reconciled with:** `eCRM_数据和功能图.pdf` (all 11 lists, alerts, and Word/Excel export functions included).

---

## 1. Architecture Overview

```mermaid
flowchart LR
    Forms["Microsoft Forms\n(New Donor / Event Intake)"] --> PA["Power Automate\n(Standard Connectors)"]
    Outlook["Outlook / Teams\n(Ask Alert & Report Due Alert)"] <--> PA
    PA <--> SP["SharePoint Site\n(11 Relational Lists)"]
    SP --> Views["SharePoint Views\n(Board, Calendar, Filtered)"]
    SP --> Excel["Excel / Word Exports\n(Power Query & Templates)"]
    SP -. "Optional" .-> PAApp["Power Apps Canvas App\n(Live Search & Light-Orange UI)"]
```

---

## 2. SharePoint Site & Permissions Setup

1. Create a **Private Team Site** (e.g., `Donor eCRM`) with **no external sharing** enabled.
2. Manage team access via the **`RD_Managers`** list (`Staff ID`, `Staff Email`, `Access Right: Admin / User / Read-Only`) mirrored into 3 SharePoint permission groups:

| Group | SharePoint Role | Who belongs here |
| :--- | :--- | :--- |
| **CRM Admins** | Owners (Full Control) | Operations / Development Director (`Access Right = Admin`) |
| **Account Managers** | Members (Edit — or Contribute without delete) | Staff logging donations, events & outreach |
| **Leadership / Finance** | Visitors (Read) | Finance issuing `Receipts` & executives viewing exports |

---

## 3. Data Model (11 Relational SharePoint Lists)

```mermaid
erDiagram
    RD_Managers ||--o{ Donors : "manages"
    Donors ||--o{ Donations : "gives (with T4)"
    Donors ||--o{ Interactions : "meeting/call history"
    Donors ||--o{ BPS : "annual checks"
    Donors ||--o{ DueDiligence : "annual reviews"
    Donors ||--o{ InformedConsent : "annual consent"
    Donors ||--o{ EventList : "attends"
    Donors ||--o{ Receipts : "receives"
    Donors ||--o{ Newsletters : "email list"
    Projects ||--o{ Donations : "funding (with T4)"
    Projects ||--o{ Interactions : "supports"
```

---

### List 1: `Donors` (Master Profile — Personal, Contact & Governance)

| Internal Name | Display Name | Column Type | Settings / Choices | Indexed? |
| :--- | :--- | :--- | :--- | :---: |
| `Title` (renamed) | Client Number / Donor ID | Single line of text | Auto-generated via Flow (e.g., `D-0001`), enforce unique values: **Yes** | Yes |
| `Prefix` | Prefix | Choice | `Mr.`, `Ms.`, `Mrs.`, `Dr.`, `Prof.`, `Ir.`, `N/A` | No |
| `FirstName` | First Name | Single line of text | Optional (blank for orgs) | No |
| `LastName` | Last Name | Single line of text | Optional (blank for orgs) | Yes |
| `ChineseName` | Chinese Name | Single line of text | Optional (e.g., `陳美玲` / `洋紫荊基金會`) | No |
| `Gender` | Gender | Choice | `Male`, `Female`, `Non-Binary`, `Prefer Not to Say`, `N/A` | No |
| `Organization` | Organization | Single line of text | Optional | No |
| `Position` | Position / Job Title | Single line of text | Optional | No |
| `Language` | Language | Choice | `English`, `Traditional Chinese`, `Simplified Chinese`, `Bilingual` | Yes |
| `DonorType` | Donor Type | Choice | `Individual`, `Corporate`, `Foundation`, `Government`, `Other` | Yes |
| `DonorCategory` | Donor Category | Choice | `Major / HNW Individual Donors`, `Private Foundation`, `Corporate & Corporate Foundation`, `Government`, `Individual`, `Other` | Yes |
| `Referral` | Referral | Single line of text | Name or source of who referred the donor | Yes |
| `OnshoreOffshore` | Onshore / Offshore | Calculated (Text) | `=IF([Country]="Chinese Mainland","Onshore","Offshore")` — **Chinese Mainland** = `Onshore`, all others = `Offshore` | Yes |
| `Country` | Country / Region | Single line of text | e.g., `Chinese Mainland`, `Hong Kong`, `Singapore`, `UK`, `USA` | Yes |
| `MailingAddress` | Mailing Address | Multiple lines (plain) | Postal mailing address | No |
| `WhatsApp` | WhatsApp | Single line of text | Optional | No |
| `WeChat` | WeChat | Single line of text | Optional | No |
| `MobilePhone` | Mobile Phone | Single line of text | Optional | No |
| `OfficeNumber` | Office Number | Single line of text | Optional | No |
| `PrimaryEmail` | Email | Single line of text | Enforce unique values if mandatory | Yes |
| `DonorInterest` | Donor Interest | Choice (multi-select) | Project / sector / **`Hardware`**, **`Software`**, `Education`, `Disaster Relief`, `Health`, `General` | No |
| `DonorRequirement` | Donor Requirement | Choice (multi-select) | `Reporting`, `Video`, `Site Visit`, `Plaque`, `Annual Briefing` | No |
| `AnnualReportAck` | Acknowledgement on Annual Report | Yes/No | Whether the donor accepts to be acknowledged on the annual report (default `No`; **reviewed every year in November**) | Yes |
| `AnnualReportAckReviewedDate` | AR Ack Last Reviewed | Date only | Date confirmed during the annual November review | Yes |
| `RDManager` | Account Manager | Lookup → `RD_Managers` (or Person) | Links to staff handling the account | Yes |
| `EngagementStage` | Engagement Stage | Choice | `Prospect`, `Cultivation`, `Solicited`, `Active`, `Major Donor`, `Lapsed`, `Do Not Contact` | Yes |
| `GivingTier` | Giving Tier | Choice | `None`, `Bronze`, `Silver`, `Gold`, `Major` (auto-updated by Flow 1) | Yes |
| `OptInComms` | Latest Comms Consent | Yes/No | Summary checkbox synced from `InformedConsent` | No |
| `ConsentForm` | Latest Consent Form | Hyperlink / **Attachments** | Signed `PDF`, `JPG`, or `PNG` | No |
| `BPS` | Latest BPS Status | Single line of text | Summary synced from `BPS` list | No |
| `DueDiligence` | Latest DD Status | Choice | `Not Started`, `In Progress`, `Cleared`, `Flagged`, `N/A` (synced from `DueDiligence`) | Yes |
| `TotalLifetimeGiving` | Total Lifetime Giving | Currency | Maintained by Flow 1 | No |
| `GiftCount` | Gift Count | Number (0 decimals) | Maintained by Flow 1 | No |
| `FirstGiftDate` | First Gift Date | Date only | Maintained by Flow 1 | No |
| `LastGiftDate` | Last Gift Date | Date only | Used by **Ask Alert** (~1 year since last donation) | Yes |
| `LastContactDate` | Last Contact Date | Date only | Maintained by Interactions flow | Yes |
| `Notes` | Background Notes | Multiple lines (plain) | Bio, preferences, context | No |

---

### List 2: `RD_Managers` (Account Managers)

| Internal Name | Display Name | Column Type | Settings / Choices | Indexed? |
| :--- | :--- | :--- | :--- | :---: |
| `Title` (renamed) | Staff ID | Single line of text | Required, unique, **6 digits** (e.g., `100001`) | Yes |
| `StaffName` | Staff Name | Single line of text | Display name | No |
| `StaffEmail` | Staff Email | Single line of text | M365 email address | Yes |
| `AccessRight` | Access Right (Admin?) | Choice | `Admin`, `Relationship Manager`, `Read-Only` | Yes |

---

### List 3: `Projects` (Same as PBAS — Upgraded Campaigns)

| Internal Name | Display Name | Column Type | Settings / Choices | Indexed? |
| :--- | :--- | :--- | :--- | :---: |
| `Title` (renamed) | Project Number (PBAS) | Single line of text | Required, unique, **6 digits** (same code as PBAS, e.g., `260001`) | Yes |
| `ProjectName` | Project Name | Single line of text | Required | Yes |
| `Status` | Status | Choice | `Planned`, `Active`, `Completed`, `Paused` | Yes |
| `StartDate` | Start Date | Date only | Required | No |
| `EndDate` | End Date | Date only | Optional | No |
| `ReportSchedule` | Report Schedule | Choice | `Monthly`, `Quarterly`, `Semi-Annual`, `Annual`, `End of Project`, `N/A` | No |
| `NextReportDueDate` | Next Report Due Date | Date only | Powers **Report Due Alert** (Overdue / Due in 1 month) & **6-month Export** | Yes |
| `ReportSubmitted` | Current Report Submitted | Yes/No | Default `No` | Yes |
| `GoalAmount` | Target Goal | Currency | Project funding target | No |
| `FundingT4` | Funding (with T4) | Single line of text | **8 characters: 4 letters + 4 numeric** (e.g., `ANAP2601`) | Yes |
| `TotalRaised` | Total Raised | Currency | Maintained by Flow 1 | No |
| `ProjectLead` | Project Lead | Person or Group | Single selection | Yes |
| `Description` | Description | Multiple lines (plain) | Objectives & deliverables | No |

---

### List 4: `Donations` (Donation History with T4)

| Internal Name | Display Name | Column Type | Settings / Choices | Indexed? |
| :--- | :--- | :--- | :--- | :---: |
| `Title` (renamed) | Donation Ref | Single line of text | Unique ref (e.g., `DON-2026-0001`) | Yes |
| `Donor` | Client Number | Lookup → `Donors` | Required | Yes |
| `Project` | Project Number | Lookup → `Projects` | Links funding to project | Yes |
| `T4Code` | T4 Code | Single line of text | Finance T4 code — **8 characters: 4 letters + 4 numeric** (e.g., `ANAP2601`) | Yes |
| `GiftType` | Gift Type | Choice | `One-Time`, `Recurring`, `Pledge`, `In-Kind`, `Matching Gift` | No |
| `Amount` | Amount | Currency | Required | No |
| `GiftDate` | Gift / Pledge Date | Date only | Required | Yes |
| `PaymentMethod` | Payment Method | Choice | `Bank Transfer`, `FPS`, `Credit Card`, `Cheque`, `Cash`, `PayPal`, `Other` | No |
| `Status` | Status | Choice | `Pledged`, `Pending`, `Received`, `Refunded`, `Cancelled` | Yes |
| `Restriction` | Fund Designation | Choice | `Unrestricted`, `Restricted - Program`, `Capital`, `Emergency` | No |
| `Notes` | Notes | Multiple lines (plain) | Bank ref, matching donor details | No |

---

### List 5: `Interactions` (Meeting / Call History)

| Internal Name | Display Name | Column Type | Settings / Choices | Indexed? |
| :--- | :--- | :--- | :--- | :---: |
| `Title` | Summary / Subject | Single line of text | Required | No |
| `Donor` | Client Number | Lookup → `Donors` | Required | Yes |
| `Project` | Related Project | Lookup → `Projects` | Optional | No |
| `Channel` | Channel | Choice | `Email`, `Phone Call`, `Meeting (In-Person)`, `Video Call`, `WhatsApp`, `WeChat`, `Event`, `Letter` | Yes |
| `Direction` | Direction | Choice | `Outbound`, `Inbound` | No |
| `InteractionDate` | Interaction Date | Date & Time | Required | Yes |
| `StaffMember` | Logged By / Owner | Person or Group | Single selection | Yes |
| `Outcome` | Outcome | Choice | `Positive`, `Neutral`, `Follow-Up Needed`, `Committed`, `Declined`, `No Response` | No |
| `Details` | Notes | Multiple lines (plain) | Key takeaways | No |
| `NextFollowUpDate` | Next Follow-Up Date | Date only | Triggers daily digest | Yes |
| `FollowUpStatus` | Follow-Up Status | Choice | `None`, `Open`, `Completed` | Yes |

---

### List 6: `BPS` (Annual BPS History)

| Internal Name | Display Name | Column Type | Settings / Choices | Indexed? |
| :--- | :--- | :--- | :--- | :---: |
| `Title` (renamed) | BPS Record ID | Single line of text | Unique (e.g., `BPS-2026-D-0001`) | Yes |
| `Donor` | Client Number | Lookup → `Donors` | Required | Yes |
| `ReviewYear` | Review Year | Number (0 decimals) | Required | Yes |
| `BPSDate` | BPS Date | Date only | Date completed | Yes |
| `BPSStatus` | Status | Choice | `Not Started`, `In Progress`, `Completed`, `Expired`, `N/A` | Yes |
| `Reviewer` | Reviewer | Person or Group | Single selection | Yes |
| `Outcome` | Outcome | Choice | `Pass`, `Conditional`, `Flagged`, `Pending`, `N/A` | No |
| `NextReviewDate` | Next Review Date | Date only | Annual renewal reminder | Yes |
| `DocumentLink` | Supporting Doc Link | Hyperlink | SharePoint doc link | No |
| `Notes` | Notes | Multiple lines (plain) | Comments | No |

---

### List 7: `DueDiligence` (Annual Due Diligence History)

| Internal Name | Display Name | Column Type | Settings / Choices | Indexed? |
| :--- | :--- | :--- | :--- | :---: |
| `Title` (renamed) | DD Record ID | Single line of text | Unique (e.g., `DD-2026-D-0001`) | Yes |
| `Donor` | Client Number | Lookup → `Donors` | Required | Yes |
| `ReviewYear` | Review Year | Number (0 decimals) | Required | Yes |
| `DDType` | DD Type | Choice | `Initial`, `Annual Renewal`, `Enhanced (EDD)`, `Event-Triggered` | No |
| `DDDate` | Review Date | Date only | Date completed | Yes |
| `DDStatus` | Status | Choice | `Not Started`, `In Progress`, `Cleared`, `Flagged`, `Declined` | Yes |
| `RiskLevel` | Risk Level | Choice | `Low`, `Medium`, `High` | Yes |
| `Reviewer` | Reviewer | Person or Group | Single selection | Yes |
| `NextReviewDate` | Next Review Date | Date only | Annual renewal reminder | Yes |
| `DocumentLink` | Supporting Doc Link | Hyperlink | SharePoint doc link | No |
| `Notes` | Notes | Multiple lines (plain) | Findings & approvals | No |

---

### List 8: `InformedConsent` (Annual Informed Consent History)

Tracks every year's signed newsletter/message consent form (`PDF`, `JPG`, `PNG`) per donor.

| Internal Name | Display Name | Column Type | Settings / Choices | Indexed? |
| :--- | :--- | :--- | :--- | :---: |
| `Title` (renamed) | Consent Record ID | Single line of text | Unique (e.g., `IC-2026-D-0001`) | Yes |
| `Donor` | Client Number | Lookup → `Donors` | Required | Yes |
| `ConsentYear` | Consent Year | Number (0 decimals) | Required (e.g., `2026`) | Yes |
| `Consented` | Consented (Yes/No) | Yes/No | Default `Yes` | Yes |
| `ConsentDate` | Signed Date | Date only | Date signed | Yes |
| `ConsentFile` | Signed Consent Form | Hyperlink / **Attachments** | `PDF`, `JPG`, or `PNG` | No |
| `ExpiryDate` | Next Renewal Date | Date only | Optional annual renewal date | Yes |
| `Notes` | Notes | Multiple lines (plain) | Scope of consent / channel restrictions | No |

---

### List 9: `EventList` (Events, Attendance & Event Donations)

| Internal Name | Display Name | Column Type | Settings / Choices | Indexed? |
| :--- | :--- | :--- | :--- | :---: |
| `Title` (renamed) | Event ID | Single line of text | Unique (e.g., `EVT-2026-01`) | Yes |
| `EventName` | Event Name | Single line of text | Required (e.g., `2026 Charity Gala`) | Yes |
| `EventDate` | Event Date | Date only | Required | Yes |
| `Participant` | Participant (Client Number) | Lookup → `Donors` | One row per participant OR separate `EventAttendance` junction table | Yes |
| `ParticipantDonation` | Donation by Participant | Currency | Donation amount for this attendee | No |
| `AttendanceStatus` | Status | Choice | `Invited`, `Registered`, `Attended`, `No-Show` | Yes |
| `Notes` | Notes | Multiple lines (plain) | Table #, guest details | No |

---

### List 10: `Receipts` (FIN Receipt History)

| Internal Name | Display Name | Column Type | Settings / Choices | Indexed? |
| :--- | :--- | :--- | :--- | :---: |
| `Title` (renamed) | Donation Receipt Number | Single line of text | Unique format **`FYXX-0000`** (2-digit Fiscal Year + 4-digit sequence, e.g., `FY27-0001`) | Yes |
| `ReceiptDate` | Receipt Date | Date only | Date issued by Finance | Yes |
| `Donor` | Client Number | Lookup → `Donors` | Required | Yes |
| `DonationRef` | Donation Ref | Lookup → `Donations` | Optional link to matching gift | No |
| `Amount` | Receipt Amount | Currency | Mirrors gift amount | No |
| `ReceiptSentDate` | Receipt Sent Date | Date only | Date emailed/mailed to donor | Yes |
| `Notes` | Notes | Multiple lines (plain) | Delivery method / reissue note | No |

---

### List 11: `Newsletters` (Newsletter History)

| Internal Name | Display Name | Column Type | Settings / Choices | Indexed? |
| :--- | :--- | :--- | :--- | :---: |
| `Title` (renamed) | Newsletter ID | Single line of text | Auto-generated via Flow (e.g., `NL-2026-001`) | Yes |
| `NewsletterSubject` | Newsletter Subject | Single line of text | Required | Yes |
| `SentDate` | Sent Date | Date only | Date distributed | Yes |
| `EmailList` | Email List / Recipients | Lookup (multi-select) → `Donors` | Filter to `OptInComms = Yes` before sending! | No |
| `Notes` | Notes | Multiple lines (plain) | Edition highlights / link | No |

---

## 4. Calendar Year & Fiscal Year Formulas (Oct 1 – Sep 30)

Add two **Calculated Columns** (output type: **Single line of text**) to `Donations` (`[GiftDate]`), `Interactions` (`[InteractionDate]`), `BPS` (`[BPSDate]`), `DueDiligence` (`[DDDate]`), `InformedConsent` (`[ConsentDate]`), `EventList` (`[EventDate]`), and `Receipts` (`[ReceiptDate]`):

- **`CalendarYear`:** `=TEXT(YEAR([GiftDate]),"0")`
- **`FiscalYear` (Oct 1 – Sep 30):** `="FY"&IF(MONTH([GiftDate])>=10,YEAR([GiftDate])+1,YEAR([GiftDate]))`
  - Example: `2025-10-01` – `2026-09-30` → **`FY2026`**
  - Example: `2026-10-01` – `2027-09-30` → **`FY2027`**

---

## 5. Power Automate Flows & Alerts

All flows use **standard Microsoft 365 connectors only**:

1. **Auto-ID Generator** (`Donors` → `D-XXXX`, `Newsletters` → `NL-YYYY-XXX`) when a new item is created.
2. **Auto-Update Donor & Project Rollups** (updates `TotalLifetimeGiving`, `GiftCount`, `FirstGiftDate`, `LastGiftDate`, `GivingTier`, `Projects.TotalRaised`).
3. **Sync Latest Annual History Back to `Donors`** (updates `BPS`, `DueDiligence`, `OptInComms`, `ConsentForm` from the newest row in `BPS`, `DueDiligence`, and `InformedConsent`).
4. **Daily Follow-Up Digest** (Outlook/Teams digest for `Interactions` due/overdue).
5. **Receipt Thank-You Notification** (creates `Receipts` entry or updates `ReceiptSentDate` when Finance issues a `FIN` receipt).
6. **Ask Alert (Weekly Schedule)** — Queries `Donors` where `LastGiftDate` is between **335 and 395 days ago** (~1 year since last donation) and sends an Outlook/Teams alert to the assigned **Account Manager**.
7. **Report Due Alert (Weekly Schedule)** — Queries `Projects` where `ReportSubmitted = No` and `NextReportDueDate` is either:
   - **`< Today`** → **OVERDUE** alert (red highlight)
   - **Within next 30 days** → **Due in 1 month** alert (amber highlight)
   Sends summary email/Teams message to the `ProjectLead` & CRM Admins.
8. **Annual Report Acknowledgement Review (Yearly — November 1)** — Runs every **November** to remind each **Account Manager** to confirm whether their donors accept to be acknowledged on the annual report (`AnnualReportAck`), and updates `AnnualReportAckReviewedDate` once confirmed.

---

## 6. Export Functions (Matching `eCRM_数据和功能图.pdf`)

| Export | Format | Scope / Filter Options | How to implement in M365 |
| :--- | :--- | :--- | :--- |
| **Donor Profile** | Word (`.docx` / `.doc`) | Single Donor + linked history | Power Automate Word Online (standard/HTML-to-doc) or one-click export button in Canvas App |
| **Donation List** | Excel (`.xlsx` / `.csv`) | **By FY** (Oct 1 – Sep 30) | SharePoint View filtered by `FiscalYear` → **Export to Excel** |
| **Donor List** | Excel (`.xlsx` / `.csv`) | Filter by **Onshore/Offshore**, **Country**, **Language**, **Donor Category**, **Account Mgr**, **Referral** | SharePoint Filters pane + **Export to Excel** (or live Power Query) |
| **Project Funding Source (Donation) List** | Excel (`.xlsx` / `.csv`) | Donations grouped by `Project Number (PBAS)` & `T4Code` | Power Query joining `Projects` + `Donations` |
| **Report Submission List** | Excel (`.xlsx` / `.csv`) | **Reports due in next 6 months** (`NextReportDueDate <= Today + 180 days`) | SharePoint View filtered to next 6 months → **Export to Excel** |
| **Event Donation List** | Excel (`.xlsx` / `.csv`) | Event participants & donation by each participant | SharePoint View on `EventList` → **Export to Excel** |
