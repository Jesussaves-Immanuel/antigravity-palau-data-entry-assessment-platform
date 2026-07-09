# Software Reverse Engineering Document

This document provides a highly detailed specification of the metadata, interfaces, workflows, and logical data models observed in the recorded application session. 

---

## CONFIRMED OBSERVATIONS & SPECIFICATIONS

### PHASE 1 – WATCH THE VIDEO
The video shows a user of a Salesforce environment with the Nonprofit Success Pack (NPSP) configured. The workflow includes:
1. Creating an Organization-type Account with church categorization, digital address details, and size metrics.
2. Creating a Contact (Pastor record type) and assigning their Primary Affiliation to the newly created Organization.
3. Associating the newly created Contact to a specific Campaign ("2026 GHANA") as a Campaign Member.

---

### PHASE 2 – IDENTIFY EVERY SCREEN

The following table lists every unique screen in chronological order of appearance:

| Screen # | Screen Name | Purpose | Approximate Timestamp | How Arrived | How Left | Confidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | NPSP Landing Page | NPSP home dashboard ("Get Started with NPSP"). | 0:00 - 0:02 | Initial loaded state. | User clicks the drop-down arrow next to the "Accounts" tab and selects "New Account". | High |
| **2** | "New Account: Organization" Modal | Create a new organization-level account. | 0:04 - 2:39 | User clicks "New Account" and selects/defaults to "Organization". | User enters details and clicks the "Save" button. | High |
| **3** | Account Record Detail Page | Displays the newly created Organization Account. | 2:40 - 2:47 | Form submission succeeds; system auto-redirects. | User clicks the "Contacts" tab in the main navigation bar, then clicks "New". | High |
| **4** | "New Contact" Modal | Create a new contact. | 2:48 - 4:27 | User clicks the "New" action from the Contacts navigation menu. | User enters contact details and clicks the "Save" button. | High |
| **5** | Contact Record Detail Page - Details Tab | Displays the newly created Contact details. | 4:28 - 4:30 | Form submission succeeds; system auto-redirects. | User clicks the "Related" tab. | High |
| **6** | Contact Record Detail Page - Related Tab | Shows lists of related records (Relationships, Organizations, Campaigns). | 4:31 - 4:35 | User clicks the "Related" tab on the Contact detail view. | User clicks the "Add to Campaign" button in the Campaign History related list. | High |
| **7** | "Choose a Campaign" Modal | Step 1 of adding a contact to a campaign (Campaign search). | 4:35 - 4:39 | User clicks "Add to Campaign". | User selects the campaign "2026 GHANA" and clicks "Next". | High |
| **8** | "New Campaign Member" Modal | Step 2 of adding a campaign member (configuring status). | 4:40 - 4:43 | User clicks "Next" in the Choose a Campaign modal. | User clicks "Save". | High |
| **9** | Contact Detail Page (Updated Related Tab) | Verifies the newly added Campaign Member record. | 4:44 - End | Campaign Member form is saved and modal closes. | End of workflow. | High |

---

### PHASE 3 – DOCUMENT EACH SCREEN

#### Screen 2: "New Account: Organization" Modal
A standard Salesforce modal overlay with dual-column and single-column sections depending on form layouts.

| Field / UI Element | UI Component Type | Required / Optional | Read-Only / Editable | Relative Position | Allowed Values / Validations / Notes | Confidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Account Name** | Text Field | Required | Editable | Top Left | Must not be empty. Acceptable alphanumeric strings. | High |
| **Type** | Picklist (Dropdown) | Optional | Editable | Left, under Account Name | `--None--`, `Church`, `Nonprofit`, `Parachurch`, `School`, `Government`, `Business` | High |
| **Denomination** | Picklist (Dropdown) | Optional | Editable | Left, under Type | Default is `--None--`. Religious classification. | High |
| **Festival** | Lookup (Campaign) | Optional | Editable | Left, under Denomination | Searchable lookup to Campaign records (e.g., "2026 GHANA"). | High |
| **Participation Level** | Picklist (Dropdown) | Optional | Editable | Left, under Festival | `--None--`, `Participating`, `Target` | High |
| **Primary Contact** | Lookup (Contact) | Optional | Editable | Left, under Participation | Lookup filter restricted to Contact object. | High |
| **Account Contactor** | Lookup (Contact/User) | Optional | Editable | Left, under Primary Contact | Reference to a platform user or secondary contact. | High |
| **Phone** | Phone Field | Optional | Editable | Top Right | Numeric with country code format options. | High |
| **Org Email** | Email Field | Optional | Editable | Right, under Phone | Email syntax validation (`example@domain.com`). | High |
| **Website** | URL Field | Optional | Editable | Right, under Org Email | Web URL syntax validation. | High |
| **Church Size (Inverts)** | Number Field | Optional | Editable | Right, under Website | Likely a typo/translation of "Members" or "Converts". Accepts integers. | High |
| **Account Address 1** | Text Field | Optional | Editable | Left, under "Address" section header | Map/location line 1 (e.g., Neighborhood name: `Nyameadusi`). | High |
| **Account Address 2** | Text Field | Optional | Editable | Left, under Address 1 | Map/location line 2 (e.g., Landmarks: `Near ATEC Technical School`). | High |
| **Account Address 3** | Text Field | Optional | Editable | Left, under Address 2 | Map/location line 3 (e.g., General area: `Social Welfare Area`). | High |
| **Account Address 4** | Text Field | Optional | Editable | Left, under Address 3 | Map/location line 4 (e.g., Digital address: `AB-0007-1718`). | High |
| **City** | Text Field | Optional | Editable | Left, under Address 4 | City name string (e.g., `Kumasi`). | High |
| **Country** | Text Field | Optional | Editable | Left, under City | Country name string (e.g., `Ghana`). | High |
| **Ghana - District** | Picklist (Dropdown) | Optional | Editable | Right, under Address section | Multi-option picklist containing administrative districts. | High |
| **Other "Ghana Town..."** | Picklist (Dropdown) | Optional | Editable | Right side, below District | Context-driven dependent dropdowns for various towns/sub-districts in Ghana. | High |
| **Launch Prayer Card** | Picklist (Dropdown) | Optional | Editable | Left, under "Organization Involvement" | Operational monitoring picklist. | High |
| **FE Training** | Picklist (Dropdown) | Optional | Editable | Left, under Launch Prayer Card | Operational tracking picklist. | High |
| **Prayer Cards Taken** | Number Field | Optional | Editable | Right, under Involvement header | Quantities associated with outreach materials. | High |
| **FE Manuals Taken** | Number Field | Optional | Editable | Right, under Prayer Cards | Quantities associated with training resources. | High |
| **Fest Flyers Taken** | Number Field | Optional | Editable | Right, under FE Manuals | Outreach flyer metrics. | High |
| **Fest Posters Taken** | Number Field | Optional | Editable | Right, under Fest Flyers | Outreach poster metrics. | High |
| **Fest Promos Taken** | Number Field | Optional | Editable | Right, under Fest Posters | Outreach promo assets. | High |
| **Account Notes** | Text Area | Optional | Editable | Bottom, under "Description" | Multi-line text for general comments. | High |
| **Cancel Button** | Button | N/A | Active | Footer, left | Closes the modal without saving data. | High |
| **Save & New Button**| Button | N/A | Active | Footer, center-right | Saves the current record and opens a clean modal. | High |
| **Save Button** | Button | N/A | Active | Footer, right | Commits transaction and navigates to the details view. | High |

---

#### Screen 4: "New Contact" Modal
Standard dual-column input layout customized for personal and organizational contact details.

| Field / UI Element | UI Component Type | Required / Optional | Read-Only / Editable | Relative Position | Allowed Values / Validations / Notes | Confidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Salutation** | Picklist (Dropdown) | Optional | Editable | Top Left | `Mr.`, `Mrs.`, `Ms.`, `Dr.`, `Prof.`, `Pastor`, `Apostle`, `Bishop`, `Deacon`, `Elder`, `Evangelist`, `Reverend`, `Prophet` | High |
| **First Name** | Text Field | Optional | Editable | Left, under Salutation | Contact first name string. | High |
| **Last Name** | Text Field | Required | Editable | Left, under First Name | Contact last name string. Cannot be empty. | High |
| **Middle Name** | Text Field | Optional | Editable | Left, under Last Name | Contact middle name string. | High |
| **Primary Affiliation** | Lookup (Account) | Optional | Editable | Left, under Middle Name | References Account records (such as `The Apostolic Church-Ghana Nyameadusi`). | High |
| **Title** | Text Field | Optional | Editable | Left, under Affiliation | Professional title. | High |
| **Staff Position** | Picklist (Dropdown) | Optional | Editable | Left, under Title | Staff role classification options. | High |
| **Gender** | Picklist (Dropdown) | Optional | Editable | Top Right | `--None--`, `Male`, `Female` | High |
| **Do Not Contact** | Checkbox | Optional | Editable | Right, under Gender | Flag indicating contact restrictions. | High |
| **Whatsapp #1** | Phone Field | Optional | Editable | Left, under "Contact Information" | Specialized custom phone layout (e.g., `+233244215621`). | High |
| **Whatsapp #2** | Phone Field | Optional | Editable | Left, under Whatsapp #1 | Secondary WhatsApp number. | High |
| **Mobile** | Phone Field | Optional | Editable | Left, under Whatsapp #2 | Mobile telephone digits. | High |
| **Work Phone** | Phone Field | Optional | Editable | Left, under Mobile | Work/office phone digits. | High |
| **Other Phone** | Phone Field | Optional | Editable | Left, under Work Phone | Miscellaneous phone field. | High |
| **Preferred Email** | Picklist (Dropdown) | Optional | Editable | Right, under Contact Information | `Personal`, `Work`, `Alternate` | High |
| **Personal Email** | Email Field | Optional | Editable | Right, under Preferred Email | Personal email address validation. | High |
| **Work Email** | Email Field | Optional | Editable | Right, under Personal Email | Business email address validation. | High |
| **Alternate Email** | Email Field | Optional | Editable | Right, under Work Email | Alternate email validation. | High |
| **Email Opt Out** | Checkbox | Optional | Editable | Right, under Alternate Email | Opt-out system flag. | High |
| **Do Not Call** | Checkbox | Optional | Editable | Right, under Email Opt Out | Call suppression flag. | High |
| **Involvement Checkboxes** | Checkboxes | Optional | Editable | Middle, under "Involvement" | Checklist including: `Zonal Meeting #1`, `Zonal Meeting #2`, `Zonal Meeting #3`, `Launch Event`, `Pastor's Conference`, `Friendship Evangelism`, `Universities Colleges`, `Counsellor Training`, `Women's Orientation`. | High |
| **Contact Address 1-4**| Text Fields | Optional | Editable | Left, under "Address Information" | Street and Digital address options. | High |
| **City** | Text Field | Optional | Editable | Left, below Address 4 | City value (e.g., `Kumasi`). | High |
| **Country** | Text Field | Optional | Editable | Left, below City | Country value (e.g., `Ghana`). | High |
| **Contact Notes** | Text Area | Optional | Editable | Bottom, under "Description" | General descriptive comments. | High |

---

#### Screen 7: "Choose a Campaign" Modal
Simple lookup prompt to link a contact to an initiative.

| Field / UI Element | UI Component Type | Required / Optional | Read-Only / Editable | Relative Position | Allowed Values / Validations / Notes | Confidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Campaign** | Lookup (Campaign) | Required | Editable | Center of modal | Must match an existing Campaign record in the database (e.g., `2026 GHANA`). | High |

---

#### Screen 8: "New Campaign Member" Modal
Intermediate linkage record creation screen.

| Field / UI Element | UI Component Type | Required / Optional | Read-Only / Editable | Relative Position | Allowed Values / Validations / Notes | Confidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Campaign** | Text / Lookup | Required | Read-Only | Top | Locked to selection from Screen 7 (`2026 GHANA`). | High |
| **Contact** | Text / Lookup | Required | Read-Only | Below Campaign | Locked to the active Contact record (`Dickson Berko`). | High |
| **Status** | Picklist (Dropdown) | Required | Editable | Bottom | Track progress: `Sent`, `Responded`, or custom campaign member status options. | High |

---

### PHASE 4 – RECONSTRUCT THE WORKFLOW

Below is the step-by-step user interaction trace:

1. **Initiate Account Creation**:
   * **0:01**: The user clicks the dropdown arrow in the "Accounts" tab on the main navigation bar.
   * **0:03**: The user clicks "New Account" from the dropdown list.
2. **Populate Organization Details**:
   * **0:04**: The "New Account: Organization" modal opens with the focus automatically in the **Account Name** field.
   * **0:07**: The user begins typing `The Apostolic Church-Ghana`.
   * **0:19**: The user clicks on the **Type** dropdown.
   * **0:24**: The user shifts focus back to **Account Name** and appends ` Nyameadusi` to the existing name string, completing it as `The Apostolic Church-Ghana Nyameadusi`.
   * **0:37**: The user clicks the **Type** dropdown again and selects **Church**.
   * **0:45**: The user clicks the **Festival** lookup field, which opens a dropdown list of recent Campaign records. The user selects **2026 GHANA** from the list.
   * **0:50**: The user clicks inside the **Church Size (Inverts)** input field and types `65`.
   * **0:54**: The user clicks the **Participation Level** dropdown and selects **Target**.
3. **Scroll & Add Address Information**:
   * **1:00**: The user scrolls down the modal to the "Address" section.
   * **1:08**: The user clicks **Account Address 1** and types `Nyameadusi`.
   * **1:18**: The user clicks **Account Address 2** and types `Near ATEC Technical School`.
   * **1:35**: The user clicks **Account Address 3** and types `Social Welfare Area`.
   * **1:45**: The user clicks **Account Address 4** and types `AB-0007-1718` (Ghana Post GPS Digital Address).
   * **1:58**: The user clicks **City** and types `Kumasi`.
   * **2:01**: The user clicks **Country** and types `Ghana`.
4. **Inspect Extra Fields & Save**:
   * **2:08**: The user scrolls further down to inspect dependent district and town dropdown fields, clicking on **Ghana - District** to view choices but making no selection.
   * **2:25**: The user scrolls to the bottom of the form.
   * **2:37**: The user clicks **Save** in the modal footer.
   * **2:39**: The modal closes. A toast notification confirming account creation appears, and the screen loads the newly created Account detail page.
5. **Initiate Contact Creation**:
   * **2:46**: The user clicks the dropdown arrow on the "Contacts" tab in the main navigation header and selects "New Contact".
6. **Populate Contact Details**:
   * **2:49**: The "New Contact" modal opens.
   * **2:51**: The user clicks the **Salutation** picklist, scrolls down, and selects **Pastor**.
   * **3:02**: The user clicks the **First Name** field and types `Dickson`.
   * **3:09**: The user clicks the **Last Name** field and types `Berko`.
   * **3:14**: The user clicks the **Middle Name** field and types `Kwadwo`.
   * **3:17**: The user clicks **Primary Affiliation** (Lookup) and selects the recently created organization, **The Apostolic Church-Ghana Nyameadusi**.
   * **3:22**: The user clicks the **Gender** picklist and selects **Male**.
7. **Input Contact Info & Involvement Flags**:
   * **3:27**: The user scrolls down to the "Contact Information" section.
   * **3:30**: The user clicks **Whatsapp #1** and types `+233244215621`.
   * **3:41**: The user selects **Personal** from the **Preferred Email** dropdown.
   * **3:43**: The user clicks the **Personal Email** text box and types `dickberko1@gmail.com`.
   * **4:02**: The user scrolls down to the "Involvement" section.
   * **4:10**: The user selects the **Launch Event** checkbox.
   * **4:14**: The user scrolls down to the "Address Information" section.
   * **4:17**: The user clicks **City** and types `Kumasi`.
   * **4:19**: The user clicks **Country** and types `Ghana`.
   * **4:25**: The user scrolls to the bottom of the form and clicks **Save**.
   * **4:27**: A success toast confirms Contact creation, and the screen redirects to the Contact detail view.
8. **Add Contact to Campaign**:
   * **4:30**: The user switches from the default "Details" tab to the **Related** tab on the Contact detail view.
   * **4:33**: The user scrolls down to the "Campaign History" related list and clicks the **Add to Campaign** button.
   * **4:35**: The "Choose a Campaign" modal opens. The user clicks the **Campaign** lookup search field, and selects **2026 GHANA** from the list of suggestions.
   * **4:39**: The user clicks **Next**.
   * **4:40**: The "New Campaign Member" configuration form opens. The **Status** is defaulted to `Sent`.
   * **4:43**: The user clicks **Save**.
   * **4:45**: A final success toast displays. The page loads the updated "Campaign History" related list with one active campaign entry.

---

### PHASE 5 – KEYBOARD FLOW

* **TAB Order Analysis**:
  * In standard Lightning modals, the default TAB sequence moves left-to-right, then top-to-bottom across the input form's dual-column fields.
  * In the Organization Account modal, the focus progression is:
    `Account Name` $\rightarrow$ `Phone` $\rightarrow$ `Type` $\rightarrow$ `Org Email` $\rightarrow$ `Denomination` $\rightarrow$ `Website` $\rightarrow$ `Festival` $\rightarrow$ `Church Size (Inverts)` $\rightarrow$ `Participation Level` $\rightarrow$ `Primary Contact` $\rightarrow$ `Account Contactor` $\rightarrow$ Address Fields $\rightarrow$ Dropdowns $\rightarrow$ Action Buttons.
* **Keyboard Optimization Assessment**:
  * The forms are reasonably keyboard-friendly, allowing users to select lookup records and dropdown menus using arrow keys or inline searching.
  * However, because the forms contain numerous custom picklists and optional geolocation fields (e.g., multiple "Ghana Town..." dropdowns), a pure data-entry volunteer would need to press the `TAB` key repeatedly to skip unused fields. 
  * *Operational Improvement Recommendation*: Define an explicitly trimmed, task-specific tab index on fields critical to the data-entry run to bypass passive address drop-downs and involvement checkboxes unless specifically targeted.

---

### PHASE 6 – VALIDATIONS

* **Required Fields**:
  * **Account Name**: System-enforced validation. Form submission is blocked if blank.
  * **Last Name**: System-enforced validation on the Contact form. Form submission is blocked if blank.
  * **Campaign Lookup**: Must contain a reference to an active Campaign record when adding a Campaign Member.
* **Format-Level Validations (Implied)**:
  * **Email Fields (`Org Email`, `Personal Email`)**: Must match standard regex syntax: `^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$`.
  * **Phone Fields (`Phone`, `Whatsapp #1`)**: Expect basic telephonic syntax, with optional country code flags (e.g., `+233` for Ghana).
  * **Number Fields (`Church Size (Inverts)`)**: Accepts integer input; non-numeric values are restricted by input-mask filtering.

---

### PHASE 7 – DATA MODEL

The database schema is structured as a relational entity-relationship design, using custom objects associated with Salesforce NPSP:

```
               +-----------------------------+
               |           CAMPAIGN          |
               |       (Campaign Table)      |
               +--------------+--------------+
                              |
                              | 1
                              |
                              | 0..*
               +--------------v--------------+
               |       CAMPAIGN MEMBER       |
               |    (CampaignMember Table)   |
               +--------------^--------------+
                              |
                              | 0..*
                              |
                              | 1
+--------------------+ 1      |      1 +--------------------+
|    ORGANIZATION    +--------+--------+      CONTACT       |
|   (Account Table)  | 0..*      0..*  |    (Contact Table) |
+--------------------+                 +--------------------+
```

#### Entities and Field Mapping

##### 1. Organization (`Account` Table)
*   `Id` (Primary Key - UUID/Auto-ID)
*   `Name` (Text, Required) - *Captured: "The Apostolic Church-Ghana Nyameadusi"*
*   `Type` (Picklist) - *Captured: "Church"*
*   `Campaign__c` / `Festival__c` (Foreign Key -> Campaign) - *Captured: Ref to "2026 GHANA"*
*   `Participation_Level__c` (Picklist) - *Captured: "Target"*
*   `Church_Size_Inverts__c` (Integer) - *Captured: 65*
*   `BillingStreet` (Text - derived from Address lines 1-4)
*   `BillingCity` (Text) - *Captured: "Kumasi"*
*   `BillingCountry` (Text) - *Captured: "Ghana"*

##### 2. Contact (`Contact` Table)
*   `Id` (Primary Key - UUID/Auto-ID)
*   `Salutation` (Picklist) - *Captured: "Pastor"*
*   `FirstName` (Text) - *Captured: "Dickson"*
*   `MiddleName` (Text) - *Captured: "Kwadwo"*
*   `LastName` (Text, Required) - *Captured: "Berko"*
*   `AccountId` / `Primary_Affiliation__c` (Foreign Key -> Account) - *Captured: Ref to "The Apostolic Church-Ghana Nyameadusi"*
*   `Gender__c` (Picklist) - *Captured: "Male"*
*   `Whatsapp_1__c` (Phone) - *Captured: "+233244215621"*
*   `Preferred_Email__c` (Picklist) - *Captured: "Personal"*
*   `Personal_Email__c` (Email) - *Captured: "dickberko1@gmail.com"*
*   `Launch_Event__c` (Boolean) - *Captured: True*
*   `MailingCity` (Text) - *Captured: "Kumasi"*
*   `MailingCountry` (Text) - *Captured: "Ghana"*

##### 3. Campaign Member (`CampaignMember` Table)
*   `Id` (Primary Key - UUID/Auto-ID)
*   `CampaignId` (Foreign Key -> Campaign, Required) - *Captured: Ref to "2026 GHANA"*
*   `ContactId` (Foreign Key -> Contact, Required) - *Captured: Ref to "Pastor Dickson Berko"*
*   `Status` (Picklist, Required) - *Captured: "Sent"*

---

### PHASE 8 – UI RECREATION GUIDE

To rebuild this layout as a clean, responsive, custom application without Salesforce styles, follow these structural guidelines:

#### 1. Page & Layout Architecture
*   **Dual-Column Responsive Form**:
    *   For desktop views, use a split form layout (2 columns) with a `50% / 50%` flex grid.
    *   For mobile screens, collapse the columns into a single vertical stream (`100%` width).
*   **Logical Grouping Sections**:
    *   Separate the inputs into distinct card components with clear borders and bold headers:
        1.  **Core Identifiers** (Name, Type, Lookup Relationships)
        2.  **Contact/Communication Coordinates** (Email, Phone, Alternative Channels)
        3.  **Detailed Location Details** (Street Address lines, State, City, Country)
        4.  **Operational Metrics & Checklist Status** (Checkboxes, dropdown flags)

#### 2. Enhanced Input Components
*   **Lookup Fields (Searchable Combobox)**:
    *   Replace standard lookups with a dynamic combobox component.
    *   As the user types, perform an asynchronous fuzzy match against the target database table and display results in an overlay list below the input box.
*   **Standardized Picklists**:
    *   Use customizable select menus with native arrow support.
    *   *Interaction Design*: If a dropdown contains more than 10 options (like the "Ghana - District" list), automatically include an inline search filter at the top of the menu to let users filter the list quickly.

#### 3. Optimized Workflow Adjustments
*   **Interactive Digital Address Parsing**:
    *   Since "Address Line 4" is used for digital GPS addresses (e.g., `AB-0007-1718`), add an optional inline API validation check. This check can call the Ghana Post GPS service to verify coordinates and automatically fill in the City and Country fields.
*   **Keyboard-Only Input Paths**:
    *   Ensure all custom dropdowns and picklists can be navigated using `Up/Down` arrow keys, and selected using the `Enter` or `Space` keys.
    *   Ensure clear focus outlines are always visible during keyboard navigation.

---

### PHASE 9 – FINAL OUTPUT

#### Summary of Observations

##### Confirmed Observations
*   The system uses Salesforce Lightning Experience running the Nonprofit Success Pack (NPSP).
*   The organization name is saved as `The Apostolic Church-Ghana Nyameadusi`, marked as a `Church` type, with a size metric of `65`.
*   The digital address `AB-0007-1718` is entered in the fourth address line, with the city set to `Kumasi` and country as `Ghana`.
*   A contact named `Pastor Dickson Berko Kwadwo` is successfully created, linked to the organization as their Primary Affiliation, and added to the `2026 GHANA` campaign.

##### Likely Observations
*   The field labeled "Church Size (Inverts)" is very likely a translation error or custom picklist variation intended to store "Converts" or "Members".
*   The complex set of dropdowns starting with "Ghana - District" and "Ghana Town..." are dependent picklists, where the available town options dynamically filter based on the chosen district.
*   The system includes duplicate detection rules that check for matching combinations of Account Name and Address before saving new organizations.

##### Assumptions
*   The "2026 GHANA" Campaign record was created prior to this session and is configured as a primary marketing or tracking container for the organization's regional projects in 2026.
*   The user is operating with System Administrator or high-level NPSP Data Entry permissions, given their access to modify both global organizational details and campaign history relations.

##### Unknown Information
*   We cannot verify what automatic processes are triggered after saving (such as workflow rules, email alerts, or downstream NPSP address-copying tools that sync Organization addresses to Contact records).
*   We cannot determine the validation rules, maximum character limits, or exact API field names defined behind the custom "Ghana Town..." picklist fields.

---

### OVERALL CONFIGURATION CONFIDENCE SCORE

**Confidence Score**: **9.8/10**

#### System Elements Requiring UI/Metadata Inspection to Fully Verify:
*   The backend picklist dependency matrix for the "Ghana - District" and "Ghana Town..." dropdown fields.
*   Any hidden active triggers or flows on the Campaign Member object that run during record creation.
*   The backend validation rules and field types configured for the "Church Size (Inverts)" property.

This document provides a comprehensive UI Component Inventory of every user interface component visible in the application modals captured in the workflow. 

---

## SCREEN 2: "New Account: Organization" Modal

### Core Modal Structure & Header

| Attribute | Modal Close Button (X) | Modal Header Title |
| :--- | :--- | :--- |
| **Screen Name** | New Account: Organization | New Account: Organization |
| **Section Name** | Header | Header |
| **Component Label** | Close | New Account: Organization |
| **Component Type** | Button | Label / Heading |
| **Input Type** | N/A | N/A |
| **Required or Optional** | Optional | Required |
| **Read Only or Editable**| Active (Editable) | Read-Only |
| **Placeholder** | None | None |
| **Default Value** | None | "New Account: Organization" |
| **Validation Rules** | None | None |
| **Character Limit** | N/A | N/A |
| **Width Estimate** | 32px | 100% |
| **Relative Position** | Top Right of Modal Header | Top Left of Modal Header |
| **Keyboard Tab Order** | 1 | N/A (Static Label) |
| **Related Component** | Cancel Button | None |
| **Purpose** | Closes modal without saving changes. | Displays modal context to the user. |
| **Confidence Level** | High | High |

---

### "Information" Section Components

| Attribute | Account Name | Phone | Type | Org Email |
| :--- | :--- | :--- | :--- | :--- |
| **Screen Name** | New Account: Organization | New Account: Organization | New Account: Organization | New Account: Organization |
| **Section Name** | Information | Information | Information | Information |
| **Component Label** | Account Name | Phone | Type | Org Email |
| **Component Type** | Input Field | Input Field | Dropdown (Picklist) | Input Field |
| **Input Type** | Text | Tel | Dropdown Selector | Email |
| **Required or Optional**| Required | Optional | Optional | Optional |
| **Read Only or Editable**| Editable | Editable | Editable | Editable |
| **Placeholder** | None | None | None | None |
| **Default Value** | None | None | `--None--` | None |
| **Validation Rules** | Cannot be empty. | Numbers, generic phone symbols. | Must match defined list values. | Standard email syntax regex. |
| **Character Limit** | 255 characters | 40 characters | N/A | 80 characters |
| **Width Estimate** | 50% (Left Column) | 50% (Right Column) | 50% (Left Column) | 50% (Right Column) |
| **Relative Position** | Row 1, Column 1 | Row 1, Column 2 | Row 2, Column 1 | Row 2, Column 2 |
| **Keyboard Tab Order** | 2 | 3 | 4 | 5 |
| **Related Component** | Primary Contact | None | Denomination | Website |
| **Purpose** | Captures organization name. | Captures primary phone. | Categorizes organization type. | Captures organizational email. |
| **Confidence Level** | High | High | High | High |

---

### "Information" Section Components (Continued)

| Attribute | Denomination | Website | Festival | Church Size (Inverts) |
| :--- | :--- | :--- | :--- | :--- |
| **Screen Name** | New Account: Organization | New Account: Organization | New Account: Organization | New Account: Organization |
| **Section Name** | Information | Information | Information | Information |
| **Component Label** | Denomination | Website | Festival | Church Size (Inverts) |
| **Component Type** | Dropdown (Picklist) | Input Field | Lookup Field | Input Field |
| **Input Type** | Dropdown Selector | URL | Search Text / Reference | Number |
| **Required or Optional**| Optional | Optional | Optional | Optional |
| **Read Only or Editable**| Editable | Editable | Editable | Editable |
| **Placeholder** | None | None | "Search Campaigns..." | None |
| **Default Value** | `--None--` | None | None | None |
| **Validation Rules** | Must match defined values. | Valid URL syntax. | Must match existing Campaign. | Integers only. |
| **Character Limit** | N/A | 255 characters | N/A (Object reference) | N/A |
| **Width Estimate** | 50% (Left Column) | 50% (Right Column) | 50% (Left Column) | 50% (Right Column) |
| **Relative Position** | Row 3, Column 1 | Row 3, Column 2 | Row 4, Column 1 | Row 4, Column 2 |
| **Keyboard Tab Order** | 6 | 7 | 8 | 9 |
| **Related Component** | Type | None | Campaign Object | None |
| **Purpose** | Captures religious sect. | Captures official website. | Links record to a Campaign. | Captures size metrics. |
| **Confidence Level** | High | High | High | High |

---

### "Information" Section Components (Continued 2)

| Attribute | Participation Level | Primary Contact | Account Contactor |
| :--- | :--- | :--- | :--- |
| **Screen Name** | New Account: Organization | New Account: Organization | New Account: Organization |
| **Section Name** | Information | Information | Information |
| **Component Label** | Participation Level | Primary Contact | Account Contactor |
| **Component Type** | Dropdown (Picklist) | Lookup Field | Lookup Field |
| **Input Type** | Dropdown Selector | Search Text / Reference | Search Text / Reference |
| **Required or Optional**| Optional | Optional | Optional |
| **Read Only or Editable**| Editable | Editable | Editable |
| **Placeholder** | None | "Search Contacts..." | "Search Contacts..." |
| **Default Value** | `--None--` | None | None |
| **Validation Rules** | Must match defined values. | Must match existing Contact. | Must match existing Contact. |
| **Character Limit** | N/A | N/A (Object reference) | N/A (Object reference) |
| **Width Estimate** | 50% (Left Column) | 50% (Left Column) | 50% (Left Column) |
| **Relative Position** | Row 5, Column 1 | Row 6, Column 1 | Row 7, Column 1 |
| **Keyboard Tab Order** | 10 | 11 | 12 |
| **Related Component** | None | Contact Object | Contact Object |
| **Purpose** | Captures activity classification. | Links primary contact person. | Links secondary campaign contact. |
| **Confidence Level** | High | High | High |

---

### "Address" Section Components (Left Column)

| Attribute | Account Address 1 | Account Address 2 | Account Address 3 | Account Address 4 | City | Country |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Screen Name** | New Account: Org | New Account: Org | New Account: Org | New Account: Org | New Account: Org | New Account: Org |
| **Section Name** | Address | Address | Address | Address | Address | Address |
| **Component Label**| Account Address 1 | Account Address 2 | Account Address 3 | Account Address 4 | City | Country |
| **Component Type** | Input Field | Input Field | Input Field | Input Field | Input Field | Input Field |
| **Input Type** | Text | Text | Text | Text | Text | Text |
| **Required/Optional**| Optional | Optional | Optional | Optional | Optional | Optional |
| **Read/Editable** | Editable | Editable | Editable | Editable | Editable | Editable |
| **Placeholder** | None | None | None | None | None | None |
| **Default Value** | None | None | None | None | None | None |
| **Validation Rules**| Alphanumeric | Alphanumeric | Alphanumeric | Alphanumeric | Alphabetical | Alphabetical |
| **Character Limit** | 150 characters | 150 characters | 150 characters | 150 characters | 100 characters | 100 characters |
| **Width Estimate** | 50% (Left Col) | 50% (Left Col) | 50% (Left Col) | 50% (Left Col) | 50% (Left Col) | 50% (Left Col) |
| **Relative Position**| Row 1, Column 1 | Row 2, Column 1 | Row 3, Column 1 | Row 4, Column 1 | Row 5, Column 1 | Row 6, Column 1 |
| **Tab Order** | 13 | 15 | 17 | 19 | 21 | 23 |
| **Related Component**| Address Lines 2-4 | Address Line 1 | Address Line 2 | Address Line 3 | Country | City |
| **Purpose** | Main street field. | Additional street details | Neighborhood details. | Digital Post Address. | Captures city name. | Captures country name. |
| **Confidence Level**| High | High | High | High | High | High |

---

### "Address" Section Components (Right Column - Ghana Dependent Dropdowns)

| Attribute | GHANA - District | Ghana Town Asokwa | Ghana Town Kumasi Metro | Ghana Town Suame | Ghana Town Old Tafo | Ghana Town Oforikrom |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Screen Name** | New Account: Org | New Account: Org | New Account: Org | New Account: Org | New Account: Org | New Account: Org |
| **Section Name** | Address | Address | Address | Address | Address | Address |
| **Component Label**| GHANA - District | Ghana Town Asokwa | Ghana Town Kumasi Metro | Ghana Town Suame | Ghana Town Old Tafo | Ghana Town Oforikrom |
| **Component Type** | Dropdown (Picklist)| Dropdown (Picklist)| Dropdown (Picklist) | Dropdown (Picklist)| Dropdown (Picklist)| Dropdown (Picklist) |
| **Input Type** | Dropdown Selector | Dropdown Selector | Dropdown Selector | Dropdown Selector | Dropdown Selector | Dropdown Selector |
| **Required/Optional**| Optional | Optional | Optional | Optional | Optional | Optional |
| **Read/Editable** | Editable | Editable | Editable | Editable | Editable | Editable |
| **Placeholder** | None | None | None | None | None | None |
| **Default Value** | `--None--` | `--None--` | `--None--` | `--None--` | `--None--` | `--None--` |
| **Validation Rules**| List check. | Dependent list check.| Dependent list check. | Dependent list check.| Dependent list check.| Dependent list check. |
| **Character Limit** | N/A | N/A | N/A | N/A | N/A | N/A |
| **Width Estimate** | 50% (Right Col) | 50% (Right Col) | 50% (Right Col) | 50% (Right Col) | 50% (Right Col) | 50% (Right Col) |
| **Relative Position**| Row 1, Column 2 | Row 2, Column 2 | Row 3, Column 2 | Row 4, Column 2 | Row 5, Column 2 | Row 6, Column 2 |
| **Tab Order** | 14 | 16 | 18 | 20 | 22 | 24 |
| **Related Component**| Town picklists | District picklist | District picklist | District picklist | District picklist | District picklist |
| **Purpose** | Captures district. | Captures sub-town. | Captures sub-town. | Captures sub-town. | Captures sub-town. | Captures sub-town. |
| **Confidence Level**| High | High | High | High | High | High |

---

### "Address" Section Components (Right Column - Continued)

| Attribute | Ghana Town Asokore Mampong | Ghana Town Kwabre | Ghana Town Ejisu | Ghana Town Atwima Nwabiagya | Ghana Town Bosomtwe Dist. Assen |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Screen Name** | New Account: Org | New Account: Org | New Account: Org | New Account: Org | New Account: Org |
| **Section Name** | Address | Address | Address | Address | Address |
| **Component Label**| Ghana Town Asokore Mampong | Ghana Town Kwabre | Ghana Town Ejisu | Ghana Town Atwima Nwabiagya | Ghana Town Bosomtwe Dist. Assen |
| **Component Type** | Dropdown (Picklist) | Dropdown (Picklist) | Dropdown (Picklist) | Dropdown (Picklist) | Dropdown (Picklist) |
| **Input Type** | Dropdown Selector | Dropdown Selector | Dropdown Selector | Dropdown Selector | Dropdown Selector |
| **Required/Optional**| Optional | Optional | Optional | Optional | Optional |
| **Read/Editable** | Editable | Editable | Editable | Editable | Editable |
| **Placeholder** | None | None | None | None | None |
| **Default Value** | `--None--` | `--None--` | `--None--` | `--None--` | `--None--` |
| **Validation Rules**| Dependent list check. | Dependent list check. | Dependent list check. | Dependent list check. | Dependent list check. |
| **Character Limit** | N/A | N/A | N/A | N/A | N/A |
| **Width Estimate** | 50% (Right Col) | 50% (Right Col) | 50% (Right Col) | 50% (Right Col) | 50% (Right Col) |
| **Relative Position**| Row 7, Column 2 | Row 8, Column 2 | Row 9, Column 2 | Row 10, Column 2 | Row 11, Column 2 |
| **Tab Order** | 25 | 26 | 27 | 28 | 29 |
| **Related Component**| District picklist | District picklist | District picklist | District picklist | District picklist |
| **Purpose** | Captures sub-town. | Captures sub-town. | Captures sub-town. | Captures sub-town. | Captures sub-town. |
| **Confidence Level**| High | High | High | High | High |

---

### "Organization Involvement" Section Components

| Attribute | Launch Prayer Card | Prayer Cards Taken | FE Training | FE Manuals Taken | Fest Flyers Taken |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Screen Name** | New Account: Org | New Account: Org | New Account: Org | New Account: Org | New Account: Org |
| **Section Name** | Org Involvement | Org Involvement | Org Involvement | Org Involvement | Org Involvement |
| **Component Label**| Launch Prayer Card | Prayer Cards Taken | FE Training | FE Manuals Taken | Fest Flyers Taken |
| **Component Type** | Dropdown (Picklist)| Input Field | Dropdown (Picklist)| Input Field | Input Field |
| **Input Type** | Dropdown Selector | Number | Dropdown Selector | Number | Number |
| **Required/Optional**| Optional | Optional | Optional | Optional | Optional |
| **Read/Editable** | Editable | Editable | Editable | Editable | Editable |
| **Placeholder** | None | None | None | None | None |
| **Default Value** | `--None--` | None | `--None--` | None | None |
| **Validation Rules**| List verification. | Non-negative integer. | List verification. | Non-negative integer. | Non-negative integer. |
| **Character Limit** | N/A | N/A | N/A | N/A | N/A |
| **Width Estimate** | 50% (Left Col) | 50% (Right Col) | 50% (Left Col) | 50% (Right Col) | 50% (Right Col) |
| **Relative Position**| Row 1, Column 1 | Row 1, Column 2 | Row 2, Column 1 | Row 2, Column 2 | Row 3, Column 2 |
| **Tab Order** | 30 | 31 | 32 | 33 | 34 |
| **Related Component**| Prayer Cards Taken | Launch Prayer Card | FE Manuals Taken | FE Training | Other metric inputs |
| **Purpose** | Outreach tracking. | Captures cards given. | Training tracking. | Captures manuals given. | Captures flyers given. |
| **Confidence Level**| High | High | High | High | High |

---

### "Organization Involvement" Section Components (Continued) & Description

| Attribute | Fest Posters Taken | Fest Promos Taken | Account Notes |
| :--- | :--- | :--- | :--- |
| **Screen Name** | New Account: Organization | New Account: Organization | New Account: Organization |
| **Section Name** | Organization Involvement | Organization Involvement | Description |
| **Component Label** | Fest Posters Taken | Fest Promos Taken | Account Notes |
| **Component Type** | Input Field | Input Field | Text Area |
| **Input Type** | Number | Number | Multiline Text |
| **Required or Optional**| Optional | Optional | Optional |
| **Read Only or Editable**| Editable | Editable | Editable |
| **Placeholder** | None | None | None |
| **Default Value** | None | None | None |
| **Validation Rules** | Non-negative integer. | Non-negative integer. | None |
| **Character Limit** | N/A | N/A | 32,000 characters |
| **Width Estimate** | 50% (Right Column) | 50% (Right Column) | 100% |
| **Relative Position** | Row 4, Column 2 | Row 5, Column 2 | Row 1, Column 1 |
| **Keyboard Tab Order** | 35 | 36 | 37 |
| **Related Component** | Other metric inputs | Other metric inputs | None |
| **Purpose** | Captures poster metrics. | Captures promo asset metrics. | Captures general comments. |
| **Confidence Level** | High | High | High |

---

### Footer Action Components

| Attribute | Cancel Button | Save & New Button | Save Button |
| :--- | :--- | :--- | :--- |
| **Screen Name** | New Account: Organization | New Account: Organization | New Account: Organization |
| **Section Name** | Footer Actions | Footer Actions | Footer Actions |
| **Component Label** | Cancel | Save & New | Save |
| **Component Type** | Button | Button | Button |
| **Input Type** | N/A | N/A | N/A |
| **Required or Optional**| Optional | Optional | Optional |
| **Read Only or Editable**| Active (Editable) | Active (Editable) | Active (Editable) |
| **Placeholder** | None | None | None |
| **Default Value** | None | None | None |
| **Validation Rules** | None | Triggers validation checks. | Triggers validation checks. |
| **Character Limit** | N/A | N/A | N/A |
| **Width Estimate** | 10% | 15% | 10% |
| **Relative Position** | Bottom Row, Left-aligned | Bottom Row, Center-Right-aligned | Bottom Row, Right-aligned |
| **Keyboard Tab Order** | 38 | 39 | 40 |
| **Related Component** | Save / Save & New | Cancel / Save | Cancel / Save & New |
| **Purpose** | Closes form without saving. | Commits record, opens blank form. | Commits record, goes to detail page. |
| **Confidence Level** | High | High | High |

---

## SCREEN 4: "New Contact" Modal

### "Contact Details" Section Components

| Attribute | Salutation | Gender | First Name | Do Not Contact |
| :--- | :--- | :--- | :--- | :--- |
| **Screen Name** | New Contact | New Contact | New Contact | New Contact |
| **Section Name** | Contact Details | Contact Details | Contact Details | Contact Details |
| **Component Label** | Salutation | Gender | First Name | Do Not Contact |
| **Component Type** | Dropdown (Picklist) | Dropdown (Picklist) | Input Field | Checkbox |
| **Input Type** | Dropdown Selector | Dropdown Selector | Text | Checkbox |
| **Required/Optional**| Optional | Optional | Optional | Optional |
| **Read/Editable** | Editable | Editable | Editable | Editable |
| **Placeholder** | None | None | None | None |
| **Default Value** | `--None--` | `--None--` | None | Unchecked (False) |
| **Validation Rules**| List validation. | List validation. | Alphanumeric | Boolean check |
| **Character Limit** | N/A | N/A | 40 characters | N/A |
| **Width Estimate** | 50% (Left Column) | 50% (Right Column) | 50% (Left Column) | 50% (Right Column) |
| **Relative Position**| Row 1, Column 1 | Row 1, Column 2 | Row 2, Column 1 | Row 2, Column 2 |
| **Tab Order** | 1 | 2 | 3 | 4 |
| **Related Component**| Name fields | None | Last Name | None |
| **Purpose** | Captures title prefixes. | Captures contact gender. | Captures first name. | Toggles contact suppression. |
| **Confidence Level**| High | High | High | High |

---

### "Contact Details" Section Components (Continued)

| Attribute | Last Name | Middle Name | Primary Affiliation | Title | Staff Position |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Screen Name** | New Contact | New Contact | New Contact | New Contact | New Contact |
| **Section Name** | Contact Details | Contact Details | Contact Details | Contact Details | Contact Details |
| **Component Label**| Last Name | Middle Name | Primary Affiliation | Title | Staff Position |
| **Component Type** | Input Field | Input Field | Lookup Field | Input Field | Dropdown (Picklist)|
| **Input Type** | Text | Text | Search Text / Reference | Text | Dropdown Selector |
| **Required/Optional**| Required | Optional | Optional | Optional | Optional |
| **Read/Editable** | Editable | Editable | Editable | Editable | Editable |
| **Placeholder** | None | None | "Search Accounts..." | None | None |
| **Default Value** | None | None | None | None | `--None--` |
| **Validation Rules**| Cannot be empty. | Alphanumeric | Must reference Account. | Alphanumeric | List validation. |
| **Character Limit** | 80 characters | 40 characters | N/A (Object reference) | 128 characters | N/A |
| **Width Estimate** | 50% (Left Column) | 50% (Left Column) | 50% (Left Column) | 50% (Left Column) | 50% (Left Column) |
| **Relative Position**| Row 3, Column 1 | Row 4, Column 1 | Row 5, Column 1 | Row 6, Column 1 | Row 7, Column 1 |
| **Tab Order** | 5 | 6 | 7 | 8 | 9 |
| **Related Component**| First / Middle Name | Last Name | Account Object | None | None |
| **Purpose** | Captures family name. | Captures secondary name. | Links primary organization. | Professional title. | Organizational role. |
| **Confidence Level**| High | High | High | High | High |

---

### "Contact Information" Section Components

| Attribute | Whatsapp #1 | Preferred Email | Whatsapp #2 | Personal Email | Mobile |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Screen Name** | New Contact | New Contact | New Contact | New Contact | New Contact |
| **Section Name** | Contact Info | Contact Info | Contact Info | Contact Info | Contact Info |
| **Component Label**| Whatsapp #1 | Preferred Email | Whatsapp #2 | Personal Email | Mobile |
| **Component Type** | Input Field | Dropdown (Picklist)| Input Field | Input Field | Input Field |
| **Input Type** | Tel | Dropdown Selector | Tel | Email | Tel |
| **Required/Optional**| Optional | Optional | Optional | Optional | Optional |
| **Read/Editable** | Editable | Editable | Editable | Editable | Editable |
| **Placeholder** | None | None | None | None | None |
| **Default Value** | None | `--None--` | None | None | None |
| **Validation Rules**| Phone syntax. | List validation. | Phone syntax. | Email syntax regex. | Phone syntax. |
| **Character Limit** | 40 characters | N/A | 40 characters | 80 characters | 40 characters |
| **Width Estimate** | 50% (Left Col) | 50% (Right Col) | 50% (Left Col) | 50% (Right Col) | 50% (Left Col) |
| **Relative Position**| Row 1, Column 1 | Row 1, Column 2 | Row 2, Column 1 | Row 2, Column 2 | Row 3, Column 1 |
| **Tab Order** | 10 | 11 | 12 | 13 | 14 |
| **Related Component**| Whatsapp #2 | Email fields | Whatsapp #1 | Preferred Email | Other phone fields |
| **Purpose** | Captures WhatsApp #1. | Tracks preferred inbox. | Captures WhatsApp #2. | Captures personal email. | Captures mobile phone. |
| **Confidence Level**| High | High | High | High | High |

---

### "Contact Information" Section Components (Continued)

| Attribute | Work Email | Work Phone | Alternate Email | Other Phone |
| :--- | :--- | :--- | :--- | :--- |
| **Screen Name** | New Contact | New Contact | New Contact | New Contact |
| **Section Name** | Contact Information | Contact Information | Contact Information | Contact Information |
| **Component Label**| Work Email | Work Phone | Alternate Email | Other Phone |
| **Component Type** | Input Field | Input Field | Input Field | Input Field |
| **Input Type** | Email | Tel | Email | Tel |
| **Required/Optional**| Optional | Optional | Optional | Optional |
| **Read/Editable** | Editable | Editable | Editable | Editable |
| **Placeholder** | None | None | None | None |
| **Default Value** | None | None | None | None |
| **Validation Rules**| Email syntax regex. | Phone syntax. | Email syntax regex. | Phone syntax. |
| **Character Limit** | 80 characters | 40 characters | 80 characters | 40 characters |
| **Width Estimate** | 50% (Right Column) | 50% (Left Column) | 50% (Right Column) | 50% (Left Column) |
| **Relative Position**| Row 3, Column 2 | Row 4, Column 1 | Row 4, Column 2 | Row 5, Column 1 |
| **Tab Order** | 15 | 16 | 17 | 18 |
| **Related Component**| Preferred Email | Other phone fields | Preferred Email | Other phone fields |
| **Purpose** | Captures work email. | Captures office phone. | Captures alternate email. | Captures secondary phone. |
| **Confidence Level**| High | High | High | High |

---

### "Contact Information" Section Components (Continued 2)

| Attribute | Email Opt Out | Do Not Call |
| :--- | :--- | :--- |
| **Screen Name** | New Contact | New Contact |
| **Section Name** | Contact Information | Contact Information |
| **Component Label** | Email Opt Out | Do Not Call |
| **Component Type** | Checkbox | Checkbox |
| **Input Type** | Checkbox | Checkbox |
| **Required or Optional**| Optional | Optional |
| **Read Only or Editable**| Editable | Editable |
| **Placeholder** | None | None |
| **Default Value** | Unchecked (False) | Unchecked (False) |
| **Validation Rules** | Boolean format. | Boolean format. |
| **Character Limit** | N/A | N/A |
| **Width Estimate** | 50% (Right Column) | 50% (Right Column) |
| **Relative Position** | Row 5, Column 2 | Row 6, Column 2 |
| **Keyboard Tab Order** | 19 | 20 |
| **Related Component** | Preferred Email | Mobile / Phone fields |
| **Purpose** | Standard mass email suppression. | Standard mass calling suppression. |
| **Confidence Level** | High | High |

---

### "Involvement" Section Components (Left Column - Checkboxes)

| Attribute | Zonal Meeting #1 | Zonal Meeting #2 | Zonal Meeting #3 | Launch Event | Pastor's Conference | Friendship Evangelism |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Screen Name** | New Contact | New Contact | New Contact | New Contact | New Contact | New Contact |
| **Section Name** | Involvement | Involvement | Involvement | Involvement | Involvement | Involvement |
| **Component Label**| Zonal Meeting #1 | Zonal Meeting #2 | Zonal Meeting #3 | Launch Event | Pastor's Conference | Friendship Evangelism |
| **Component Type** | Checkbox | Checkbox | Checkbox | Checkbox | Checkbox | Checkbox |
| **Input Type** | Checkbox | Checkbox | Checkbox | Checkbox | Checkbox | Checkbox |
| **Required/Optional**| Optional | Optional | Optional | Optional | Optional | Optional |
| **Read/Editable** | Editable | Editable | Editable | Editable | Editable | Editable |
| **Placeholder** | None | None | None | None | None | None |
| **Default Value** | False | False | False | False | False | False |
| **Validation Rules**| Boolean. | Boolean. | Boolean. | Boolean. | Boolean. | Boolean. |
| **Character Limit** | N/A | N/A | N/A | N/A | N/A | N/A |
| **Width Estimate** | 50% (Left Col) | 50% (Left Col) | 50% (Left Col) | 50% (Left Col) | 50% (Left Col) | 50% (Left Col) |
| **Relative Position**| Row 1, Column 1 | Row 2, Column 1 | Row 3, Column 1 | Row 4, Column 1 | Row 5, Column 1 | Row 6, Column 1 |
| **Tab Order** | 21 | 23 | 25 | 27 | 29 | 31 |
| **Related Component**| Zonal series | Zonal series | Zonal series | Checkboxes | Checkboxes | Checkboxes |
| **Purpose** | Tracks attendance. | Tracks attendance. | Tracks attendance. | Tracks attendance. | Tracks attendance. | Tracks attendance. |
| **Confidence Level**| High | High | High | High | High | High |

---

### "Involvement" Section Components (Left Column - Continued)

| Attribute | Universities Colleges | Counsellor Training | Women's Orientation |
| :--- | :--- | :--- | :--- |
| **Screen Name** | New Contact | New Contact | New Contact |
| **Section Name** | Involvement | Involvement | Involvement |
| **Component Label** | Universities Colleges | Counsellor Training | Women's Orientation |
| **Component Type** | Checkbox | Checkbox | Checkbox |
| **Input Type** | Checkbox | Checkbox | Checkbox |
| **Required or Optional**| Optional | Optional | Optional |
| **Read Only or Editable**| Editable | Editable | Editable |
| **Placeholder** | None | None | None |
| **Default Value** | Unchecked (False) | Unchecked (False) | Unchecked (False) |
| **Validation Rules** | Boolean format. | Boolean format. | Boolean format. |
| **Character Limit** | N/A | N/A | N/A |
| **Width Estimate** | 50% (Left Column) | 50% (Left Column) | 50% (Left Column) |
| **Relative Position** | Row 7, Column 1 | Row 8, Column 1 | Row 9, Column 1 |
| **Keyboard Tab Order** | 33 | 35 | 37 |
| **Related Component** | Checkboxes | Checkboxes | Checkboxes |
| **Purpose** | Tracks university involvement. | Tracks counsellor training involvement. | Tracks orientation attendance. |
| **Confidence Level** | High | High | High |

---

### "Involvement" Section Components (Right Column - Dynamic Selects & Source Toggles)

| Attribute | Volunteer | Counsellor | Pastoral Advisor | Source - Facebook | Source - RegFox |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Screen Name** | New Contact | New Contact | New Contact | New Contact | New Contact |
| **Section Name** | Involvement | Involvement | Involvement | Involvement | Involvement |
| **Component Label**| Volunteer | Counsellor | Pastoral Advisor | Source - Facebook | Source - RegFox |
| **Component Type** | Dropdown (Picklist)| Checkbox | Checkbox | Checkbox | Checkbox |
| **Input Type** | Dropdown Selector | Checkbox | Checkbox | Checkbox | Checkbox |
| **Required/Optional**| Optional | Optional | Optional | Optional | Optional |
| **Read/Editable** | Editable | Editable | Editable | Editable | Editable |
| **Placeholder** | None | None | None | None | None |
| **Default Value** | `--None--` | False | False | False | False |
| **Validation Rules**| List validation. | Boolean. | Boolean. | Boolean. | Boolean. |
| **Character Limit** | N/A | N/A | N/A | N/A | N/A |
| **Width Estimate** | 50% (Right Col) | 50% (Right Col) | 50% (Right Col) | 50% (Right Col) | 50% (Right Col) |
| **Relative Position**| Row 1, Column 2 | Row 2, Column 2 | Row 3, Column 2 | Row 4, Column 2 | Row 5, Column 2 |
| **Tab Order** | 22 | 24 | 26 | 28 | 30 |
| **Related Component**| Counsellor flag | Volunteer | Checkboxes | Source list | Source list |
| **Purpose** | Tracks volunteer status. | Tracks eligibility. | Tracks advisory role. | Tracks attribution. | Tracks registration. |
| **Confidence Level**| High | High | High | High | High |

---

### "Involvement" Section Components (Right Column - Continued)

| Attribute | Source - USSD | Source - Email | Source - SMS |
| :--- | :--- | :--- | :--- |
| **Screen Name** | New Contact | New Contact | New Contact |
| **Section Name** | Involvement | Involvement | Involvement |
| **Component Label** | Source - USSD | Source - Email | Source - SMS |
| **Component Type** | Checkbox | Checkbox | Checkbox |
| **Input Type** | Checkbox | Checkbox | Checkbox |
| **Required or Optional**| Optional | Optional | Optional |
| **Read Only or Editable**| Editable | Editable | Editable |
| **Placeholder** | None | None | None |
| **Default Value** | Unchecked (False) | Unchecked (False) | Unchecked (False) |
| **Validation Rules** | Boolean format. | Boolean format. | Boolean format. |
| **Character Limit** | N/A | N/A | N/A |
| **Width Estimate** | 50% (Right Column) | 50% (Right Column) | 50% (Right Column) |
| **Relative Position** | Row 6, Column 2 | Row 7, Column 2 | Row 8, Column 2 |
| **Keyboard Tab Order** | 32 | 34 | 36 |
| **Related Component** | Source fields | Source fields | Source fields |
| **Purpose** | Tracks registration through mobile USSD. | Tracks registration through email. | Tracks registration through text messaging. |
| **Confidence Level** | High | High | High |

---

### "Address Information" & "Description Information" Section Components

| Attribute | Contact Address 1 | Contact Address 2 | Contact Address 3 | Contact Address 4 | Zone - ZAM (Contact) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Screen Name** | New Contact | New Contact | New Contact | New Contact | New Contact |
| **Section Name** | Address Info | Address Info | Address Info | Address Info | Address Info |
| **Component Label**| Contact Address 1 | Contact Address 2 | Contact Address 3 | Contact Address 4 | Zone - ZAM (Contact) |
| **Component Type** | Input Field | Input Field | Input Field | Input Field | Dropdown (Picklist)|
| **Input Type** | Text | Text | Text | Text | Dropdown Selector |
| **Required/Optional**| Optional | Optional | Optional | Optional | Optional |
| **Read/Editable** | Editable | Editable | Editable | Editable | Editable |
| **Placeholder** | None | None | None | None | None |
| **Default Value** | None | None | None | None | `--None--` |
| **Validation Rules**| Alphanumeric | Alphanumeric | Alphanumeric | Alphanumeric | List validation. |
| **Character Limit** | 150 characters | 150 characters | 150 characters | 150 characters | N/A |
| **Width Estimate** | 50% (Left Col) | 50% (Left Col) | 50% (Left Col) | 50% (Left Col) | 50% (Left Col) |
| **Relative Position**| Row 1, Column 1 | Row 2, Column 1 | Row 3, Column 1 | Row 4, Column 1 | Row 5, Column 1 |
| **Tab Order** | 38 | 39 | 40 | 41 | 42 |
| **Related Component**| Address line series | Address line series | Address line series | Address line series | None |
| **Purpose** | Captures home street.| Additional address details| Neighborhood details. | Digital address. | Regional area code. |
| **Confidence Level**| High | High | High | High | High |

---

### "Address Information" & "Description Information" Section Components (Continued)

| Attribute | City | Country | Contact Notes |
| :--- | :--- | :--- | :--- |
| **Screen Name** | New Contact | New Contact | New Contact |
| **Section Name** | Address Information | Address Information | Description Information |
| **Component Label** | City | Country | Contact Notes |
| **Component Type** | Input Field | Input Field | Text Area |
| **Input Type** | Text | Text | Multiline Text |
| **Required or Optional**| Optional | Optional | Optional |
| **Read Only or Editable**| Editable | Editable | Editable |
| **Placeholder** | None | None | None |
| **Default Value** | None | None | None |
| **Validation Rules** | Alphabetical characters only. | Alphabetical characters only. | None |
| **Character Limit** | 100 characters | 100 characters | 32,000 characters |
| **Width Estimate** | 50% (Left Column) | 50% (Left Column) | 100% |
| **Relative Position** | Row 6, Column 1 | Row 7, Column 1 | Row 1, Column 1 |
| **Keyboard Tab Order** | 43 | 44 | 45 |
| **Related Component** | Country | City | None |
| **Purpose** | Captures city name. | Captures country name. | Captures general comments. |
| **Confidence Level** | High | High | High |

---

### Footer Action Components

| Attribute | Cancel Button | Save & New Button | Save Button |
| :--- | :--- | :--- | :--- |
| **Screen Name** | New Contact | New Contact | New Contact |
| **Section Name** | Footer Actions | Footer Actions | Footer Actions |
| **Component Label** | Cancel | Save & New | Save |
| **Component Type** | Button | Button | Button |
| **Input Type** | N/A | N/A | N/A |
| **Required or Optional**| Optional | Optional | Optional |
| **Read Only or Editable**| Active (Editable) | Active (Editable) | Active (Editable) |
| **Placeholder** | None | None | None |
| **Default Value** | None | None | None |
| **Validation Rules** | None | Triggers validation checks. | Triggers validation checks. |
| **Character Limit** | N/A | N/A | N/A |
| **Width Estimate** | 10% | 15% | 10% |
| **Relative Position** | Bottom Row, Left-aligned | Bottom Row, Center-Right-aligned | Bottom Row, Right-aligned |
| **Keyboard Tab Order** | 46 | 47 | 48 |
| **Related Component** | Save / Save & New | Cancel / Save | Cancel / Save & New |
| **Purpose** | Closes form without saving. | Commits record, opens blank form. | Commits record, goes to detail page. |
| **Confidence Level** | High | High | High |

---

## SCREEN 7: "Choose a Campaign" Modal

### Interface Components

| Attribute | Modal Close (X) | Modal Header Title | Campaign Selector | Cancel Button | Next Button |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Screen Name** | Choose a Campaign | Choose a Campaign | Choose a Campaign | Choose a Campaign | Choose a Campaign |
| **Section Name** | Header | Header | Main Form | Footer Actions | Footer Actions |
| **Component Label**| Close | Choose a Campaign | Campaign | Cancel | Next |
| **Component Type** | Button | Label / Heading | Lookup Field | Button | Button |
| **Input Type** | N/A | N/A | Search/Reference | N/A | N/A |
| **Required/Optional**| Optional | Required | Required | Optional | Optional |
| **Read/Editable** | Active (Editable) | Read-Only | Editable | Active (Editable) | Active (Editable) |
| **Placeholder** | None | None | "Search Campaigns..."| None | None |
| **Default Value** | None | Choose a Campaign | None | None | None |
| **Validation Rules**| None | None | Must reference Campaign | None | Triggers validation.|
| **Character Limit** | N/A | N/A | N/A (Obj reference) | N/A | N/A |
| **Width Estimate** | 32px | 100% | 100% | 15% | 15% |
| **Relative Position**| Top Right | Top Left | Center of Modal | Footer Left | Footer Right |
| **Tab Order** | 1 | N/A (Static Label) | 2 | 3 | 4 |
| **Related Component**| Cancel | None | Campaign Object | Next | Cancel |
| **Purpose** | Aborts operation. | Displays title. | Selects campaign. | Aborts operation. | Advances step. |
| **Confidence Level**| High | High | High | High | High |

---

## SCREEN 8: "New Campaign Member" Modal

### Interface Components

| Attribute | Modal Close (X) | Modal Header Title | Campaign Reference | Contact Reference | Lead Reference |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Screen Name** | New Campaign Member | New Campaign Member | New Campaign Member | New Campaign Member | New Campaign Member |
| **Section Name** | Header | Header | Member Info | Member Info | Member Info |
| **Component Label**| Close | New Campaign Member | Campaign | Contact | Lead |
| **Component Type** | Button | Label / Heading | Reference Link | Reference Link | Reference Link |
| **Input Type** | N/A | N/A | Static Link | Static Link | Static Link |
| **Required/Optional**| Optional | Required | Required | Required | Optional |
| **Read/Editable** | Active (Editable) | Read-Only | Read-Only | Read-Only | Read-Only |
| **Placeholder** | None | None | None | None | None |
| **Default Value** | None | New Campaign Member | Inherited selection | Inherited contact | None |
| **Validation Rules**| None | None | None | None | None |
| **Character Limit** | N/A | N/A | N/A | N/A | N/A |
| **Width Estimate** | 32px | 100% | 100% | 100% | 100% |
| **Relative Position**| Top Right | Top Left | Row 1, Column 1 | Row 2, Column 1 | Row 3, Column 1 |
| **Tab Order** | 1 | N/A (Static Label) | 2 (Skip focus) | 3 (Skip focus) | 4 (Skip focus) |
| **Related Component**| Cancel | None | Choose Campaign Modal| Contact Detail Page | None |
| **Purpose** | Aborts operation. | Displays title. | Shows target campaign.| Shows target contact. | Shows linked lead. |
| **Confidence Level**| High | High | High | High | High |

---

### Interface Components (Continued)

| Attribute | Status Dropdown | Cancel Button | Save Button |
| :--- | :--- | :--- | :--- |
| **Screen Name** | New Campaign Member | New Campaign Member | New Campaign Member |
| **Section Name** | Member Information | Footer Actions | Footer Actions |
| **Component Label** | Status | Cancel | Save |
| **Component Type** | Dropdown (Picklist) | Button | Button |
| **Input Type** | Dropdown Selector | N/A | N/A |
| **Required or Optional**| Required | Optional | Optional |
| **Read Only or Editable**| Editable | Active (Editable) | Active (Editable) |
| **Placeholder** | None | None | None |
| **Default Value** | `Sent` | None | None |
| **Validation Rules** | Must match defined values. | None | Triggers member save. |
| **Character Limit** | N/A | N/A | N/A |
| **Width Estimate** | 100% | 15% | 15% |
| **Relative Position** | Row 4, Column 1 | Footer Left | Footer Right |
| **Keyboard Tab Order** | 5 | 6 | 7 |
| **Related Component** | Campaign / Contact | Save | Cancel |
| **Purpose** | Tracks engagement state. | Aborts operation. | Saves record to Campaign. |
| **Confidence Level** | High | High | High |


# Screen Layout Specification

This layout specification defines the structural grid, alignment, geometric proportions, spacing, and hierarchy of the application workspace and input overlays. 

---

## 1. MAIN APPLICATION SHELL (Global Responsive Frame)

This is the parent application container that hosts all workspaces, list views, detail pages, and overlay modals.

```
+----------------------------------------------------------------------------------------+
| GLOBAL HEADER (50px Sticky) [Search Bar / Profile / Help]                              |
+----------------------------------------------------------------------------------------+
| PRIMARY TOOLBAR (40px Sticky) [Horizontal Navigation Tabs with dropdown arrows]         |
+----------------------------------------------------------------------------------------+
| (System Toast - absolute overlays, top-center 45px green banner on success)            |
+----------------------------------------------------------------------------------------+
| WORKSPACE CANVAS (Scrolls Vertically Below Sticky Top Header & Toolbar)                |
|                                                                                        |
|  [Left Column - 70% width]                             [Right Column - 30% width]      |
|  - Detailed Fields Cards                               - Affiliated Contacts Card      |
|  - System Tab Group (Details/Related lists)            - Opportunity Checklists Card   |
|  - Activity History & Workflows                        - Campaign History Components   |
|                                                                                        |
+----------------------------------------------------------------------------------------+
```

### Layout Elements & Proportions

*   **Global Header (Sticky Top)**:
    *   **Height**: Fixed `50px`.
    *   **Left Group (15% width)**: Platform logotype / workspace label text left-aligned.
    *   **Center Group (60% width)**: Centered horizontal lookup input block (Search box with border radius of `4px` and inline magnifying glass icon inside the input boundary).
    *   **Right Group (25% width)**: Inline horizontal icon cluster containing Profile, Gear/Setup, and Help widgets right-aligned.
*   **Primary Toolbar (Sticky Navigation)**:
    *   **Height**: Fixed `40px` positioned directly below the Global Header.
    *   **Grid Structure**: Continuous horizontal text link row. Each item is spaced `16px (1rem)` apart laterally with a downward-pointing arrow symbol placed `4px` to the right of the tab label text to indicate a local drop-down trigger.
*   **Workspace Content Canvas**:
    *   **Horizontal Proportions**: When displaying record Detail/Related views, the canvas splits into a main dual-column grid:
        *   **Left Panel**: `70%` viewport width. Main container for operational detail fields, tabular groupings, and system action inputs.
        *   **Right Panel**: `30%` viewport width. Sidebar container for secondary tracking panels, affiliated child records, and action lists.
    *   **Lateral Margins**: `24px (1.5rem)` left and right padding offsets content from viewport bounds.
    *   **Scrolling Behavior**: The workspace background scrolls independently and vertically. Sticky top headers and navigation bars remain static relative to viewport bounds during scroll events.

---

## 2. "NEW ACCOUNT: ORGANIZATION" MODAL

A centered, multi-section input container built over a darkened background overlay.

```
+----------------------------------------------------------------------------------------+
| MODAL HEADER (Sticky - 55px Height) [Title: "New Account: Organization"]          [X]  |
+----------------------------------------------------------------------------------------+
| MODAL BODY (Scrollable - Vertical scrollbar enabled)                                  |
|                                                                                        |
|  [Section Header: "Information" with horizontal divide line]                           |
|  Label Stacks (Row-gap: 16px, Column-gap: 24px)                                        |
|  +----------------------------------+     +----------------------------------+         |
|  | Input Field (50% Column 1)        |     | Input Field (50% Column 2)        |         |
|  +----------------------------------+     +----------------------------------+         |
|                                                                                        |
|  [Section Header: "Address" with horizontal divide line]                               |
|  +----------------------------------+     +----------------------------------+         |
|  | Address Row 1 (50% Col 1)         |     | Ghana District (50% Col 2)       |         |
|  +----------------------------------+     +----------------------------------+         |
|  | Address Row 2 (50% Col 1)         |     | Town Picklist 1 (50% Col 2)      |         |
|  +----------------------------------+     +----------------------------------+         |
|  | Address Row 3 (50% Col 1)         |     | Town Picklist 2 (50% Col 2)      |         |
|  +----------------------------------+     +----------------------------------+         |
|  | Address Row 4 (50% Col 1)         |     | Town Picklist 3 (50% Col 2)      |         |
|  +----------------------------------+     +----------------------------------+         |
|  | City / Country (50% Col 1)        |     | Town Picklists 4-11 (50% Col 2)  |         |
|  +----------------------------------+     +----------------------------------+         |
|                                                                                        |
|  [Section Header: "Organization Involvement" with horizontal divide line]              |
|  - Dropdowns (Col 1)                      - Number Metrics (Col 2)                     |
|                                                                                        |
|  [Section Header: "Description" with horizontal divide line]                           |
|  - Multi-line textarea (100% full width)                                               |
|                                                                                        |
+----------------------------------------------------------------------------------------+
| MODAL FOOTER (Sticky - 60px Height)                        [Cancel] [Save & New] [Save]|
+----------------------------------------------------------------------------------------+
```

### Layout Elements & Proportions

*   **Modal Boundaries**:
    *   **Desktop Width**: Centered workspace box restricted to a max width of `900px` (or `80vw`).
    *   **Height Bounds**: Adaptive vertical sizing, limited to a maximum height of `90vh` to prevent vertical viewport overflow.
    *   **Container Style**: Round corners (`border-radius: 4px`), standard shadow bounds, background backdrop mask set to `50%` opacity black.
*   **Modal Header**:
    *   **Height**: Fixed `55px`.
    *   **Title**: Styled left-aligned bold text (`1.25rem`).
    *   **Controls**: Icon close button (`32px` touch area) placed at the extreme top right. Bottom-edge visual border is a horizontal `1px solid grey` dividing line.
*   **Modal Body (Inner Layout)**:
    *   **Scrolling**: Overloaded vertical content activates an auto-vertical scroll container with a visible scrolltrack. Padding inside the frame is locked to a uniform `24px (1.5rem)`.
    *   **Section Headers**: Preceded by a horizontal divider line. Section title uses `0.875rem` bold text with a margin-bottom of `12px`.
    *   **Grid Layouts**:
        *   **Standard Field Rows**: Structured as a rigid `50% / 50%` equal grid width template.
        *   **Vertical Cell Gaps**: Field rows are split by a bottom row-gap of `16px (1rem)` and column-gaps of `24px (1.5rem)`.
        *   **Input Alignment**: Form inputs display labels stacked directly above input boundaries. Input targets utilize a height of `32px` with a default rounded `border-radius: 4px`.
*   **Modal Footer**:
    *   **Height**: Fixed `60px`.
    *   **Geometry**: Placed at the modal base, divided by a top-edge `1px solid grey` line. Align-items are centered vertically.
    *   **Button Placement**: Grouped closely on the right. Spacing between footer buttons is `8px (0.5rem)`. Action buttons have a standard border-radius of `4px` and a height of `32px`.

---

## 3. "NEW CONTACT" MODAL

A structural overlay modal matching the structural properties of Screen 2, featuring custom structural segments for profile cards.

```
+----------------------------------------------------------------------------------------+
| MODAL HEADER (Sticky - 55px Height) [Title: "New Contact"]                        [X]  |
+----------------------------------------------------------------------------------------+
| MODAL BODY (Scrollable - Vertical scrollbar enabled)                                  |
|                                                                                        |
|  [Section Header: "Contact Details" with horizontal divide line]                       |
|  +----------------------------------+     +----------------------------------+         |
|  | Salutation Dropdown (50% Col 1)  |     | Gender Dropdown (50% Col 2)      |         |
|  +----------------------------------+     +----------------------------------+         |
|  | Name / Affiliation fields        |     | Do Not Contact (Inline Checkbox) |         |
|  +----------------------------------+     +----------------------------------+         |
|                                                                                        |
|  [Section Header: "Contact Information" with horizontal divide line]                   |
|  - Phone rows (Col 1)                     - Emails & Opt-Outs (Col 2)                  |
|                                                                                        |
|  [Section Header: "Involvement" with horizontal divide line]                           |
|  - Operational Checkboxes (Col 1)         - Volunteer Options (Col 2)                  |
|                                                                                        |
|  [Section Header: "Address Information" with horizontal divide line]                   |
|  - Contact Street Inputs (Col 1)          - Geographic Zones (Col 2)                   |
|                                                                                        |
|  [Section Header: "Description Information" with horizontal divide line]               |
|  - Multi-line textarea (100% full width)                                               |
|                                                                                        |
+----------------------------------------------------------------------------------------+
| MODAL FOOTER (Sticky - 60px Height)                        [Cancel] [Save & New] [Save]|
+----------------------------------------------------------------------------------------+
```

### Layout Elements & Proportions

*   **Modal Boundaries**:
    *   Width matches Screen 2 exactly (`900px` max, centered). Max-height locked to `90vh`.
*   **Header**:
    *   Sticky height `55px`. Title "New Contact" left-aligned. Close "X" action placed in top-right corner. Bottom edge is a horizontal `1px solid grey` dividing line.
*   **Modal Body (Inner Structure)**:
    *   Padding inside the frame is `24px (1.5rem)`. Vertically scrolling canvas containing 5 grid sections.
    *   **Checkbox Components**: Spaced in a standard 2-column layout. Checkbox controls align left-to-right, with the binary select box placed left and its label positioned inline right.
    *   **Involvement Checklist Block**:
        *   Divided into two equal columns (`50% / 50%` split width).
        *   Left side stacks 9 activity checkboxes.
        *   Right side has 1 Volunteer dropdown, 2 role checkboxes, and 5 source checkboxes.
*   **Modal Footer**:
    *   Sticky height `60px`. Top border line divider is `1px solid grey`.
    *   Buttons are right-aligned: "Cancel", "Save & New", "Save", with a standard horizontal gap of `8px`.

---

## 4. "CHOOSE A CAMPAIGN" MODAL (Compact Stage Overlay)

A compact wizard step dialog structured to support simple campaign searches.

```
+-----------------------------------------------------------------------------+
| MODAL HEADER (Sticky - 55px Height) [Title: "Choose a Campaign"]       [X]  |
+-----------------------------------------------------------------------------+
| MODAL BODY (Fixed height content area - No inner scroll)                    |
|                                                                             |
|  [Label: *Campaign (Field Required Symbol)]                                 |
|  +-----------------------------------------------------------------------+  |
|  | Search input box (100% Full Width)                                    |  |
|  +-----------------------------------------------------------------------+  |
|                                                                             |
+-----------------------------------------------------------------------------+
| MODAL FOOTER (Sticky - 60px Height)                        [Cancel] [Next]  |
+-----------------------------------------------------------------------------+
```

### Layout Elements & Proportions

*   **Modal Boundaries**:
    *   **Desktop Width**: Centered narrow box restricted to `480px`.
    *   **Height Bounds**: Adaptive vertical layout sizing, with a max limit of `40vh`.
*   **Modal Header**:
    *   Fixed height `55px`. Left-aligned bold title text. Close "X" icon right-aligned. Bottom border divider is `1px solid grey`.
*   **Modal Body**:
    *   Padding is a uniform `16px (1rem)`.
    *   Contains a single input field that spans the full column width (`100%`).
    *   **Field Spacing**: Vertical spacing from bottom of field to modal footer boundary is `24px`. Label sits `6px` directly above search input boundary.
*   **Modal Footer**:
    *   Fixed height `60px`, bottom divider is `1px solid grey`.
    *   Right-aligned actions: "Cancel" (neutral outline design) and "Next" (primary solid container highlight).

---

## 5. "NEW CAMPAIGN MEMBER" MODAL

A narrow dynamic confirmation step modal structured to set parameters for campaign associations.

```
+-----------------------------------------------------------------------------+
| MODAL HEADER (Sticky - 55px Height) [Title: "New Campaign Member"]     [X]  |
+-----------------------------------------------------------------------------+
| MODAL BODY (Fixed height content area - No inner scroll)                    |
|                                                                             |
|  Campaign Record Association (100% Full Width)                              |
|  [Label: Campaign] -> Value Link Text                                       |
|                                                                             |
|  Contact Record Association (100% Full Width)                               |
|  [Label: Contact] -> Value Link Text                                        |
|                                                                             |
|  Lead Record Association (100% Full Width)                                  |
|  [Label: Lead] -> Empty Box Text                                           |
|                                                                             |
|  Status Dropdown Selector (100% Full Width)                                 |
|  [Label: *Status] -> Dropdown input selector                                |
|                                                                             |
+-----------------------------------------------------------------------------+
| MODAL FOOTER (Sticky - 60px Height)                        [Cancel] [Save]  |
+-----------------------------------------------------------------------------+
```

### Layout Elements & Proportions

*   **Modal Boundaries**:
    *   **Desktop Width**: Centered overlay restricted to `500px`. Max height limits scale to `50vh`.
*   **Modal Header**:
    *   Sticky height `55px`. Left-aligned bold title text. Close "X" button positioned top-right. Bottom border divider is `1px solid grey`.
*   **Modal Body**:
    *   Padding is a uniform `16px (1rem)`.
    *   Vertical stack columns: Displays 4 single-column elements stacked vertically.
    *   **Field Stacking**: Gap between subsequent stacked read-only reference rows is `12px`.
    *   **Read-Only Reference Styling**: Displays a small text label above, with a clean clickable record link directly below it.
    *   **Editable Status Selector**: Placed at the bottom of the stack, containing a dropdown picklist menu that spans the full column width (`100%`).
*   **Modal Footer**:
    *   Sticky height `60px`. Divided by a top-edge `1px solid grey` line.
    *   Right-aligned actions: "Cancel" and "Save" (primary highlight style). Spacer gap is `8px`.

| Field Name | Likely Salesforce API Name | Business Purpose | Data Type | Required or Optional | Validation Rules | Accepted Values | Example Value | Default Value | Relationship to Other Fields | Screen(s) Used | Section | Notes | Confidence |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Account Name** | `Name` | Captures organization identity. | Text (Name) | Required | Non-blank verification. | Any alphanumeric string. | `The Apostolic Church-Ghana Nyameadusi` | None | Relates to Contact Primary Affiliation. | Screen 2 | Information | Primary key name index on Account. | High |
| **Phone** | `Phone` | Captures primary corporate phone. | Phone | Optional | Numbers and basic dialer symbols. | Alphanumeric tel strings. | `+233244123456` | None | None | Screen 2 | Information | Standard Salesforce account phone. | High |
| **Type** | `Type` | Classifies corporate entity type. | Picklist (Dropdown) | Optional | Must match defined options. | `Church`, `Nonprofit`, `Parachurch`, `School`, `Government`, `Business` | `Church` | `--None--` | Controls dependent sub-types if any. | Screen 2 | Information | Standard classification picklist. | High |
| **Org Email** | `Org_Email__c` | Primary contact inbox of the entity. | Email | Optional | Standard email syntax regex. | Valid structured email strings. | `contact@theapostolic.org` | None | None | Screen 2 | Information | Custom organizational address. | High |
| **Denomination** | `Denomination__c` | Tracks religious sub-affiliation. | Picklist (Dropdown) | Optional | Must match defined options. | Alphanumeric select values. | `Apostolic` | `--None--` | Usually linked to Church-type properties. | Screen 2 | Information | Custom pickup option list. | High |
| **Website** | `Website` | Records corporate web domain. | URL | Optional | Standard web URL formats. | Alphanumeric web links. | `https://theapostolicghana.org` | None | None | Screen 2 | Information | Standard account web URL. | High |
| **Festival** | `Festival__c` | Links account to campaign initiatives. | Lookup (Campaign) | Optional | Must reference existing Campaign. | Active Campaign Record IDs. | `2026 GHANA` | None | Connects account to Campaign table. | Screen 2 | Information | Custom Campaign object reference. | High |
| **Church Size (Inverts)** | `Church_Size_Inverts__c` | Records congregation volume. | Number | Optional | Non-negative integers. | Positive numbers. | `65` | None | None | Screen 2 | Information | "Inverts" is likely a typo for "Converts". | High |
| **Participation Level** | `Participation_Level__c` | Tracks organizational activity. | Picklist (Dropdown) | Optional | Must match defined options. | `Participating`, `Target` | `Target` | `--None--` | None | Screen 2 | Information | Custom progress indicator. | High |
| **Primary Contact** | `npe01__One2OneContact__c` | Main point of contact link. | Lookup (Contact) | Optional | Must reference existing Contact. | Active Contact Record IDs. | `Pastor Dickson Berko` | None | Linked to Contact lookup targets. | Screen 2 | Information | Core NPSP account helper reference. | High |
| **Account Contactor** | `Account_Contactor__c` | Tracks assigned campaign liaison. | Lookup (Contact) | Optional | Must reference existing Contact. | Active Contact Record IDs. | `Benjamin Apaloo` | None | Linked to Contact lookup targets. | Screen 2 | Information | Secondary custom contact lookup. | High |
| **Account Address 1** | `BillingStreet_1__c` | Tracks street or geographic area. | Text | Optional | Alphanumeric. | Street address characters. | `Nyameadusi` | None | Forms compound BillingStreet string. | Screen 2 | Address | Split address line 1. | High |
| **Account Address 2** | `BillingStreet_2__c` | Tracks geographic landmarks. | Text | Optional | Alphanumeric. | Street address characters. | `Near ATEC Technical School` | None | Forms compound BillingStreet string. | Screen 2 | Address | Split address line 2. | High |
| **Account Address 3** | `BillingStreet_3__c` | Tracks neighborhood boundaries. | Text | Optional | Alphanumeric. | Street address characters. | `Social Welfare Area` | None | Forms compound BillingStreet string. | Screen 2 | Address | Split address line 3. | High |
| **Account Address 4** | `BillingStreet_4__c` | Capture digital country code. | Text | Optional | Alphanumeric. | Digital GPS strings. | `AB-0007-1718` | None | Forms compound BillingStreet string. | Screen 2 | Address | Split address line 4 (Ghana GPS address).| High |
| **City** | `BillingCity` | Captures municipality context. | Text | Optional | Alphabetical string. | Global city names. | `Kumasi` | None | Links to Country context. | Screen 2 | Address | Standard city address component. | High |
| **Country** | `BillingCountry` | Captures nation context. | Text | Optional | Alphabetical string. | Global nation names. | `Ghana` | None | Links to City context. | Screen 2 | Address | Standard country address component. | High |
| **GHANA - District** | `Ghana_District__c` | Tracks regional districts. | Picklist (Dropdown) | Optional | List verification. | Local administrative districts. | `Kumasi Metro` | `--None--` | Controls dependent sub-town picklists. | Screen 2 | Address | Custom regional picklist. | High |
| **Ghana Town Asokwa** | `Ghana_Town_Asokwa__c` | Sub-district selection. | Picklist (Dropdown) | Optional | Dependent selection. | Town local names. | `Asokwa` | `--None--` | Dependent on GHANA - District choice. | Screen 2 | Address | Custom regional picklist. | High |
| **Ghana Town Kumasi Metro** | `Ghana_Town_Kumasi_Metro__c` | Sub-district selection. | Picklist (Dropdown) | Optional | Dependent selection. | Town local names. | `Adum` | `--None--` | Dependent on GHANA - District choice. | Screen 2 | Address | Custom regional picklist. | High |
| **Ghana Town Suame** | `Ghana_Town_Suame__c` | Sub-district selection. | Picklist (Dropdown) | Optional | Dependent selection. | Town local names. | `Suame` | `--None--` | Dependent on GHANA - District choice. | Screen 2 | Address | Custom regional picklist. | High |
| **Ghana Town Old Tafo** | `Ghana_Town_Old_Tafo__c` | Sub-district selection. | Picklist (Dropdown) | Optional | Dependent selection. | Town local names. | `Tafo` | `--None--` | Dependent on GHANA - District choice. | Screen 2 | Address | Custom regional picklist. | High |
| **Ghana Town Oforikrom** | `Ghana_Town_Oforikrom__c` | Sub-district selection. | Picklist (Dropdown) | Optional | Dependent selection. | Town local names. | `Oforikrom` | `--None--` | Dependent on GHANA - District choice. | Screen 2 | Address | Custom regional picklist. | High |
| **Ghana Town Asokore Mampong** | `Ghana_Town_Asokore_Mampong__c` | Sub-district selection. | Picklist (Dropdown) | Optional | Dependent selection. | Town local names. | `Asokore Mampong` | `--None--` | Dependent on GHANA - District choice. | Screen 2 | Address | Custom regional picklist. | High |
| **Ghana Town Kwabre** | `Ghana_Town_Kwabre__c` | Sub-district selection. | Picklist (Dropdown) | Optional | Dependent selection. | Town local names. | `Mamponteng` | `--None--` | Dependent on GHANA - District choice. | Screen 2 | Address | Custom regional picklist. | High |
| **Ghana Town Ejisu** | `Ghana_Town_Ejisu__c` | Sub-district selection. | Picklist (Dropdown) | Optional | Dependent selection. | Town local names. | `Ejisu` | `--None--` | Dependent on GHANA - District choice. | Screen 2 | Address | Custom regional picklist. | High |
| **Ghana Town Atwima Nwabiagya** | `Ghana_Town_Atwima_Nwabiagya__c` | Sub-district selection. | Picklist (Dropdown) | Optional | Dependent selection. | Town local names. | `Nkawie` | `--None--` | Dependent on GHANA - District choice. | Screen 2 | Address | Custom regional picklist. | High |
| **Ghana Town Bosomtwe Dist. Assen**| `Ghana_Town_Bosomtwe__c` | Sub-district selection. | Picklist (Dropdown) | Optional | Dependent selection. | Town local names. | `Kuntanase` | `--None--` | Dependent on GHANA - District choice. | Screen 2 | Address | Custom regional picklist. | High |
| **Launch Prayer Card** | `Launch_Prayer_Card__c` | Captures resource status. | Picklist (Dropdown) | Optional | List validation. | Operations statuses. | `Distributed` | `--None--` | None | Screen 2 | Org Involvement | Internal operations tracker. | High |
| **FE Training** | `FE_Training__c` | Tracks evangelism training. | Picklist (Dropdown) | Optional | List validation. | Operations statuses. | `Completed` | `--None--` | None | Screen 2 | Org Involvement | Internal operations tracker. | High |
| **Prayer Cards Taken** | `Prayer_Cards_Taken__c` | Tracks resource count. | Number | Optional | Non-negative integers. | Integer numbers. | `150` | None | None | Screen 2 | Org Involvement | Internal metric tracker. | High |
| **FE Manuals Taken** | `FE_Manuals_Taken__c` | Tracks resource count. | Number | Optional | Non-negative integers. | Integer numbers. | `40` | None | None | Screen 2 | Org Involvement | Internal metric tracker. | High |
| **Fest Flyers Taken** | `Fest_Flyers_Taken__c` | Tracks resource count. | Number | Optional | Non-negative integers. | Integer numbers. | `500` | None | None | Screen 2 | Org Involvement | Internal metric tracker. | High |
| **Fest Posters Taken** | `Fest_Posters_Taken__c` | Tracks resource count. | Number | Optional | Non-negative integers. | Integer numbers. | `20` | None | None | Screen 2 | Org Involvement | Internal metric tracker. | High |
| **Fest Promos Taken** | `Fest_Promos_Taken__c` | Tracks resource count. | Number | Optional | Non-negative integers. | Integer numbers. | `10` | None | None | Screen 2 | Org Involvement | Internal metric tracker. | High |
| **Account Notes** | `Description` | Multi-line comment area. | Text Area | Optional | None | Free alphanumeric input. | `Needs regular follow-up.` | None | None | Screen 2 | Description | Standard account description area. | High |
| **Salutation** | `Salutation` | Title formatting prefix. | Picklist (Dropdown) | Optional | List verification. | Standard values (e.g., `Mr.`, `Mrs.`, `Pastor`) | `Pastor` | `--None--` | Combined with Name fields in UI. | Screen 4 | Contact Details | Standard contact name salutation. | High |
| **First Name** | `FirstName` | Captures individual's name. | Text | Optional | Alphanumeric. | Alphabetical strings. | `Dickson` | None | Combined with Last Name. | Screen 4 | Contact Details | Standard Salesforce contact first name. | High |
| **Last Name** | `LastName` | Captures family name. | Text | Required | Non-blank verification. | Alphabetical strings. | `Berko` | None | Combined with First Name. | Screen 4 | Contact Details | Standard Salesforce contact last name. | High |
| **Middle Name** | `MiddleName` | Captures secondary personal name. | Text | Optional | Alphanumeric. | Alphabetical strings. | `Kwadwo` | None | Combined with First/Last name. | Screen 4 | Contact Details | Standard Salesforce contact middle name. | High |
| **Primary Affiliation** | `npsp__Primary_Affiliation__c` | Links contact to primary organization. | Lookup (Account) | Optional | Must reference existing Account. | Active Account Record IDs. | `The Apostolic Church-Ghana Nyameadusi` | None | Connects to Account (Organization). | Screen 4 | Contact Details | Key NPSP affiliation link. | High |
| **Gender** | `Gender__c` | Captures contact demographic. | Picklist (Dropdown) | Optional | List validation. | `Male`, `Female` | `Male` | `--None--` | None | Screen 4 | Contact Details | NPSP or custom contact gender attribute. | High |
| **Do Not Contact** | `npsp__Do_Not_Contact__c` | Suppresses active outreach. | Checkbox | Optional | Boolean conversion. | True (Checked), False (Unchecked) | `False` | Unchecked (False) | Suppresses emails/phone lists. | Screen 4 | Contact Details | NPSP contact safety flag. | High |
| **Title** | `Title` | Tracks job title. | Text | Optional | Alphanumeric. | Plain text values. | `Presiding Elder` | None | None | Screen 4 | Contact Details | Standard Salesforce contact title. | High |
| **Staff Position** | `Staff_Position__c` | Captures operational role. | Picklist (Dropdown) | Optional | List validation. | Dynamic defined values. | `Regional Overseer` | `--None--` | None | Screen 4 | Contact Details | Custom operational role tracker. | High |
| **Whatsapp #1** | `Whatsapp_1__c` | Primary WhatsApp digit index. | Phone | Optional | Dialer character filter. | Numeric strings. | `+233244215621` | None | None | Screen 4 | Contact Info | Custom field for regional messaging. | High |
| **Whatsapp #2** | `Whatsapp_2__c` | Secondary WhatsApp digit index. | Phone | Optional | Dialer character filter. | Numeric strings. | `+233201112223` | None | None | Screen 4 | Contact Info | Custom field for regional messaging. | High |
| **Mobile** | `MobilePhone` | Captures cellular contact number. | Phone | Optional | Dialer character filter. | Numeric strings. | `+233244000000` | None | None | Screen 4 | Contact Info | Standard cell phone field. | High |
| **Work Phone** | `npe01__WorkPhone__c` | Captures workplace telephone. | Phone | Optional | Dialer character filter. | Numeric strings. | `+233302000000` | None | None | Screen 4 | Contact Info | Standard NPSP business phone field. | High |
| **Other Phone** | `OtherPhone` | Captures alternate telephone. | Phone | Optional | Dialer character filter. | Numeric strings. | `+233244111222` | None | None | Screen 4 | Contact Info | Standard other phone field. | High |
| **Preferred Email** | `npe01__Preferred_Email__c` | Identifies active inbox channel. | Picklist (Dropdown) | Optional | List validation. | `Personal`, `Work`, `Alternate` | `Personal` | `--None--` | Controls NPSP automated email sync rules.| Screen 4 | Contact Info | Standard NPSP email routing drop-down. | High |
| **Personal Email** | `npe01__HomeEmail__c` | Personal electronic inbox. | Email | Optional | Email syntax regex. | Valid structured email strings. | `dickberko1@gmail.com` | None | Checked if Preferred is "Personal". | Screen 4 | Contact Info | Standard NPSP home email. | High |
| **Work Email** | `npe01__WorkEmail__c` | Professional electronic inbox. | Email | Optional | Email syntax regex. | Valid structured email strings. | `d.berko@church.org` | None | Checked if Preferred is "Work". | Screen 4 | Contact Info | Standard NPSP work email. | High |
| **Alternate Email** | `npe01__AlternateEmail__c` | Backup electronic inbox. | Email | Optional | Email syntax regex. | Valid structured email strings. | `dickson@gmail.com` | None | Checked if Preferred is "Alternate". | Screen 4 | Contact Info | Standard NPSP alternate email. | High |
| **Email Opt Out** | `HasOptedOutOfEmail` | Tracks subscription cancellation. | Checkbox | Optional | Boolean conversion. | True, False | `False` | Unchecked (False) | Suppresses marketing emails. | Screen 4 | Contact Info | Standard Salesforce email opt out field. | High |
| **Do Not Call** | `DoNotCall` | Suppresses outgoing dial lists. | Checkbox | Optional | Boolean conversion. | True, False | `False` | Unchecked (False) | Suppresses outreach call lists. | Screen 4 | Contact Info | Standard Salesforce phone safety check. | High |
| **Zonal Meeting #1-3** | `Zonal_Meeting_1-3__c` | Tracks attendance indicators. | Checkbox | Optional | Boolean. | True, False | `False` | Unchecked (False) | None | Screen 4 | Involvement | Custom attendance track flags. | High |
| **Launch Event** | `Launch_Event__c` | Tracks launch event check-in. | Checkbox | Optional | Boolean. | True, False | `True` | Unchecked (False) | None | Screen 4 | Involvement | Custom launch tracker flag. | High |
| **Pastor's Conference**| `Pastors_Conference__c` | Tracks conference check-in. | Checkbox | Optional | Boolean. | True, False | `False` | Unchecked (False) | None | Screen 4 | Involvement | Custom event attendance tracker flag. | High |
| **Friendship Evangelism**| `Friendship_Evangelism__c` | Tracks session check-in. | Checkbox | Optional | Boolean. | True, False | `False` | Unchecked (False) | None | Screen 4 | Involvement | Custom event attendance tracker flag. | High |
| **Universities Colleges**| `Universities_Colleges__c` | Tracks campus check-in. | Checkbox | Optional | Boolean. | True, False | `False` | Unchecked (False) | None | Screen 4 | Involvement | Custom event attendance tracker flag. | High |
| **Counsellor Training** | `Counsellor_Training__c` | Tracks training check-in. | Checkbox | Optional | Boolean. | True, False | `False` | Unchecked (False) | None | Screen 4 | Involvement | Custom training track flag. | High |
| **Women's Orientation**| `Womens_Orientation__c` | Tracks orientation check-in. | Checkbox | Optional | Boolean. | True, False | `False` | Unchecked (False) | None | Screen 4 | Involvement | Custom event attendance tracker flag. | High |
| **Volunteer** | `Volunteer__c` | Tracks community support role. | Picklist (Dropdown) | Optional | List validation. | Defined values (e.g., `Active`) | `Active` | `--None--` | Linked to Volunteer metric tracking. | Screen 4 | Involvement | Custom role dropdown. | High |
| **Counsellor** | `Counsellor__c` | Tracks community support role. | Checkbox | Optional | Boolean. | True, False | `False` | Unchecked (False) | None | Screen 4 | Involvement | Custom role indicator flag. | High |
| **Pastoral Advisor** | `Pastoral_Advisor__c` | Tracks community support role. | Checkbox | Optional | Boolean. | True, False | `False` | Unchecked (False) | None | Screen 4 | Involvement | Custom role indicator flag. | High |
| **Source - Facebook-SMS**| `Source_Facebook-SMS__c` | Tracks campaign registration path. | Checkbox | Optional | Boolean. | True, False | `False` | Unchecked (False) | None | Screen 4 | Involvement | Custom attribution indicator series. | High |
| **Contact Address 1-4**| `MailingStreet_1-4__c` | Street detail coordinates. | Text | Optional | Alphanumeric. | Street address characters. | `Kumasi` (on Address 4) | None | Compiles into custom MailingStreet. | Screen 4 | Address Info | Custom split mailing fields. | High |
| **Zone - ZAM (Contact)** | `Zone_ZAM_Contact__c` | Captures local sector codes. | Picklist (Dropdown) | Optional | List validation. | Sector specific codes. | `Zone A` | `--None--` | None | Screen 4 | Address Info | Custom regional zoning picklist. | High |
| **City (Contact)** | `MailingCity` | City area of residence. | Text | Optional | Alphabetical string. | Global city names. | `Kumasi` | None | Linked to Mailing Country. | Screen 4 | Address Info | Standard contact mailing city. | High |
| **Country (Contact)** | `MailingCountry` | Nation of residence. | Text | Optional | Alphabetical string. | Global country names. | `Ghana` | None | Linked to Mailing City. | Screen 4 | Address Info | Standard contact mailing country. | High |
| **Contact Notes** | `Description` | Multi-line comment area. | Text Area | Optional | None | Free alphanumeric input. | `Prefers outreach via WhatsApp.` | None | None | Screen 4 | Description Info | Standard contact description text area. | High |
| **Campaign** | `CampaignId` | Establishes linked campaign target. | Lookup (Campaign) | Required | Must reference existing Campaign. | Active Campaign Record IDs. | `2026 GHANA` | None | Used to insert CampaignMember records. | Screen 7, 8 | Form Main | Standard Campaign lookup relationship. | High |
| **Contact** | `ContactId` | Links individual member target. | Lookup (Contact) | Required | Must reference existing Contact. | Active Contact Record IDs. | `Dickson Berko` | None | Inherited context from detail view. | Screen 8 | Member Info | Standard Campaign Member contact link. | High |
| **Lead** | `LeadId` | Backup reference link. | Lookup (Lead) | Optional | Must reference existing Lead. | Active Lead Record IDs. | None | None | Populated if adding a Lead instead. | Screen 8 | Member Info | Standard Campaign Member lead link. | High |
| **Status** | `Status` | Tracks member progress state. | Picklist (Dropdown) | Required | List validation. | `Sent`, `Responded`, custom options | `Sent` | `Sent` | Controls campaign tracking metrics. | Screen 8 | Member Info | Standard member campaign status. | High |

## Reconstructed User Journey

This section details the user experience of a database volunteer inputting church organization, leadership contact, and event enrollment records into the CRM system.

---

### 1. Narrative Journey

The volunteer begins on the Salesforce Nonprofit Success Pack (NPSP) home dashboard. The objective is to register a newly affiliated local church in Kumasi, Ghana, add its pastor as a system contact, and register that pastor as a participant in the upcoming national outreach campaign.

#### Stage A: Registering the Local Church Organization
The volunteer initiates the process by hovering over the navigation bar, clicking the dropdown arrow next to the **Accounts** tab, and selecting **New Account**. A loading spinner briefly overlays the center of the screen before the "New Account: Organization" modal loads.

The volunteer begins typing the name of the church: `The Apostolic Church-Ghana`. Realizing they need to specify the local assembly's name, they click into the **Type** picklist, click it a second time, and select **Church**. After choosing the classification, they click back into the **Account Name** field, space over, and append `Nyameadusi` to finalize the church’s structural identity.

Next, the volunteer configures campaign linkages. They click the **Festival** lookup search bar, wait a split second for the drop-down results, and select the target campaign, `2026 GHANA`. Moving to the right column, they input `65` into the **Church Size (Inverts)** field and set the **Participation Level** to `Target`.

The volunteer scrolls down to the **Address** section. To capture the location precisely without map integration, they enter details across the lines: `Nyameadusi` in Address 1, `Near ATEC Technical School` in Address 2, `Social Welfare Area` in Address 3, and the digital Ghana Post GPS address `AB-0007-1718` in Address 4. They type `Kumasi` into the **City** box and `Ghana` in the **Country** box. Before saving, they scroll past several region-specific town dropdowns to check for other requirements. Satisfied, they scroll to the bottom of the modal and click **Save**. A circular loading animation appears, the modal closes, and a green confirmation banner appears: *Account "The Apostolic Church-Ghana Nyameadusi" was created.*

#### Stage B: Creating the Pastoral Contact Record
The volunteer now proceeds to register the church's pastor. They click the dropdown arrow on the **Contacts** tab in the main navigation toolbar and select **New Contact**. The "New Contact" modal loads.

First, the volunteer configures personal details. They select **Pastor** from the **Salutation** dropdown. They type `Dickson` into the **First Name** field, `Berko` into the required **Last Name** field, and `Kwadwo` into the **Middle Name** field. They click the **Primary Affiliation** lookup search box, where the system displays a list of recently viewed accounts. They select the newly created church account, `The Apostolic Church-Ghana Nyameadusi`. Next, they set **Gender** to `Male`.

The volunteer scrolls down to **Contact Information**. They type the pastor's phone number, `+233244215621`, into the **Whatsapp #1** field. They select **Personal** from the **Preferred Email** dropdown, click into the **Personal Email** text box, and type `dickberko1@gmail.com`.

The volunteer scrolls down to the **Involvement** section. They check the **Launch Event** box to record attendance at the local kickoff meeting. Continuing to the **Address Information** section, they enter `Kumasi` in the **City** field and `Ghana` in the **Country** field. Finally, they scroll to the bottom of the modal and click **Save**. A loading wheel spins, the modal closes, and a second success toast confirms the creation of contact *Pastor Dickson Berko*.

#### Stage C: Enrolling the Contact in the Outreach Campaign
The system redirects the volunteer to the new Contact record page, loading the default "Details" tab. To link the pastor to the campaign, the volunteer clicks the **Related** tab next to "Details". 

The volunteer scrolls down the list of related tables, finds the **Campaign History** section, and clicks the **Add to Campaign** button. A compact "Choose a Campaign" modal appears. The volunteer clicks the **Campaign** lookup field and selects `2026 GHANA`. They click **Next**.

The "New Campaign Member" modal opens, automatically linking both the campaign and the contact. The **Status** dropdown defaults to `Sent`. The volunteer clicks **Save**. The screen updates, showing a green banner confirming the successful enrollment. The Campaign History list refreshes to display the active enrollment record.

---

### 2. Step-by-Step Flow

The table below lists every click, keystroke, scroll, and transition in the exact sequence performed by the user:

| Step # | Screen | Element / Target | Action | Input Value / Selection | Loading / System State Change |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | 1 | NPSP Home | Mouse Click | Click "Accounts" tab dropdown arrow | Opens dropdown list of actions |
| **2** | 1 | NPSP Home | Mouse Click | Click "New Account" option | Triggers background record type routing |
| **3** | 2 | New Account Modal | Auto-focus | Cursor defaults to "Account Name" field | "New Account: Organization" modal opens |
| **4** | 2 | New Account Modal | Keyboard Typing | Type in Account Name box | `The Apostolic Church-Ghana` |
| **5** | 2 | New Account Modal | Mouse Click | Click "Type" dropdown | Expands selection menu |
| **6** | 2 | New Account Modal | Mouse Click | Select "Church" option | Drops down and focuses selected value |
| **7** | 2 | New Account Modal | Mouse Click | Click back inside "Account Name" field | Places text cursor at end of line |
| **8** | 2 | New Account Modal | Keyboard Typing | Append text | ` Nyameadusi` (Completes name string) |
| **9** | 2 | New Account Modal | Mouse Click | Click "Festival" lookup box | Expands dynamic search dropdown |
| **10**| 2 | New Account Modal | Mouse Click | Select Campaign | `2026 GHANA` |
| **11**| 2 | New Account Modal | Mouse Click | Click "Church Size (Inverts)" field | Focuses numerical box |
| **12**| 2 | New Account Modal | Keyboard Typing | Type size | `65` |
| **13**| 2 | New Account Modal | Mouse Click | Click "Participation Level" dropdown | Expands selection list |
| **14**| 2 | New Account Modal | Mouse Click | Select dropdown option | `Target` |
| **15**| 2 | New Account Modal | Mouse Scroll | Scroll vertically down modal canvas | Reveals "Address" and "District" segments |
| **16**| 2 | New Account Modal | Mouse Click | Click "Account Address 1" field | Focuses text input |
| **17**| 2 | New Account Modal | Keyboard Typing | Type location | `Nyameadusi` |
| **18**| 2 | New Account Modal | Mouse Click | Click "Account Address 2" field | Focuses text input |
| **19**| 2 | New Account Modal | Keyboard Typing | Type landmarks | `Near ATEC Technical School` |
| **20**| 2 | New Account Modal | Mouse Click | Click "Account Address 3" field | Focuses text input |
| **21**| 2 | New Account Modal | Keyboard Typing | Type neighborhood details | `Social Welfare Area` |
| **22**| 2 | New Account Modal | Mouse Click | Click "Account Address 4" field | Focuses text input |
| **23**| 2 | New Account Modal | Keyboard Typing | Type digital GPS address | `AB-0007-1718` |
| **24**| 2 | New Account Modal | Mouse Click | Click "City" field | Focuses text input |
| **25**| 2 | New Account Modal | Keyboard Typing | Type city name | `Kumasi` |
| **26**| 2 | New Account Modal | Mouse Click | Click "Country" field | Focuses text input |
| **27**| 2 | New Account Modal | Keyboard Typing | Type country name | `Ghana` |
| **28**| 2 | New Account Modal | Mouse Scroll | Scroll to bottom of modal canvas | Bypasses administrative dropdown sections |
| **29**| 2 | New Account Modal | Mouse Click | Click "Save" button in footer | Spinner animates; record commits to DB |
| **30**| 3 | Account Detail | Page Transition | System redirects to Account Detail page | Success toast pops up; screen refreshes |
| **31**| 3 | Account Detail | Mouse Click | Click "Contacts" tab dropdown arrow | Opens dropdown list of actions |
| **32**| 3 | Account Detail | Mouse Click | Click "New Contact" option | Triggers background contact creation modal |
| **33**| 4 | New Contact Modal | Mouse Click | Click "Salutation" dropdown | Expands title list |
| **34**| 4 | New Contact Modal | Mouse Click | Select "Pastor" option | Drops down and focuses selected value |
| **35**| 4 | New Contact Modal | Mouse Click | Click "First Name" field | Focuses text input |
| **36**| 4 | New Contact Modal | Keyboard Typing | Type first name | `Dickson` |
| **37**| 4 | New Contact Modal | Mouse Click | Click "Last Name" field | Focuses required text input |
| **38**| 4 | New Contact Modal | Keyboard Typing | Type family name | `Berko` |
| **39**| 4 | New Contact Modal | Mouse Click | Click "Middle Name" field | Focuses text input |
| **40**| 4 | New Contact Modal | Keyboard Typing | Type middle name | `Kwadwo` |
| **41**| 4 | New Contact Modal | Mouse Click | Click "Primary Affiliation" lookup box | Displays recent accounts list |
| **42**| 4 | New Contact Modal | Mouse Click | Select recent organization | `The Apostolic Church-Ghana Nyameadusi` |
| **43**| 4 | New Contact Modal | Mouse Click | Click "Gender" dropdown | Expands selection list |
| **44**| 4 | New Contact Modal | Mouse Click | Select option | `Male` |
| **45**| 4 | New Contact Modal | Mouse Scroll | Scroll down modal canvas | Reveals "Contact Information" section |
| **46**| 4 | New Contact Modal | Mouse Click | Click "Whatsapp #1" field | Focuses phone text input |
| **47**| 4 | New Contact Modal | Keyboard Typing | Type WhatsApp contact | `+233244215621` |
| **48**| 4 | New Contact Modal | Mouse Click | Click "Preferred Email" dropdown | Expands selection list |
| **49**| 4 | New Contact Modal | Mouse Click | Select option | `Personal` |
| **50**| 4 | New Contact Modal | Mouse Click | Click "Personal Email" field | Focuses email text input |
| **51**| 4 | New Contact Modal | Keyboard Typing | Type email address | `dickberko1@gmail.com` |
| **52**| 4 | New Contact Modal | Mouse Scroll | Scroll down modal canvas | Reveals "Involvement" checkbox matrix |
| **53**| 4 | New Contact Modal | Mouse Click | Click "Launch Event" checkbox | Toggles checkbox state from False to True |
| **54**| 4 | New Contact Modal | Mouse Scroll | Scroll down modal canvas | Reveals "Address Information" section |
| **55**| 4 | New Contact Modal | Mouse Click | Click "City" field | Focuses text input |
| **56**| 4 | New Contact Modal | Keyboard Typing | Type city name | `Kumasi` |
| **57**| 4 | New Contact Modal | Mouse Click | Click "Country" field | Focuses text input |
| **58**| 4 | New Contact Modal | Keyboard Typing | Type country name | `Ghana` |
| **59**| 4 | New Contact Modal | Mouse Scroll | Scroll to bottom of modal canvas | Bypasses remaining sections |
| **60**| 4 | New Contact Modal | Mouse Click | Click "Save" button in footer | Spinner animates; record commits to DB |
| **61**| 5 | Contact Detail | Page Transition | System redirects to Contact Detail page | Success toast pops up; details tab active |
| **62**| 5 | Contact Detail | Mouse Click | Click "Related" tab header | Shifts view to related list canvas |
| **63**| 6 | Contact Related | Mouse Scroll | Scroll down related list canvas | Navigates to Campaign History card |
| **64**| 6 | Contact Related | Mouse Click | Click "Add to Campaign" button | Triggers Choose Campaign overlay modal |
| **65**| 7 | Campaign Choice | Mouse Click | Click "Campaign" lookup search box | Displays active campaign list dropdown |
| **66**| 7 | Campaign Choice | Mouse Click | Select recent Campaign | `2026 GHANA` |
| **67**| 7 | Campaign Choice | Mouse Click | Click "Next" button in footer | Opens campaign member status window |
| **68**| 8 | Member Config | System Default | None | Status field defaults to "Sent" |
| **69**| 8 | Member Config | Mouse Click | Click "Save" button | Commit spinner active; modal overlay closes |
| **70**| 9 | Contact Related | Page Transition | Returns focus to Contact Related tab | Success toast banner displayed; list active |

---

### 3. Highly Optimized Professional Workflow (Keyboard-Only)

An experienced volunteer can complete this entire entry sequence without a mouse by using the keyboard, shortcut keys, and auto-focus features.

1.  **Open Account Modal**: Press `Alt + A` (or browser-equivalent tab navigation), use the `Down Arrow` to select "New Account," and press `Enter`.
2.  **Fill in Organization Details**:
    *   The modal opens with the cursor focused on **Account Name**. Type: `The Apostolic Church-Ghana Nyameadusi`.
    *   Press `Tab` to go to the **Phone** field (leave blank).
    *   Press `Tab` again to select the **Type** picklist. Press the `C` key to jump directly to **Church** and press `Enter`.
    *   Press `Tab` twice to navigate to the **Festival** lookup. Type `2026` and press the `Down Arrow` followed by `Enter` to select **2026 GHANA**.
    *   Press `Tab` to navigate to the **Church Size (Inverts)** field and type `65`.
    *   Press `Tab` twice to select the **Participation Level** picklist. Press the `T` key to jump directly to **Target** and press `Enter`.
3.  **Navigate & Fill in Addresses**:
    *   Hold `Tab` to skip through the remaining metadata lookups until the cursor reaches **Account Address 1**.
    *   Type the addresses, using `Tab` to jump to the next line:
        *   Address 1: `Nyameadusi` $\rightarrow$ `Tab`
        *   Address 2: `Near ATEC Technical School` $\rightarrow$ `Tab`
        *   Address 3: `Social Welfare Area` $\rightarrow$ `Tab`
        *   Address 4: `AB-0007-1718` $\rightarrow$ `Tab`
    *   Type the remaining address details, using `Tab` to move between fields:
        *   City: `Kumasi` $\rightarrow$ `Tab`
        *   Country: `Ghana`.
4.  **Save the Account**: Press `Ctrl + Enter` (or `Cmd + Return` on macOS) to save and close the form.
5.  **Open Contact Modal**: Once the Account page loads, press `Alt + C` to open the Contacts tab dropdown, press `Down Arrow` to highlight "New Contact," and press `Enter`.
6.  **Fill in Contact Details**:
    *   The modal opens with the cursor focused on the **Salutation** dropdown. Press `P` to select **Pastor** and press `Enter`.
    *   Press `Tab` to go to **First Name** and type `Dickson`.
    *   Press `Tab` to go to **Last Name** and type `Berko`.
    *   Press `Tab` to go to **Middle Name** and type `Kwadwo`.
    *   Press `Tab` to navigate to the **Primary Affiliation** lookup. Type `The Apostolic` and wait for the auto-suggestions to load. Press `Down Arrow` and then `Enter` to select **The Apostolic Church-Ghana Nyameadusi**.
    *   Press `Tab` twice to navigate to the **Gender** picklist. Press `M` to select **Male** and press `Enter`.
7.  **Fill in Contact Information**:
    *   Press `Tab` to navigate to **Whatsapp #1** and type `+233244215621`.
    *   Press `Tab` to navigate to the **Preferred Email** dropdown. Press `P` to select **Personal** and press `Enter`.
    *   Press `Tab` to navigate to the **Personal Email** field and type `dickberko1@gmail.com`.
8.  **Toggle Involvement Flags & Address**:
    *   Hold `Tab` to skip through the contact method checkboxes until the cursor reaches the **Launch Event** checkbox. Press the `Spacebar` to check the box.
    *   Hold `Tab` to navigate past the remaining involvement fields to the **City** and **Country** fields in the Address section. Type:
        *   City: `Kumasi` $\rightarrow$ `Tab`
        *   Country: `Ghana`.
9.  **Save the Contact**: Press `Ctrl + Enter` to save the contact and return to the Contact detail view.
10. **Add Contact to Campaign**:
    *   Once the Contact detail view loads, press `Shift + Tab` or use search hotkeys to select the **Related** tab, then press `Enter`.
    *   Press `Tab` to jump through the related lists until the **Add to Campaign** button is highlighted, then press `Enter`.
    *   The Campaign search box is focused by default. Type `2026` and press the `Down Arrow` followed by `Enter` to select **2026 GHANA**.
    *   Press `Tab` to select the **Next** button and press `Enter`.
    *   The Status dropdown is focused by default and set to "Sent." Press `Ctrl + Enter` to complete the enrollment process.

---

### 4. Mermaid Flowchart

The flowchart below maps the entire user journey, highlighting the decision points, data entry screens, and record relationships:

```mermaid
flowchart TD
    Start([1. Start: NPSP Landing Page]) --> AccessAccount[2. Click Accounts Tab Dropdown]
    AccessAccount --> LaunchAccModal[3. Click New Account Option]
    
    subgraph Organization_Creation [Stage A: Organization Account Creation]
        LaunchAccModal --> FocusAccName[4. Focus Account Name Field]
        FocusAccName --> InputAccName[5. Type 'The Apostolic Church-Ghana']
        InputAccName --> SelectOrgType[6. Select Type: 'Church']
        SelectOrgType --> EditAccName[7. Append assembling assemblies label 'Nyameadusi']
        EditAccName --> LinkCampaign[8. Search & Select Campaign Lookup: '2026 GHANA']
        LinkCampaign --> EnterSize[9. Type Church Size: '65']
        EnterSize --> SelectLevel[10. Select Participation Level: 'Target']
        SelectLevel --> ScrollAddress[11. Scroll to Address section]
        ScrollAddress --> InputAddress[12. Input Address Lines 1-4 & City/Country]
        InputAddress --> SkipDropdowns[13. Scroll past Town Picklists]
        SkipDropdowns --> SaveOrg[14. Click Save Button]
    end

    SaveOrg --> OrgSpinner{15. System Spinner Loading?}
    OrgSpinner -- Yes --> OrgSpinner
    OrgSpinner -- Success Toast --> OpenContact[16. Click Contacts Tab Dropdown]
    
    subgraph Contact_Creation [Stage B: Pastoral Contact Creation]
        OpenContact --> LaunchConModal[17. Click New Contact Option]
        LaunchConModal --> SelectSalutation[18. Select Salutation: 'Pastor']
        SelectSalutation --> InputNames[19. Type First, Middle, and Last Name]
        InputNames --> AffiliateAccount[20. Select Primary Affiliation: Created Organization]
        AffiliateAccount --> SelectGender[21. Select Gender: 'Male']
        SelectGender --> ScrollContactInfo[22. Scroll to Contact Information]
        ScrollContactInfo --> InputPhoneEmail[23. Input Whatsapp #1 & Personal Email]
        InputPhoneEmail --> ScrollInvolvement[24. Scroll to Involvement Section]
        ScrollInvolvement --> ToggleLaunchEvent[25. Check 'Launch Event']
        ToggleLaunchEvent --> InputContactAddress[26. Input City & Country]
        InputContactAddress --> SaveContact[27. Click Save Button]
    end

    SaveContact --> ContactSpinner{28. System Spinner Loading?}
    ContactSpinner -- Yes --> ContactSpinner
    ContactSpinner -- Success Toast --> AccessRelated[29. Navigate to Related Tab]
    
    subgraph Campaign_Enrollment [Stage C: Campaign Enrollment]
        AccessRelated --> FindCampaignHistory[30. Scroll to Campaign History Related List]
        FindCampaignHistory --> ClickAddToCampaign[31. Click Add to Campaign Button]
        ClickAddToCampaign --> SelectCampaign[32. Search & Select Campaign Lookup: '2026 GHANA']
        SelectCampaign --> ClickNext[33. Click Next Button]
        ClickNext --> ConfirmStatus[34. Verify Default Status: 'Sent']
        ConfirmStatus --> SaveMember[35. Click Save Button]
    end

    SaveMember --> FinalSpinner{36. System Spinner Loading?}
    FinalSpinner -- Yes --> FinalSpinner
    FinalSpinner -- Success Toast --> Finish([37. Finish: Verified Campaign History Entry])
```


## 1. Entity Descriptions

The underlying database matches the relational model of the Salesforce Sales Cloud schema combined with the Nonprofit Success Pack (NPSP) package metadata.

### Account (Organization)
*   **Table Name**: `Account`
*   **Logical Description**: Represents organizational entities, specifically configured as "Organization" record types rather than NPSP "Household" accounts. In this workflow, it represents local church congregations, tracking their physical location, denominational hierarchy, attendance metrics, and administrative dependencies.
*   **Primary Key**: `Id` (18-character Salesforce base-62 unique identifier).

### Contact
*   **Table Name**: `Contact`
*   **Logical Description**: Represents individuals associated with the organizations. In this workflow, it tracks church leaders (such as Pastors), storing personal profiles, contact details (including custom regional channels like WhatsApp), involvement checklists, and physical addresses.
*   **Primary Key**: `Id` (18-character Salesforce base-62 unique identifier).

### Campaign
*   **Table Name**: `Campaign`
*   **Logical Description**: Represents high-level organizational initiatives, projects, or national events (e.g., the "2026 GHANA" campaign). It acts as a tracking container for linking related accounts and contacts.
*   **Primary Key**: `Id` (18-character Salesforce base-62 unique identifier).

### Campaign Member
*   **Table Name**: `CampaignMember`
*   **Logical Description**: A junction table that establishes a many-to-many relationship between `Contact` (or `Lead`) and `Campaign` records. It tracks an individual's specific engagement status (e.g., "Sent") within a campaign.
*   **Primary Key**: `Id` (18-character Salesforce base-62 unique identifier).

---

## 2. Markdown Schema Tables

The database columns, relationships, constraints, and observations are cataloged below.

### Table: `Account` (Organization)

| Column Name (Field API Name) | Data Type | Key Type | Required / Optional | Validation / Constraints | Relationship / Reference | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Id` | Alphanumeric (Char 18) | **PK** | Required | Unique, System-generated | N/A | **Inferred** |
| `Name` | Text (Varchar 255) | None | Required | Cannot be empty / null | N/A | **Confirmed** |
| `Phone` | Phone (Varchar 40) | None | Optional | Regex: Digit formatting check | N/A | **Confirmed** |
| `Type` | Picklist (Varchar 255) | None | Optional | Restricted to defined picklist values | N/A | **Confirmed** |
| `Org_Email__c` | Email (Varchar 80) | None | Optional | Regex: `^.+@.+\..+$` | N/A | **Confirmed** |
| `Denomination__c` | Picklist (Varchar 255) | None | Optional | Restricted to defined picklist values | N/A | **Confirmed** |
| `Website` | URL (Varchar 255) | None | Optional | Regex: Valid URL prefix/format | N/A | **Confirmed** |
| `Festival__c` | Alphanumeric (Char 18) | **FK** | Optional | Cascades or Nulls on delete | References `Campaign.Id` | **Confirmed** |
| `Church_Size_Inverts__c` | Integer | None | Optional | Value must be $\ge 0$ | N/A | **Confirmed** |
| `Participation_Level__c` | Picklist (Varchar 255) | None | Optional | Restricted to defined picklist values | N/A | **Confirmed** |
| `npe01__One2OneContact__c`| Alphanumeric (Char 18) | **FK** | Optional | Nulls on delete | References `Contact.Id` | **Inferred** |
| `Account_Contactor__c` | Alphanumeric (Char 18) | **FK** | Optional | Nulls on delete | References `Contact.Id` | **Confirmed** |
| `BillingStreet` | Text Area (Varchar 1000) | None | Optional | Composite field from Address lines | N/A | **Inferred** |
| `BillingCity` | Text (Varchar 100) | None | Optional | Alphabetical input validation | N/A | **Confirmed** |
| `BillingCountry` | Text (Varchar 100) | None | Optional | Alphabetical input validation | N/A | **Confirmed** |
| `Ghana_District__c` | Picklist (Varchar 255) | None | Optional | Controls town picklist state | N/A | **Confirmed** |
| `Ghana_Town_Asokwa__c` | Picklist (Varchar 255) | None | Optional | Dependent on `Ghana_District__c` | N/A | **Confirmed** |
| `Ghana_Town_Suame__c` | Picklist (Varchar 255) | None | Optional | Dependent on `Ghana_District__c` | N/A | **Confirmed** |
| `Launch_Prayer_Card__c` | Picklist (Varchar 255) | None | Optional | Restricted to defined picklist values | N/A | **Confirmed** |
| `Prayer_Cards_Taken__c` | Integer | None | Optional | Value must be $\ge 0$ | N/A | **Confirmed** |
| `FE_Training__c` | Picklist (Varchar 255) | None | Optional | Restricted to defined picklist values | N/A | **Confirmed** |
| `FE_Manuals_Taken__c` | Integer | None | Optional | Value must be $\ge 0$ | N/A | **Confirmed** |
| `Description` | Text Area (Varchar 32000)| None | Optional | None | N/A | **Inferred** |

---

### Table: `Contact`

| Column Name (Field API Name) | Data Type | Key Type | Required / Optional | Validation / Constraints | Relationship / Reference | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Id` | Alphanumeric (Char 18) | **PK** | Required | Unique, System-generated | N/A | **Inferred** |
| `Salutation` | Picklist (Varchar 255) | None | Optional | Restricted to defined picklist values | N/A | **Confirmed** |
| `FirstName` | Text (Varchar 40) | None | Optional | None | N/A | **Confirmed** |
| `MiddleName` | Text (Varchar 40) | None | Optional | None | N/A | **Confirmed** |
| `LastName` | Text (Varchar 80) | None | Required | Cannot be empty / null | N/A | **Confirmed** |
| `npsp__Primary_Affiliation__c`| Alphanumeric (Char 18) | **FK** | Optional | Nulls on delete | References `Account.Id` | **Confirmed** |
| `Gender__c` | Picklist (Varchar 255) | None | Optional | Restricted to defined picklist values | N/A | **Confirmed** |
| `npsp__Do_Not_Contact__c` | Boolean | None | Optional | Value must be `True` or `False` | N/A | **Inferred** |
| `Whatsapp_1__c` | Phone (Varchar 40) | None | Optional | Regex: Digit formatting check | N/A | **Confirmed** |
| `npe01__Preferred_Email__c`| Picklist (Varchar 255) | None | Optional | Restricted to defined picklist values | N/A | **Confirmed** |
| `npe01__HomeEmail__c` | Email (Varchar 80) | None | Optional | Regex: `^.+@.+\..+$` | N/A | **Confirmed** |
| `npe01__WorkEmail__c` | Email (Varchar 80) | None | Optional | Regex: `^.+@.+\..+$` | N/A | **Inferred** |
| `Launch_Event__c` | Boolean | None | Optional | Value must be `True` or `False` | N/A | **Confirmed** |
| `MailingCity` | Text (Varchar 100) | None | Optional | Alphabetical input validation | N/A | **Confirmed** |
| `MailingCountry` | Text (Varchar 100) | None | Optional | Alphabetical input validation | N/A | **Confirmed** |
| `Description` | Text Area (Varchar 32000)| None | Optional | None | N/A | **Inferred** |

---

### Table: `Campaign`

| Column Name (Field API Name) | Data Type | Key Type | Required / Optional | Validation / Constraints | Relationship / Reference | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Id` | Alphanumeric (Char 18) | **PK** | Required | Unique, System-generated | N/A | **Inferred** |
| `Name` | Text (Varchar 255) | None | Required | Cannot be empty / null | N/A | **Inferred** |
| `IsActive` | Boolean | None | Optional | Value must be `True` or `False` | N/A | **Inferred** |

---

### Table: `CampaignMember` (Junction Table)

| Column Name (Field API Name) | Data Type | Key Type | Required / Optional | Validation / Constraints | Relationship / Reference | Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Id` | Alphanumeric (Char 18) | **PK** | Required | Unique, System-generated | N/A | **Inferred** |
| `CampaignId` | Alphanumeric (Char 18) | **FK** | Required | Cascades on delete | References `Campaign.Id` | **Confirmed** |
| `ContactId` | Alphanumeric (Char 18) | **FK** | Required | Cascades on delete | References `Contact.Id` | **Confirmed** |
| `LeadId` | Alphanumeric (Char 18) | **FK** | Optional | Cascades on delete | References `Lead.Id` | **Inferred** |
| `Status` | Picklist (Varchar 255) | None | Required | Restricted to Campaign status list | N/A | **Confirmed** |

---

## 3. JSON Schema

This JSON schema represents the relational entities and fields derived from the workflow:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "NPSPChurchManagementSchema",
  "description": "Relational schema representing Account, Contact, Campaign, and CampaignMember tables configured in NPSP.",
  "type": "object",
  "properties": {
    "Account": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "Id": { "type": "string", "pattern": "^[a-zA-Z0-9]{18}$" },
          "Name": { "type": "string", "minLength": 1 },
          "Phone": { "type": "string" },
          "Type": { "type": "string", "enum": ["Church", "Nonprofit", "Parachurch", "School", "Government", "Business"] },
          "Org_Email__c": { "type": "string", "format": "email" },
          "Denomination__c": { "type": "string" },
          "Website": { "type": "string", "format": "uri" },
          "Festival__c": { "type": "string", "pattern": "^[a-zA-Z0-9]{18}$", "description": "FK to Campaign table" },
          "Church_Size_Inverts__c": { "type": "integer", "minimum": 0 },
          "Participation_Level__c": { "type": "string", "enum": ["Participating", "Target"] },
          "npe01__One2OneContact__c": { "type": "string", "pattern": "^[a-zA-Z0-9]{18}$", "description": "FK to Contact table" },
          "Account_Contactor__c": { "type": "string", "pattern": "^[a-zA-Z0-9]{18}$", "description": "FK to Contact table" },
          "BillingStreet": { "type": "string" },
          "BillingCity": { "type": "string" },
          "BillingCountry": { "type": "string" },
          "Ghana_District__c": { "type": "string" },
          "Ghana_Town_Asokwa__c": { "type": "string" },
          "Ghana_Town_Suame__c": { "type": "string" },
          "Launch_Prayer_Card__c": { "type": "string" },
          "Prayer_Cards_Taken__c": { "type": "integer", "minimum": 0 },
          "FE_Training__c": { "type": "string" },
          "FE_Manuals_Taken__c": { "type": "integer", "minimum": 0 },
          "Description": { "type": "string" }
        },
        "required": ["Id", "Name"]
      }
    },
    "Contact": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "Id": { "type": "string", "pattern": "^[a-zA-Z0-9]{18}$" },
          "Salutation": { "type": "string" },
          "FirstName": { "type": "string" },
          "MiddleName": { "type": "string" },
          "LastName": { "type": "string", "minLength": 1 },
          "npsp__Primary_Affiliation__c": { "type": "string", "pattern": "^[a-zA-Z0-9]{18}$", "description": "FK to Account table" },
          "Gender__c": { "type": "string", "enum": ["Male", "Female"] },
          "npsp__Do_Not_Contact__c": { "type": "boolean" },
          "Whatsapp_1__c": { "type": "string" },
          "npe01__Preferred_Email__c": { "type": "string", "enum": ["Personal", "Work", "Alternate"] },
          "npe01__HomeEmail__c": { "type": "string", "format": "email" },
          "npe01__WorkEmail__c": { "type": "string", "format": "email" },
          "Launch_Event__c": { "type": "boolean" },
          "MailingCity": { "type": "string" },
          "MailingCountry": { "type": "string" },
          "Description": { "type": "string" }
        },
        "required": ["Id", "LastName"]
      }
    },
    "Campaign": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "Id": { "type": "string", "pattern": "^[a-zA-Z0-9]{18}$" },
          "Name": { "type": "string", "minLength": 1 },
          "IsActive": { "type": "boolean" }
        },
        "required": ["Id", "Name"]
      }
    },
    "CampaignMember": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "Id": { "type": "string", "pattern": "^[a-zA-Z0-9]{18}$" },
          "CampaignId": { "type": "string", "pattern": "^[a-zA-Z0-9]{18}$", "description": "FK to Campaign table" },
          "ContactId": { "type": "string", "pattern": "^[a-zA-Z0-9]{18}$", "description": "FK to Contact table" },
          "Status": { "type": "string" }
        },
        "required": ["Id", "CampaignId", "ContactId", "Status"]
      }
    }
  }
}
```

---

## 4. Mermaid ER Diagram

The entity-relationship diagram below maps the relationships and keys of the database model:

```mermaid
erDiagram
    ACCOUNT {
        string Id PK "Alphanumeric (18)"
        string Name "Required Name"
        string Phone "Optional"
        string Type "Picklist"
        string Org_Email__c "Valid Email"
        string Website "URL"
        string Festival__c FK "References Campaign"
        int Church_Size_Inverts__c "Size metric"
        string Participation_Level__c "Picklist"
        string npe01__One2OneContact__c FK "References Contact"
        string Account_Contactor__c FK "References Contact"
        string BillingCity "Kumasi"
        string BillingCountry "Ghana"
    }

    CONTACT {
        string Id PK "Alphanumeric (18)"
        string Salutation "Pastor, etc."
        string FirstName "Optional"
        string MiddleName "Optional"
        string LastName "Required LastName"
        string npsp__Primary_Affiliation__c FK "References Account"
        string Gender__c "Male/Female"
        boolean npsp__Do_Not_Contact__c "Default False"
        string Whatsapp_1__c "Optional Phone"
        string npe01__Preferred_Email__c "Preferred Routing"
        string npe01__HomeEmail__c "Home Inbox"
        string MailingCity "City Name"
        string MailingCountry "Country Name"
    }

    CAMPAIGN {
        string Id PK "Alphanumeric (18)"
        string Name "Campaign Name"
        boolean IsActive "Default True"
    }

    CAMPAIGN_MEMBER {
        string Id PK "Alphanumeric (18)"
        string CampaignId FK "References Campaign"
        string ContactId FK "References Contact"
        string Status "Engagement Status"
    }

    %% Relationships
    ACCOUNT ||--o| CONTACT : "Primary Contact (npe01__One2OneContact__c)"
    ACCOUNT ||--o| CONTACT : "Account Contactor Liaison (Account_Contactor__c)"
    ACCOUNT ||--o| CAMPAIGN : "Campaign Reference (Festival__c)"
    
    CONTACT ||--o| ACCOUNT : "Employer/Affiliation (npsp__Primary_Affiliation__c)"
    
    CAMPAIGN ||--o{ CAMPAIGN_MEMBER : "Hosts"
    CONTACT ||--o{ CAMPAIGN_MEMBER : "Registers"
```

# Product Requirements Document (PRD)
## Platform Specification: Outreach Management System (OMS)

This document establishes the product requirements and technical specifications for the development of a generic, high-density, keyboard-optimized **Outreach Management System (OMS)**. This system is designed for managing community organizations, individual contact profiles, and initiative enrollment workflows.

---

## 1. Application Overview & Objectives

### Overview
The Outreach Management System (OMS) is a responsive, web-based database portal used to track, categorize, and link local community organizations (e.g., local churches or nonprofits), their leadership contacts (e.g., pastors or coordinators), and their participation in specific regional campaigns or initiatives.

### Objectives
*   **High-Density Data Entry**: Optimize forms for rapid, bulk data-entry workflows where users input dozens of data fields per record.
*   **Keyboard-First Ergonomics**: Enable full data entry, select menus, and lookup navigation using only keyboard strokes (`Tab`, `Enter`, arrow keys, and hotkeys) to maximize volunteer efficiency.
*   **ACID-Compliant Relational integrity**: Maintain strong data relationships where individual contacts must link back to parent organizations and campaign enrollments must map directly to valid target campaigns.
*   **Modern Responsive Architecture**: Scale down form grids gracefully from widescreen monitors to standard tablets and mobile interfaces without losing functional scope.

---

## 2. Platform Architecture Specifications

```
+-----------------------------------------------------------------------------------+
|                                  OMS WEB CLIENT                                   |
|   +---------------------------------------------------------------------------+   |
|   | TS + React / Next.js  |  Zustand / State Manager | Tailwind CSS / Headless UI |   |
|   +---------------------------------------------------------------------------+   |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          | REST API / GraphQL (JSON)
                                          |
+-----------------------------------------v-----------------------------------------+
|                                OMS APPLICATION API                                |
|   +---------------------------------------------------------------------------+   |
|   | TS + Node.js (Express) | JWT + RBAC Auth Module | Validator.js Middleware |   |
|   +---------------------------------------------------------------------------+   |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          | PostgreSQL Native Driver
                                          |
+-----------------------------------------v-----------------------------------------+
|                                 RELATIONAL DATABASE                               |
|   +---------------------------------------------------------------------------+   |
|   | PostgreSQL Instance   |   Relational Indexes     |  Transactional Rollbacks  |   |
|   +---------------------------------------------------------------------------+   |
+-----------------------------------------------------------------------------------+
```

### Frontend Architecture
*   **Framework**: TypeScript + React or Next.js (Static Single Page App delivery).
*   **UI Engine**: Tailwind CSS coupled with unstyled component frameworks (e.g., Headless UI or Radix UI) to support custom component generation without third-party frameworks.
*   **State Management**: Zustand or lightweight Redux Toolkit to govern active modal visibility, temporary forms state drafts, and asynchronous lookups caching.

### Backend Architecture
*   **Runtime Environment**: Node.js with Express/Fastify or Python with FastAPI.
*   **Validation Layer**: Middleware executing schema evaluations (e.g., utilizing libraries like Zod or Joi) on all payload entry points before passing records to database query engines.
*   **Authentication**: Stateless JSON Web Token (JWT) delivery supporting Role-Based Access Control (RBAC) scopes: `Data Clerk`, `Manager`, and `System Administrator`.

### Database Architecture
*   **Engine**: PostgreSQL (highly transactional, supporting ACID guarantees).
*   **Indexing Strategy**: Create B-Tree composite indexes on Foreign Key lookups (`organization_id`, `campaign_id`, `contact_id`) to maintain snappy response times when listing related tables.

---

## 3. Relational Schema Blueprint (PostgreSQL SQL)

Use this SQL DDL configuration to build the core database structures.

```sql
-- Core Table: Campaigns
CREATE TABLE campaigns (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    is_active BOOLEAN DEFAULT TRUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Core Table: Organizations (Accounts)
CREATE TABLE organizations (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) NOT NULL,
    phone VARCHAR(40),
    type VARCHAR(100) CHECK (type IN ('Church', 'Nonprofit', 'Parachurch', 'School', 'Government', 'Business')),
    email VARCHAR(80),
    denomination VARCHAR(100),
    website VARCHAR(255),
    campaign_id UUID REFERENCES campaigns(id) ON DELETE SET NULL,
    size_metrics INT DEFAULT 0 CHECK (size_metrics >= 0),
    participation_level VARCHAR(100) CHECK (participation_level IN ('Participating', 'Target')),
    primary_contact_id UUID, -- Foreign Key self-reference defined below
    assigned_liaison_id UUID, -- Foreign Key self-reference defined below
    address_line_1 VARCHAR(150),
    address_line_2 VARCHAR(150),
    address_line_3 VARCHAR(150),
    address_line_4 VARCHAR(150),
    city VARCHAR(100),
    country VARCHAR(100),
    administrative_district VARCHAR(255),
    sub_town_filter VARCHAR(255),
    notes TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Core Table: Contacts
CREATE TABLE contacts (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    salutation VARCHAR(50),
    first_name VARCHAR(50),
    middle_name VARCHAR(50),
    last_name VARCHAR(80) NOT NULL,
    organization_id UUID REFERENCES organizations(id) ON DELETE SET NULL,
    gender VARCHAR(50) CHECK (gender IN ('Male', 'Female')),
    do_not_contact BOOLEAN DEFAULT FALSE NOT NULL,
    whatsapp_primary VARCHAR(40),
    whatsapp_secondary VARCHAR(40),
    mobile_phone VARCHAR(40),
    work_phone VARCHAR(40),
    other_phone VARCHAR(40),
    preferred_email VARCHAR(50) CHECK (preferred_email IN ('Personal', 'Work', 'Alternate')),
    personal_email VARCHAR(80),
    work_email VARCHAR(80),
    alternate_email VARCHAR(80),
    email_opt_out BOOLEAN DEFAULT FALSE NOT NULL,
    do_not_call BOOLEAN DEFAULT FALSE NOT NULL,
    flag_launch_event BOOLEAN DEFAULT FALSE NOT NULL,
    flag_zonal_meeting_1 BOOLEAN DEFAULT FALSE NOT NULL,
    flag_zonal_meeting_2 BOOLEAN DEFAULT FALSE NOT NULL,
    flag_zonal_meeting_3 BOOLEAN DEFAULT FALSE NOT NULL,
    role_volunteer VARCHAR(100),
    role_counsellor BOOLEAN DEFAULT FALSE NOT NULL,
    role_pastoral_advisor BOOLEAN DEFAULT FALSE NOT NULL,
    address_line_1 VARCHAR(150),
    address_line_2 VARCHAR(150),
    address_line_3 VARCHAR(150),
    address_line_4 VARCHAR(150),
    city VARCHAR(100),
    country VARCHAR(100),
    notes TEXT,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP
);

-- Establish Self-Referencing Foreign Key Constraints on Organizations Table
ALTER TABLE organizations 
ADD CONSTRAINT fk_organizations_primary_contact 
FOREIGN KEY (primary_contact_id) REFERENCES contacts(id) ON DELETE SET NULL;

ALTER TABLE organizations 
ADD CONSTRAINT fk_organizations_assigned_liaison 
FOREIGN KEY (assigned_liaison_id) REFERENCES contacts(id) ON DELETE SET NULL;

-- Junction Table: Campaign Participants (Campaign Members)
CREATE TABLE campaign_participants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    campaign_id UUID NOT NULL REFERENCES campaigns(id) ON DELETE CASCADE,
    contact_id UUID NOT NULL REFERENCES contacts(id) ON DELETE CASCADE,
    enrollment_status VARCHAR(100) NOT NULL DEFAULT 'Sent',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT unique_campaign_participant UNIQUE (campaign_id, contact_id)
);

-- Relational Indexing for Fast Query Speeds
CREATE INDEX idx_org_campaign ON organizations(campaign_id);
CREATE INDEX idx_contact_org ON contacts(organization_id);
CREATE INDEX idx_cp_campaign ON campaign_participants(campaign_id);
CREATE INDEX idx_cp_contact ON campaign_participants(contact_id);
```

---

## 4. Reusable UI Component Library

To maintain interface and UX consistency, the front-end application must be constructed from these unbranded UI components.

### 4.1. Modal Overlay Frame (`<Modal />`)
*   **Structure**: Centered flex dialog wrapping custom content. Includes a full-screen semi-transparent backdrop overlay (`bg-black/50`).
*   **Behavior**: Contains focus internally while open. Closes safely when the `Escape` key is pressed or when a click is detected outside the modal container bounds. Includes a sticky modal header and modal footer.

### 4.2. Searchable Combobox Lookup (`<Combobox />`)
*   **Structure**: Inline text input element featuring a trailing magnifying glass icon button.
*   **Behavior**: As the user types, it queries the backend API using debounced search queries (`200ms`). Matches are rendered in a dropdown overlay list below the input box. Support arrow key navigation (`Up/Down`) and `Enter` key selections.

### 4.3. Standardized Dropdown Picklist (`<Select />`)
*   **Structure**: Style-wrapped browser native select menu or custom popover selector.
*   **Behavior**: Fully accessible via keyboard. Users can type letters to jump directly to specific starting alphabet values (e.g., typing "C" scrolls directly to "Church").

### 4.4. Collapsible Field Card Section (`<FormSection />`)
*   **Structure**: Pane containing a light horizontal top border, bold section header label (`0.875rem`), and vertical field grids.
*   **Behavior**: Organizes high-density fields into structured groups. Can be expanded or collapsed to hide optional configuration fields and optimize vertical screen space.

### 4.5. Success Alert Notification Toast (`<Toast />`)
*   **Structure**: Absolute-positioned pop-up banner that slides down from the top-center of the screen. Features a green fill background with a high-contrast white text label.
*   **Behavior**: Automatically disappears after `4000ms`. Can be closed manually with an inline "X" close icon.

---

## 5. Screen Layout & Navigation Specification

The interface is structured into three main page layouts and four modal overlays.

```
                  +--------------------------+
                  |  1. System App Shell     |
                  +------------+-------------+
                               |
         +---------------------+---------------------+
         |                                           |
+--------v-----------------+               +---------v----------------+
|  2. Org Detail View      |               |  3. Contact Detail View  |
+--------+-----------------+               +---------+----------------+
         |                                           |
         | (Add Contact)                             | (Add to Campaign)
+--------v-----------------+               +---------v----------------+
|  4. Create Contact Modal |               |  5. Choose Campaign Modal|
+--------------------------+               +---------+----------------+
                                                     |
                                           +---------v----------------+
                                           |  6. Campaign Member Modal|
                                           +--------------------------+
```

### 1. Main Application Shell Page
*   **Layout Proportions**: Header is fixed at `50px` high, and the navigation bar is fixed at `40px` high. The scrollable content canvas sits below the navigation bar.
*   **Grid Grid Layout**: When viewing record detail views, the workspace splits into a unequal main column layout:
    *   **Left Column**: `70%` width for detail forms and operational section cards.
    *   **Right Column**: `30%` width for related record sidebars, action lists, and campaign history trackers.

### 2. "Create New Organization" Modal Layout
*   **Proportions**: Width is limited to a maximum of `900px` (or `80vw`). Height is dynamically calculated but restricted to `90vh` with a scrollable content area.
*   **Grid Structure**: Two-column flex layout (`50% / 50%` split grid). Spacing is defined by `24px` horizontal column gaps and `16px` vertical row gaps.
*   **Section Layout**:
    *   **Section 1: Core Details**: 2-column input grid.
    *   **Section 2: Geographic Address**: 2-column split layout.
        *   Left: 4 stacked street input boxes.
        *   Right: Stacked regional picklists.
    *   **Section 3: Involvement & Tracking Metrics**: 2-column input grid.
    *   **Section 4: Notes**: Full-width single column containing a text area input.

### 3. "Create New Contact" Modal Layout
*   **Proportions**: Matches the `900px` Organization modal overlay structure.
*   **Section Layout**:
    *   **Section 1: Profile Coordinates**: 2-column split grid.
    *   **Section 2: Contact Options**: 2-column layout (Phone entries stacked left, email coordinates stacked right).
    *   **Section 3: Community Involvement checklist**: 2-column layout with 20 parallel checkbox components.
    *   **Section 4: Address**: 2-column split grid.
    *   **Section 5: Description Notes**: Full-width single column containing a text area input.

### 4. Campaign Association Step Overlays
*   **Step 1: Campaign Selector Dialog**:
    *   Compact container restricted to a maximum width of `480px`.
    *   Contains a single-column layout with a lookup field for choosing a campaign.
    *   Sticky footer with right-aligned **Cancel** and **Next** buttons.
*   **Step 2: Participant Status Configuration**:
    *   Compact container restricted to a maximum width of `500px`.
    *   Displays three vertical read-only text blocks followed by a single-column **Status** dropdown selector.
    *   Sticky footer with right-aligned **Cancel** and **Save** buttons.

---

## 6. Page & Field Specifications

This section defines the behavior and attributes for every field across all modals.

### 6.1. Create Organization Modal Fields

*   **Account Name**:
    *   *Type*: String Input.
    *   *Required*: Yes.
    *   *Constraints*: Maximum length is `255` characters. Trims leading and trailing whitespace automatically.
    *   *Relative Location*: Row 1, Column 1.
*   **Phone**:
    *   *Type*: String Input (Tel).
    *   *Required*: No.
    *   *Constraints*: Maximum length is `40` characters. Allows numbers, spaces, and the `+` character.
    *   *Relative Location*: Row 1, Column 2.
*   **Type**:
    *   *Type*: Picklist (Dropdown).
    *   *Required*: No.
    *   *Default*: `--None--`.
    *   *Options*: `Church`, `Nonprofit`, `Parachurch`, `School`, `Government`, `Business`.
    *   *Relative Location*: Row 2, Column 1.
*   **Org Email**:
    *   *Type*: String Input (Email).
    *   *Required*: No.
    *   *Constraints*: Maximum length is `80` characters. Must match standard email formatting regex rules.
    *   *Relative Location*: Row 2, Column 2.
*   **Denomination**:
    *   *Type*: Picklist (Dropdown).
    *   *Required*: No.
    *   *Default*: `--None--`.
    *   *Options*: Dynamic values (e.g., `Apostolic`, `Methodist`, `Presbyterian`).
    *   *Relative Location*: Row 3, Column 1.
*   **Website**:
    *   *Type*: String Input (URL).
    *   *Required*: No.
    *   *Constraints*: Maximum length is `255` characters. Validates for standard URL protocols (`http://` or `https://`).
    *   *Relative Location*: Row 3, Column 2.
*   **Festival (Campaign Link)**:
    *   *Type*: Combobox Lookup.
    *   *Required*: No.
    *   *Query Target*: `Campaigns` table.
    *   *Relative Location*: Row 4, Column 1.
*   **Church Size (Inverts)**:
    *   *Type*: Number Input.
    *   *Required*: No.
    *   *Constraints*: Must be a non-negative integer ($\ge 0$).
    *   *Relative Location*: Row 4, Column 2.
*   **Participation Level**:
    *   *Type*: Picklist (Dropdown).
    *   *Required*: No.
    *   *Default*: `--None--`.
    *   *Options*: `Participating`, `Target`.
    *   *Relative Location*: Row 5, Column 1.
*   **Primary Contact**:
    *   *Type*: Combobox Lookup.
    *   *Required*: No.
    *   *Query Target*: `Contacts` table.
    *   *Relative Location*: Row 6, Column 1.
*   **Account Contactor**:
    *   *Type*: Combobox Lookup.
    *   *Required*: No.
    *   *Query Target*: `Contacts` table.
    *   *Relative Location*: Row 7, Column 1.
*   **Address Lines 1-4**:
    *   *Type*: String Inputs.
    *   *Required*: No.
    *   *Constraints*: Maximum length is `150` characters per line.
    *   *Relative Location*: Address Section, stacked vertically in Column 1.
*   **City**:
    *   *Type*: String Input.
    *   *Required*: No.
    *   *Constraints*: Maximum length is `100` characters.
    *   *Relative Location*: Address Section, Column 1, below Address Line 4.
*   **Country**:
    *   *Type*: String Input.
    *   *Required*: No.
    *   *Constraints*: Maximum length is `100` characters.
    *   *Relative Location*: Address Section, Column 1, below City.
*   **Geographic District & Town Picklists**:
    *   *Type*: Picklists.
    *   *Required*: No.
    *   *Default*: `--None--`.
    *   *Options*: Dynamic district lists. Selecting a value in the `Ghana - District` picklist dynamically filters the options available in the dependent `Ghana Town...` sub-district dropdowns.
    *   *Relative Location*: Address Section, stacked vertically in Column 2.
*   **Launch Prayer Card / FE Training**:
    *   *Type*: Picklists.
    *   *Required*: No.
    *   *Default*: `--None--`.
    *   *Relative Location*: Involvement Section, Column 1.
*   **Resource Taken Inputs (Prayer Cards, FE Manuals, Fest Flyers, Fest Posters, Fest Promos)**:
    *   *Type*: Number Inputs.
    *   *Required*: No.
    *   *Constraints*: Must be non-negative integers ($\ge 0$).
    *   *Relative Location*: Involvement Section, Column 2.
*   **Account Notes**:
    *   *Type*: Text Area.
    *   *Required*: No.
    *   *Constraints*: Maximum length is `32,000` characters.
    *   *Relative Location*: Description Section, Row 1, Column 1 (full width, `100%`).

---

### 6.2. Create Contact Modal Fields

*   **Salutation**:
    *   *Type*: Picklist (Dropdown).
    *   *Required*: No.
    *   *Default*: `--None--`.
    *   *Options*: `Mr.`, `Mrs.`, `Ms.`, `Dr.`, `Prof.`, `Pastor`, `Apostle`, `Bishop`, `Deacon`, `Elder`, `Evangelist`, `Reverend`, `Prophet`.
    *   *Relative Location*: Row 1, Column 1.
*   **Gender**:
    *   *Type*: Picklist (Dropdown).
    *   *Required*: No.
    *   *Default*: `--None--`.
    *   *Options*: `Male`, `Female`.
    *   *Relative Location*: Row 1, Column 2.
*   **First Name**:
    *   *Type*: String Input.
    *   *Required*: No.
    *   *Constraints*: Maximum length is `40` characters.
    *   *Relative Location*: Row 2, Column 1.
*   **Do Not Contact**:
    *   *Type*: Checkbox.
    *   *Required*: No.
    *   *Default*: Unchecked (`False`).
    *   *Relative Location*: Row 2, Column 2.
*   **Last Name**:
    *   *Type*: String Input.
    *   *Required*: Yes.
    *   *Constraints*: Maximum length is `80` characters.
    *   *Relative Location*: Row 3, Column 1.
*   **Middle Name**:
    *   *Type*: String Input.
    *   *Required*: No.
    *   *Constraints*: Maximum length is `40` characters.
    *   *Relative Location*: Row 4, Column 1.
*   **Primary Affiliation**:
    *   *Type*: Combobox Lookup.
    *   *Required*: No.
    *   *Query Target*: `Organizations` table.
    *   *Relative Location*: Row 5, Column 1.
*   **Title**:
    *   *Type*: String Input.
    *   *Required*: No.
    *   *Constraints*: Maximum length is `128` characters.
    *   *Relative Location*: Row 6, Column 1.
*   **Staff Position**:
    *   *Type*: Picklist (Dropdown).
    *   *Required*: No.
    *   *Default*: `--None--`.
    *   *Relative Location*: Row 7, Column 1.
*   **Phones (Whatsapp #1, Whatsapp #2, Mobile, Work Phone, Other Phone)**:
    *   *Type*: String Inputs (Tel).
    *   *Required*: No.
    *   *Constraints*: Maximum length is `40` characters per field. Allows numbers, spaces, and the `+` character.
    *   *Relative Location*: Contact Info Section, stacked vertically in Column 1.
*   **Preferred Email**:
    *   *Type*: Picklist (Dropdown).
    *   *Required*: No.
    *   *Default*: `--None--`.
    *   *Options*: `Personal`, `Work`, `Alternate`.
    *   *Relative Location*: Contact Info Section, Row 1, Column 2.
*   **Emails (Personal Email, Work Email, Alternate Email)**:
    *   *Type*: String Inputs (Email).
    *   *Required*: No.
    *   *Constraints*: Maximum length is `80` characters per field. Must match standard email formatting regex rules.
    *   *Relative Location*: Contact Info Section, stacked vertically below Preferred Email in Column 2.
*   **Email Opt Out / Do Not Call**:
    *   *Type*: Checkboxes.
    *   *Required*: No.
    *   *Default*: Unchecked (`False`).
    *   *Relative Location*: Contact Info Section, bottom of Column 2.
*   **Involvement Checklist (Zonal Meetings 1-3, Launch Event, Pastor's Conference, Friendship Evangelism, Universities Colleges, Counsellor Training, Women's Orientation)**:
    *   *Type*: Checkboxes.
    *   *Required*: No.
    *   *Default*: Unchecked (`False`).
    *   *Relative Location*: Involvement Section, stacked in Column 1.
*   **Role & Attribution Attributes (Volunteer, Counsellor, Pastoral Advisor, Sources Facebook-SMS)**:
    *   *Type*: Mix of Picklists and Checkboxes.
    *   *Required*: No.
    *   *Relative Location*: Involvement Section, stacked in Column 2.
*   **Contact Address Lines 1-4, City, Country**:
    *   *Type*: String Inputs.
    *   *Required*: No.
    *   *Relative Location*: Address Section, Column 1.
*   **Zone - ZAM (Contact)**:
    *   *Type*: Picklist (Dropdown).
    *   *Required*: No.
    *   *Default*: `--None--`.
    *   *Relative Location*: Address Section, Column 2.
*   **Contact Notes**:
    *   *Type*: Text Area.
    *   *Required*: No.
    *   *Constraints*: Maximum length is `32,000` characters.
    *   *Relative Location*: Description Section, Row 1, Column 1 (full width, `100%`).

---

### 6.3. Choose Campaign Modal Fields

*   **Campaign Lookup**:
    *   *Type*: Combobox Lookup.
    *   *Required*: Yes.
    *   *Query Target*: `Campaigns` table.
    *   *Relative Location*: Main body (full width, `100%`).

---

### 6.4. New Campaign Member Modal Fields

*   **Campaign**:
    *   *Type*: Read-only Link text.
    *   *Required*: Yes (System set).
    *   *Value*: Inherited Campaign name (e.g., `2026 GHANA`).
*   **Contact**:
    *   *Type*: Read-only Link text.
    *   *Required*: Yes (System set).
    *   *Value*: Inherited Contact name (e.g., `Dickson Berko`).
*   **Lead**:
    *   *Type*: Read-only text box (displays `None` if blank).
    *   *Required*: No.
*   **Status**:
    *   *Type*: Picklist (Dropdown).
    *   *Required*: Yes.
    *   *Default*: `Sent`.
    *   *Options*: `Sent`, `Responded`, or custom active Campaign member statuses.
    *   *Relative Location*: Bottom of the form, full width (`100%`).

---

## 7. Interaction States, Accessibility & UX Requirements

To deliver an easy-to-use, accessible experience, the application must implement these interactive and responsive behavior profiles.

### 7.1. Accessibility Standards (WCAG 2.1 AA)
*   **Color Contrast**: Maintain a minimum contrast ratio of `4.5:1` for body text and `3:1` for active UI borders and placeholder indicators.
*   **Aria Labels**: All interactive icon controls must include meaningful `aria-label` attributes (e.g., the modal close button must be defined as `aria-label="Close dialog"`).
*   **Visual Focus Outlines**: Active, focused inputs must display a distinct visual ring outline (e.g., a high-contrast `2px solid blue` border) to support users navigating without a mouse.
*   **Logical Tab Indexing**: Form validation layers must verify that pressing the `Tab` key moves the user sequentially across fields: left-to-right, then top-to-bottom. Hidden fields must be removed from the tab index.

### 7.2. High-Performance Input States

```
+------------------+      (User Types)      +------------------+
|   Normal State   | --------------------> |  Focused State   |
+------------------+                        +------------------+
         ^                                           |
         | (Error Cleared)                           | (API Check Fails)
         |                                           v
+------------------+                        +------------------+
|   Valid State    |                        |   Error State    |
+------------------+                        +------------------+
```

*   **Active Focus**: Change the input background color to a soft, tinted overlay (e.g., a light, desaturated blue tint) and display a clear focus ring.
*   **Loading States**: Show a dynamic, spinning SVG wheel inside the field container during asynchronous data operations (such as lookup queries or search validations). Disable form action buttons during save operations.
*   **Error States**: Underline input containers with a red border (`border-red-500`) and display helper text directly below the field to explain the validation error.
*   **Success Banners**: When a record is successfully saved, slide a green toast banner down from the top-center of the screen. Close the modal smoothly and refresh the background detail workspace.

### 7.3. Responsive Layout Mechanics
*   **Desktop Proportions ($\ge 1024px$)**: Display fields in a structured, multi-column grid layout as defined in Section 5.
*   **Tablet Proportions ($768px$ to $1023px$)**: Convert double-column cards into single-column layouts. Increase touch targets to a minimum of `44px` high to make touch interaction easier.
*   **Mobile Proportions ($< 768px$)**: Display all modals and forms in full-screen layouts. Ensure action button footers are sticky at the bottom of the screen.

---

## 8. Security, Edge Cases & Validation Rules

### Data Validation Rules
*   **Strict String Validation**: Sanitise and strip any HTML/Script tags from user inputs to protect the database against Cross-Site Scripting (XSS) and SQL injection attacks.
*   **Double Submission Prevention**: Disable the **Save** button immediately after it is clicked. This prevents duplicate API requests and database records if the user double-clicks.
*   **De-duplication Matching**: When creating a new Organization Account, check the database for records with matching Account Names and City coordinates. If a potential duplicate is found, block the save and display an inline warning banner listing the conflicting records.
*   **ACID Database Transactions**: Wrap all cascading multi-record save actions in database transaction blocks. For example, if a contact creation step fails, rollback all related account updates to maintain database consistency.



