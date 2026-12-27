# HomeFinders Realty — Salesforce Admin Practice Project

Hi! I'm a **B.E. Computer Engineering fresh graduate** learning and practicing **basic Salesforce Administrator** concepts.

Built as a hands-on Salesforce Admin practice project based on a mock real-estate tracking scenario (**HomeFinders Realty — Property & Viewing Tracker**) in a free **Salesforce Developer Edition** org.

---

## Project Goal
Build a simple real estate tracking app in Salesforce Lightning to replace spreadsheets so agents can track:
* Buyer inquiries (`Leads`) and qualified buyers (`Contacts`)
* Listed properties (`Property`) across Residential and Commercial types
* Scheduled and completed property visits (`Viewing`)
* Automated follow-up tasks and status updates using **Salesforce Flow**
* Basic reports and a dashboard to monitor inventory and viewings

---

## What I Built & Practiced

### 1. App, Custom Objects & Data Model
* **Lightning App:** Created the **HomeFinders Realty** app with `Home`, `Leads`, `Contacts`, `Property's`, `Viewings`, `Reports`, and `Dashboards` tabs.
* **Custom Objects & Relationships:**
  * **`Property` (`Property__c`):** Tracks `Property Title`, `Property Type` (*Apartment, Villa, Commercial, Plot*), `City`, `Listing Price`, `Minimum Acceptable Price`, `Bedrooms`, `Listing Date`, and `Status` (*Available, Under Offer, Sold*).
  * **`Viewing` (`Viewing__c`):** Tracks `Viewing NO` (Auto Number), `Scheduled Date/Time`, `Viewing Status` (*Scheduled, Completed, Cancelled, No-Show*), `Buyer Feedback`, and `Offer Amount`.
  * **Master-Detail Relationship:** `Viewing` → `Property` (so each property owns its viewings).
  * **Lookup Relationship:** `Viewing` → `Contact` (`Buyer__c` field).
* **Calculated Fields (on `Property`):**
  * `Total Viewings` (**Roll-Up Summary** — `COUNT` of child `Viewing` records).
  * `Days on Market` (**Formula (Number)** — calculates days since `Listing Date`).

![Schema Builder Data Model](screenshots/02-schema-builder-data-model.png)

---

### 2. UI Customization & Validation Rules
* **Record Types & Page Layouts:** Created **Residential** and **Commercial** Record Types on `Property` with separate layouts (`Bedrooms` is shown on Residential and removed from Commercial), plus separate Lightning Record Pages.
* **Status Path:** Added a visual `Status` Path (*Available → Under Offer → Sold*) on the Property record page.
* **Validation Rules:**
  1. `Valid_Price` (`Property`): Blocks saving if `Minimum Acceptable Price < 0`.
  2. `No_Past_Viewings` (`Viewing`): Prevents creating a new Viewing with a past `Scheduled Date/Time` (`ISNEW() && Scheduled_Date_Time__c < NOW()`).
  3. `Require_Feedback` (`Viewing`): Requires `Buyer Feedback` when `Viewing Status` is marked `Completed`.

| Properties List View | Property Record Page & Path | Viewings List View |
| :---: | :---: | :---: |
| ![Properties List View](screenshots/03-properties-list-view.png) | ![Property Record Page](screenshots/04-property-record-page-path.png) | ![Viewings List View](screenshots/05-viewings-list-view.png) |

---

### 3. Basic Security & Access Control
* **Role Hierarchy:** Configured `Sales Manager` and `Property Agent` (reporting to `Sales Manager`).
* **Organization-Wide Defaults (OWD):** Set `Property` sharing to **Private**.
* **Field-Level Security (FLS) & Permission Set:** Restricted `Minimum Acceptable Price` using FLS and created the **`Minimum Acceptable Price`** Permission Set (`Minimum_Acceptable_Price`) so access can be granted selectively (e.g., to a `Sales Manager`).

---

### 4. Automation (Record-Triggered Flows)
Built and tested two **After-Save (Actions and Related Records)** Record-Triggered Flows on `Viewing`:

1. **`Viewing - Auto Create Follow Up Task` (`Viewing_Auto_Create_Follow_Up_Task`)**
   * Runs when a `Viewing` is **created** with `Viewing Status = Scheduled`.
   * Creates a follow-up `Task` assigned to the parent Property's Owner, due 1 day after the scheduled viewing date.
2. **`Viewing - Update Property Status on Offer` (`Viewing_Update_Property_Status_on_Offer`)**
   * Runs when a `Viewing` is **created or updated** to meet `Offer Amount > 0`.
   * Checks a Decision (`Is Property Available?`) and updates the parent `Property`'s `Status` to **`Under Offer`** only if it is currently `Available`.

| Flow 1: Auto Create Follow-Up Task | Flow 2: Update Property Status on Offer |
| :---: | :---: |
| ![Flow 1](screenshots/06-flow-auto-create-follow-up-task.png) | ![Flow 2](screenshots/07-flow-update-property-status-on-offer.png) |

---

### 5. Data Import, Reports & Dashboard
* **Data Import Wizard:** Loaded sample records using CSV files (splitting Properties into Residential and Commercial CSVs so each Record Type maps cleanly).
* **Reports (`propertiesReport` folder):**
  * `Available Properties by Type`
  * `Properties by Status`
  * `Viewings by Property`
* **Dashboard (`HomeFinders Overview`):** Pinned on the Home page alongside Viewings, Properties, and Tasks—showing **Properties by Status** (Donut), **Total Listing Value (Available)** (Metric), and **Total Viewings per Property** (Bar Chart).

![HomeFinders Overview Dashboard](screenshots/01-home-dashboard-overview.png)

---

## Folder Structure
* [`force-app/`](force-app/) & [`manifest/package.xml`](manifest/package.xml) — Metadata retrieved from my Developer Edition org using Salesforce CLI (`sf`).
* [`data/`](data/) — Sample CSVs (`1_leads.csv`, `2_contacts.csv`, `3_properties_residential.csv`, `3_properties_commercial.csv`, `4_viewings.csv`) and [`data/IMPORT_GUIDE.md`](data/IMPORT_GUIDE.md).
* [`screenshots/`](screenshots/) — Screenshots of the app, Schema Builder, Flows, and Dashboard.

---

*Built as a hands-on Salesforce Admin practice project based on a mock real-estate tracking scenario.*
