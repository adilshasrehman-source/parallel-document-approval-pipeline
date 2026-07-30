# Parallel Document Approval Pipeline

## 🎯 Purpose
The primary purpose of this flow is to automate the review and routing of newly uploaded documents. Instead of manually emailing a document to stakeholders and waiting for replies, this flow automatically detects the file, identifies who needs to review it, sends out actionable approval cards, and automatically archives the document to a designated folder upon approval.

## 🧠 Architectural Logic (Bypassing the "For Each" Loop)
The core architectural logic of this specific flow is built to handle **Parallel Approvals** (multiple reviewers at the exact same time) without triggering Power Automate's default "For each" loop. 

It achieves this by taking an array (a list of multiple reviewer emails), stripping out the excess data, and joining them into a single line of text. It also incorporates a "Delay" mechanism to allow users a brief window to assign reviewers *after* uploading the file, rather than requiring the data upfront.

## 🔀 Flow Diagram

```mermaid
graph TD
    A[File Created<br>SharePoint/Teams Trigger] --> B[Delay<br>Buffer for Tagging]
    B --> C[(Get File Properties<br>Refresh Metadata)]
    C --> D[Select<br>Isolate Reviewer Emails]
    D --> E[Join<br>Bind as Semicolon String]
    E --> F{Condition 1: Safety Gate<br>Are Emails Assigned?}
    F -- False / Blank --> G[Terminate Flow]
    F -- True / Populated --> H[Start and Wait for Approval<br>Simultaneous Routing]
    H --> I{Condition 2: Outcome Check<br>Is it Approved?}
    I -- True / Approved --> J[(Get File Metadata<br>Capture ETag)]
    J --> K[Move File<br>Relocate to Approved Repository]
    K --> L[Post Message in Teams<br>Notify Stakeholders]
```

## 🛠️ Step-by-Step Breakdown

### 1. Trigger & Initial Buffer
* **When a file is created (properties only):** This starts the flow the moment a new document is uploaded to the designated SharePoint or Teams folder. It retrieves the metadata (name, author, timestamps) but not the heavy file content itself.
* **Delay:** Pauses the flow immediately after the file is uploaded (typically for 1 minute). This provides a buffer for the user to go into the Teams/SharePoint column and manually tag the required reviewers before the flow continues.

### 2. Data Retrieval & Formatting
* **Get file properties:** Because the flow was paused, the initial trigger data is now outdated. This step "refreshes" the data, looking at the file again to capture the specific reviewer names that were just tagged during the delay window.
* **Select:** The reviewer data pulled from SharePoint is complex (it includes names, IDs, profile pictures, etc.). This step filters that heavy data array and plucks out *only* the email addresses of the reviewers.
* **Join:** Takes the isolated email addresses from the "Select" step and binds them together into a single text string separated by semicolons (e.g., `person1@company.com; person2@company.com`). This specific formatting is what prevents the flow from creating an unwanted "For each" loop.

### 3. The Safety Gate
* **Condition 1:** Checks if the output from the "Join" step is completely blank. If no one was assigned during the delay window, the flow will stop. If emails are present, it proceeds.

### 4. Parallel Approval Routing
* **Start and wait for an approval:** Generates an interactive Approval Card and sends it to all the formatted emails simultaneously. The flow goes into a suspended state until the required stakeholders click "Approve" or "Reject".
* **Condition 2 (The Outcome Check):** Once the approval process concludes, this condition evaluates the result, checking if the overall outcome was "Approve".

### 5. Archiving & Notification
* **Get file metadata:** Retrieves the most current, raw backend data about the file (like its ETag or secure identifier) required to move the file without causing a locked-file error.
* **Move file:** Physically relocates the approved document from the "Pending" folder into the "Approved" folder, keeping the workspace organized.
* **Post message in a chat or channel:** Sends an automated message to the relevant Teams channel or the original uploader, confirming that the document was successfully reviewed, approved, and relocated.

## 💼 Business Impact
* **Accelerated Deal Velocity:** By sending approvals to multiple stakeholders simultaneously rather than sequentially, the time it takes to finalize external-facing documents (like sales decks or proposals) is drastically reduced.
* **Elimination of Administrative Drag:** Removes the manual effort of chasing down approvals via email pings, manually updating spreadsheets, and dragging-and-dropping files between folders.
* **Compliance and Auditability:** Every approval is logged in the Power Automate history with timestamps and specific comments, providing a clear audit trail of who approved a document and when.
* **Error Reduction:** The automated folder routing ensures that unapproved drafts are never accidentally sent to clients, as only verified files make it to the "Approved" repository.
