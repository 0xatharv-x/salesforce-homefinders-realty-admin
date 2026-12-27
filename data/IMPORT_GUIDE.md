# Sample Data Import Notes

These CSV files are the sample records I used to populate and test the app using Salesforce **Data Import Wizard** (**Setup > Data Import Wizard**).

---

## Import Order

1. **`1_leads.csv`** (12 Leads)
   * Import into **Standard Objects > Leads > Add new records**.
2. **`2_contacts.csv`** (10 Buyer Contacts + Accounts)
   * Import into **Standard Objects > Accounts and Contacts > Add new records** (Match Contact by `Email`, Match Account by `Name`).
3. **Properties (Split by Record Type into 2 CSVs):**
   * **`3_properties_residential.csv`** (9 Residential properties — includes `Bedrooms`)
     * Import into **Custom Objects > Property's > Add new records**, select **Residential** Record Type, and map `Property Title` + all columns.
   * **`3_properties_commercial.csv`** (6 Commercial & Plot properties — excludes `Bedrooms`)
     * Import into **Custom Objects > Property's > Add new records**, select **Commercial** Record Type, and map `Property Title` + all columns.
   * *(Note: Importing Residential and Commercial separately made it easy to assign Record Types cleanly without needing `Bedrooms` on Commercial rows.)*
4. **`4_viewings.csv`** (23 Viewings — or **`india-locale/4_viewings.csv`** if your Salesforce User Locale is `English (India)`)
   * **Before importing:** Temporarily deactivate the **`No_Past_Viewings`** validation rule on `Viewing` so historical November/early-December 2026 rows can load, then re-activate it right after.
   * Import into **Custom Objects > Viewings > Add new records**.
   * Match **Property** by **`Property Title` (`Property__c` Name)** and **Buyer** by **`Contact Name`**.
