# Microsoft 365 Donor CRM — Implementation Pack

This pack accompanies [donor_crm_m365_blueprint.md](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/f441634f-959e-4d54-9a60-dcaf2ad3fa81/donor_crm_m365_blueprint.md) and gives you copy-paste assets to finish setup quickly.

---

## 1. Importing the CSV Templates into SharePoint Lists

Import these files in order using **Microsoft Lists / SharePoint → + New → List → From CSV**:

1. [01_Donors_template.csv](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/f441634f-959e-4d54-9a60-dcaf2ad3fa81/csv_templates/01_Donors_template.csv) → Create list named `Donors`
2. [02_Campaigns_template.csv](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/f441634f-959e-4d54-9a60-dcaf2ad3fa81/csv_templates/02_Campaigns_template.csv) → Create list named `Campaigns`
3. [03_Donations_template.csv](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/f441634f-959e-4d54-9a60-dcaf2ad3fa81/csv_templates/03_Donations_template.csv) → Create list named `Donations`
4. [04_Interactions_template.csv](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/f441634f-959e-4d54-9a60-dcaf2ad3fa81/csv_templates/04_Interactions_template.csv) → Create list named `Interactions`
5. [05_BPS_template.csv](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/f441634f-959e-4d54-9a60-dcaf2ad3fa81/csv_templates/05_BPS_template.csv) → Create list named `BPS`
6. [06_DueDiligence_template.csv](file:///home/antigravity/.gemini/jetski/brain/v1/default/jetski_remote_agents_3p_devbox/f441634f-959e-4d54-9a60-dcaf2ad3fa81/csv_templates/06_DueDiligence_template.csv) → Create list named `DueDiligence`

### Post-import checklist (5 minutes)
- On `Donors`, map `DonorID` to the built-in **Title** column during import (and rename `Title` to `Donor ID`), with **Enforce unique values: Yes**.
- On `BPS` and `DueDiligence`, rename the built-in **Title** column to `BPS Record ID` / `DD Record ID` (enforce unique values: **Yes**). Keep `BPS` and `DueDiligence` on `Donors` as the latest summary snapshot, or update them via a Power Automate flow whenever a new annual record is added.
- On `Donors`, `Campaigns`, `Interactions`, `BPS`, and `DueDiligence`, add/convert the **Person or Group** columns (`AccountManager`, `CampaignLead`, `StaffMember`, `Reviewer`) since SharePoint CSV import imports emails as plain text.
- On `Donations`, `Interactions`, `BPS`, and `DueDiligence`, create the **Lookup** columns (`Donor` → `Donors.Donor ID`, `Campaign` → `Campaigns.Title`), copy values from the temporary `DonorID` / `CampaignName` columns in **Edit in grid view**, and then delete the temporary text columns.
- Convert key text columns (`Gender`, `DueDiligence`, `EngagementStage`, `GivingTier`, `DonorType`, `Status`, `BPSStatus`, `DDStatus`, `DDType`, `RiskLevel`, `Outcome`, `FollowUpStatus`, `Channel`) to **Choice** columns in **Column settings → Edit** if SharePoint imports them as Single line of text.
- Index the key columns listed in the blueprint (`Donor ID`, `PrimaryEmail`, `LastName`, `AccountManager`, `DueDiligence`, `EngagementStage`, `GivingTier`, `LastGiftDate`, `LastContactDate`, `Donor`, `Campaign`, `Status`, `GiftDate`, `NextFollowUpDate`, `FollowUpStatus`, `ReviewYear`, `BPSStatus`, `DDStatus`, `NextReviewDate`).

---

## 2. SharePoint JSON Column Formatting Snippets

Apply these via **Column header → Column settings → Format this column → Advanced mode**.

### A. `Donors` → `EngagementStage` (Color-Coded Pills)

```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/sp/v2/column-formatting.schema.json",
  "elmType": "div",
  "style": {
    "display": "inline-flex",
    "align-items": "center",
    "padding": "2px 10px",
    "border-radius": "12px",
    "font-size": "12px",
    "font-weight": "600",
    "background-color": "=if(@currentField == 'Major Donor', '#e8d9f8', if(@currentField == 'Active', '#dff6dd', if(@currentField == 'Cultivation', '#deecf9', if(@currentField == 'Solicited', '#fff4ce', if(@currentField == 'Lapsed', '#fde7e9', if(@currentField == 'Do Not Contact', '#d2d0ce', '#f3f2f1'))))))",
    "color": "=if(@currentField == 'Major Donor', '#5c2d91', if(@currentField == 'Active', '#107c10', if(@currentField == 'Cultivation', '#005a9e', if(@currentField == 'Solicited', '#797673', if(@currentField == 'Lapsed', '#a4262c', if(@currentField == 'Do Not Contact', '#323130', '#605e5c'))))))"
  },
  "txtContent": "@currentField"
}
```

### B. `Donations` → `Status` (Gift Status Badge)

```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/sp/v2/column-formatting.schema.json",
  "elmType": "div",
  "style": {
    "display": "inline-flex",
    "align-items": "center",
    "padding": "2px 10px",
    "border-radius": "12px",
    "font-size": "12px",
    "font-weight": "600",
    "background-color": "=if(@currentField == 'Received', '#dff6dd', if(@currentField == 'Pledged', '#deecf9', if(@currentField == 'Pending', '#fff4ce', '#fde7e9')))",
    "color": "=if(@currentField == 'Received', '#107c10', if(@currentField == 'Pledged', '#005a9e', if(@currentField == 'Pending', '#8a6d00', '#a4262c')))"
  },
  "txtContent": "@currentField"
}
```

### C. `Interactions` → `NextFollowUpDate` (Overdue Red Highlight)

```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/sp/v2/column-formatting.schema.json",
  "elmType": "div",
  "style": {
    "font-weight": "=if(@currentField != '' && [$FollowUpStatus] == 'Open' && @currentField < @now, '700', '400')",
    "color": "=if(@currentField != '' && [$FollowUpStatus] == 'Open' && @currentField < @now, '#a4262c', if(@currentField != '' && [$FollowUpStatus] == 'Open', '#005a9e', '#605e5c'))"
  },
  "txtContent": "=if(@currentField == '', '', if([$FollowUpStatus] == 'Open' && @currentField < @now, 'OVERDUE: ' + toLocaleDateString(@currentField), toLocaleDateString(@currentField)))"
}
```

### D. `Campaigns` → `PercentToGoal` (Simple Progress Bar)

```json
{
  "$schema": "https://developer.microsoft.com/json-schemas/sp/v2/column-formatting.schema.json",
  "elmType": "div",
  "style": {
    "width": "100%",
    "display": "flex",
    "align-items": "center",
    "gap": "8px"
  },
  "children": [
    {
      "elmType": "div",
      "style": {
        "width": "90px",
        "height": "10px",
        "background-color": "#edebe9",
        "border-radius": "5px",
        "overflow": "hidden"
      },
      "children": [
        {
          "elmType": "div",
          "style": {
            "height": "100%",
            "width": "=if(@currentField >= 1, '100%', (@currentField * 100) + '%')",
            "background-color": "=if(@currentField >= 1, '#107c10', if(@currentField >= 0.6, '#0078d4', '#ffaa44'))"
          }
        }
      ]
    },
    {
      "elmType": "span",
      "style": { "font-size": "12px", "color": "#323130" },
      "txtContent": "=floor(@currentField * 100) + '%'"
    }
  ]
}
```

---

## 3. Ready-to-Paste HTML Email Templates (Power Automate)

Switch the **Send an email (V2)** Body editor to **Code View (`</>`)** before pasting.

### A. Flow 2 — Daily Follow-Up Digest (Internal)

**Subject:**
```text
Donor Follow-Up Digest — @{formatDateTime(utcNow(), 'dd MMM yyyy')}
```

**Body (HTML):**
```html
<div style="font-family: 'Segoe UI', Arial, sans-serif; color: #323130; max-width: 680px;">
  <h2 style="color: #005a9e; margin-bottom: 4px;">Daily Donor Follow-Up Digest</h2>
  <p style="margin-top: 0; color: #605e5c;">
    Hi @{items('Apply_to_each')?['DisplayName']}, here are your open donor follow-ups due today or overdue:
  </p>

  <style>
    table.crm-table { border-collapse: collapse; width: 100%; font-size: 13px; margin: 16px 0; }
    table.crm-table th { background: #005a9e; color: #ffffff; text-align: left; padding: 8px 10px; }
    table.crm-table td { border: 1px solid #edebe9; padding: 8px 10px; }
    table.crm-table tr:nth-child(even) { background: #faf9f8; }
  </style>

  @{replace(body('Create_HTML_table'), '<table>', '<table class="crm-table">')}

  <p style="font-size: 12px; color: #605e5c;">
    Please update <strong>Follow-Up Status</strong> to <em>Completed</em> in SharePoint once finished.
  </p>
</div>
```

> **Note:** If you send plain text in `items('Apply_to_each')` as an email string rather than an object, swap `@{items('Apply_to_each')?['DisplayName']}` to `@{items('Apply_to_each')}` (or simply write `Hi there,`).

---

### B. Flow 3 — Gift Thank-You & Receipt (Donor-Facing)

**Subject:**
```text
Thank you for your generous gift — Receipt @{outputs('Compose_Receipt_Ref')}
```

**Body (HTML):**
```html
<div style="font-family: 'Segoe UI', Arial, sans-serif; color: #323130; max-width: 620px; line-height: 1.6;">
  <h2 style="color: #107c10; margin-bottom: 8px;">Thank You for Your Support</h2>
  <p>Dear @{outputs('Get_Donor')?['body/Title']},</p>

  <p>
    We are deeply grateful for your generous gift of
    <strong>HK$ @{formatNumber(triggerOutputs()?['body/Amount'], 'N2')}</strong>
    received on <strong>@{formatDateTime(triggerOutputs()?['body/GiftDate'], 'dd MMM yyyy')}</strong>.
  </p>

  <table style="border-collapse: collapse; width: 100%; background: #f3f2f1; border-radius: 6px; margin: 16px 0;">
    <tr>
      <td style="padding: 8px 12px; font-weight: 600; width: 40%;">Receipt Reference</td>
      <td style="padding: 8px 12px;">@{outputs('Compose_Receipt_Ref')}</td>
    </tr>
    <tr>
      <td style="padding: 8px 12px; font-weight: 600;">Campaign / Fund</td>
      <td style="padding: 8px 12px;">@{triggerOutputs()?['body/Campaign/Value']}</td>
    </tr>
    <tr>
      <td style="padding: 8px 12px; font-weight: 600;">Payment Method</td>
      <td style="padding: 8px 12px;">@{triggerOutputs()?['body/PaymentMethod/Value']}</td>
    </tr>
    <tr>
      <td style="padding: 8px 12px; font-weight: 600;">Amount</td>
      <td style="padding: 8px 12px;">HK$ @{formatNumber(triggerOutputs()?['body/Amount'], 'N2')}</td>
    </tr>
  </table>

  <p>
    Please retain this email for your records. If you have any questions about your gift or would like to
    learn more about how your support creates impact, simply reply to this email.
  </p>

  <p style="margin-top: 24px;">
    Warm regards,<br/>
    <strong>Development &amp; Donor Relations Team</strong><br/>
    <span style="color: #605e5c; font-size: 12px;">[Your Organization Name]</span>
  </p>
</div>
```

> **Tip:** Replace `HK$` with your local currency symbol if needed, and verify the exact Power Automate dynamic content token names (`Get_Donor`, `Compose_Receipt_Ref`) match your action names.
