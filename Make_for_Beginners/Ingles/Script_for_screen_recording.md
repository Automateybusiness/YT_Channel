# VIDEO #03 — Screen Recording Checklist
**Make.com for Beginners: Build Your First Automation in 20 Minutes**

---

## PRE-RECORDING SETUP

### Accounts to create / prepare (use clean test accounts — NOT personal accounts)
- [ ] Create a fresh Gmail account: e.g. automateyb.demo@gmail.com
- [ ] Create a fresh Google Drive (same Google account as Gmail)
- [ ] Create a fresh Make.com account using the demo Gmail
- [ ] Create a fresh ClickUp account (free plan)
- [ ] Have a REST client ready for webhook testing: use Hoppscotch (hoppscotch.io) — free, browser-based
- [ ] Prepare a PDF or image file to use as a test email attachment

### Browser setup
- [ ] Use Chrome in a clean profile (no bookmarks bar visible, no extensions visible)
- [ ] Set zoom to 100% or 110% for readability
- [ ] Hide bookmarks bar: View → Always show bookmarks bar → OFF
- [ ] Open tabs in advance: Make.com, Gmail, Google Drive, ClickUp, Hoppscotch
- [ ] Resolution: 1920×1080 minimum

### Screen recording settings
- [ ] Record at 1920×1080 (or 2560×1440 for 4K export)
- [ ] Frame rate: 60fps
- [ ] Cursor: use a large, visible cursor (enable in system accessibility settings or use Cursor Highlighter app)
- [ ] Disable notifications: Do Not Disturb ON
- [ ] Close all irrelevant apps and browser tabs before recording

---

## SECTION 1 — HOOK RECORDING (0:00–1:00)

### Shot 1: Running scenario (pre-record this, it will be shown first)
- [ ] In Make.com, have Scenario 1 (Gmail → Drive) already built and tested
- [ ] Click "Run once" and screen-record the execution: show modules lighting up green, data flowing
- [ ] Zoom in on the green checkmark and "1 bundle processed" indicators
- [ ] Record at a slow, deliberate pace — editor will speed up or slow down in post

### Shot 2: Gmail inbox with attachment email
- [ ] Send yourself a test email with a PDF attachment to the demo Gmail account
- [ ] Open Gmail and show the inbox with this email visible, unread
- [ ] Hover over the email to show attachment icon/preview

### Shot 3: Scenario 2 running (pre-record)
- [ ] Have Scenario 2 (Webhook → ClickUp + Gmail) already built
- [ ] Trigger it with a test form submission and screen-record execution
- [ ] Show the parallel branches both lighting up green

---

## SECTION 2 — MAKE.COM VS ZAPIER (1:00–3:00)

- [ ] Navigate to make.com — show homepage (log out first if needed so it's the public homepage)
- [ ] Navigate to make.com/pricing — highlight the Free plan: 1,000 ops/month
- [ ] Open a new tab — go to zapier.com/pricing — highlight the Free plan: 100 tasks/month
- [ ] Return to Make.com pricing — have both tabs open for side-by-side comparison if doing split screen

### Make scenario complexity demo
- [ ] Have a pre-built complex Make scenario open (can be from Templates — search "Marketing" or "E-commerce" to find a multi-branch scenario)
- [ ] Show it briefly — don't explain it, just show the visual complexity to contrast with Zapier's linear style

---

## SECTION 3 — ACCOUNT CREATION & INTERFACE TOUR (3:00–6:00)

- [ ] Go to make.com homepage
- [ ] Click "Get started free" — show the sign-up form (can use a second demo account, or show the already-signed-in state after sign-up)
- [ ] Show the Make.com dashboard:
  - [ ] Left sidebar: Scenarios, Templates, Connections, Webhooks, Data Stores, Keys
  - [ ] Hover slowly over each item
- [ ] Click "Scenarios" in the left sidebar
- [ ] Show empty scenarios list
- [ ] Click blue "Create a new scenario" button
- [ ] Show the blank scenario canvas:
  - [ ] Point cursor at the center "?" circle
  - [ ] Hover to show tooltip if available
- [ ] Click the center circle — show the app search panel
- [ ] Type "Gmail" — show Gmail appearing in the search results
- [ ] Press Escape — return to blank canvas

---

## SECTION 4 — AUTOMATION 1: GMAIL → GOOGLE DRIVE (6:00–13:00)

### Step 1: Add Gmail Watch Emails trigger
- [ ] Click the center circle on the canvas
- [ ] App search panel opens — type "Gmail"
- [ ] Click the Gmail icon
- [ ] From the module list, scroll to and click "Watch Emails"
- [ ] Connection modal appears — click "Add"
- [ ] Google OAuth screen opens — sign in with demo Gmail — click Allow
- [ ] Back in Make — Watch Emails settings panel:
  - [ ] Folder: select INBOX from the dropdown
  - [ ] Criteria: All mail
  - [ ] Maximum number of results: type "1"
  - [ ] Has attachments: set to Yes (may be in a filter or a dedicated field)
- [ ] Click OK
- [ ] Show the Gmail module now on the canvas

### Step 2: Add Google Drive Upload a File action
- [ ] Hover over the Gmail module — the small "+" icon appears on the right side
- [ ] Click "+"
- [ ] App search panel opens — type "Google Drive"
- [ ] Click Google Drive icon
- [ ] From module list, click "Upload a File"
- [ ] Connection modal — click "Add"
- [ ] Google OAuth for Drive — click Allow
- [ ] Upload a File settings:
  - [ ] Click "File Name" field — left-side mapping panel appears
  - [ ] Expand "Attachments" node — click "Name"
  - [ ] Show the mapped variable appearing in the File Name field (it will look like a purple/blue pill: Attachments[].Name)
  - [ ] Click "Data" field — map Attachments > Data
  - [ ] Click folder picker — navigate to "Email Attachments" folder (create it if not there)
- [ ] Click OK
- [ ] Show the two-module scenario on canvas

### Step 3: Test the scenario
- [ ] Before running: send a test email with a PDF attachment to the demo Gmail account from another email
- [ ] Wait for it to arrive — confirm it's in the inbox
- [ ] Back in Make — click "Run once" button (bottom left, looks like a play button with "Run once" label)
- [ ] Show the scenario executing:
  - [ ] Gmail module: spinning → green checkmark → "1 bundle"
  - [ ] Drive module: spinning → green checkmark → "1 bundle"
- [ ] Click the Gmail module bubble — show the inspection panel on the right:
  - [ ] Show email metadata: from, subject, date
  - [ ] Show attachment details: name, size, MIME type
- [ ] Click the Google Drive module bubble — show:
  - [ ] File name
  - [ ] File ID (the Drive ID)
  - [ ] Folder ID

### Step 4: Verify in Google Drive
- [ ] Open a new tab — go to drive.google.com
- [ ] Navigate to "Email Attachments" folder
- [ ] Show the uploaded file sitting there with its original filename
- [ ] Optional: click the file to show it opens correctly

### Step 5: Activate the scenario
- [ ] Return to the Make scenario editor
- [ ] Find the ON/OFF toggle at the bottom left (next to "Run once")
- [ ] Click to turn it ON — it changes color (blue or green) and shows "ON"
- [ ] Optionally show the scheduling settings (the clock icon) to confirm it runs every 15 minutes on free plan

---

## SECTION 5 — MID-VIDEO CTA (13:00–13:30)
- [ ] No new screen recording needed for this section — use a static screen or the scenario canvas as background
- [ ] Overlay the text card: "10 Make.com Templates — $47 — Link in Description"

---

## SECTION 6 — AUTOMATION 2: CONTACT FORM → CLICKUP + EMAIL (13:30–20:30)

### Step 1: Create new scenario + Webhook trigger
- [ ] From the Make dashboard, click "Create a new scenario"
- [ ] Blank canvas — click the center circle
- [ ] Search "Webhooks" — click Webhooks app
- [ ] Click "Custom webhook" from the list
- [ ] Connection not needed (webhooks are native) — just click "Add" to create a webhook
- [ ] Name dialog: type "Contact Form" — click Save
- [ ] Show the generated webhook URL — highlight it — click Copy button

### Step 2: Send test data to the webhook
- [ ] Open a new tab — go to hoppscotch.io
- [ ] Set method to POST
- [ ] Paste the webhook URL into the URL bar
- [ ] Click "Body" tab — set body type to JSON
- [ ] Type this test payload:
  ```json
  {
    "name": "Sarah Johnson",
    "email": "sarah@example.com",
    "message": "Hi, I'm interested in your services. Can we schedule a call?"
  }
  ```
- [ ] Click Send
- [ ] Hoppscotch shows "200 OK" or "Accepted"

### Step 3: Confirm Make received the test data
- [ ] Return to Make tab
- [ ] The Webhooks module now shows: "Successfully determined" with a green indicator
- [ ] Click OK to close the module settings

### Step 4: Add ClickUp Create a Task
- [ ] Hover over the Webhooks module — click "+" on its right edge
- [ ] Search "ClickUp" — click ClickUp app
- [ ] Click "Create a Task"
- [ ] Click "Add" to connect ClickUp account — OAuth flow — click Allow
- [ ] Create a Task settings:
  - [ ] Workspace: select your ClickUp workspace from dropdown
  - [ ] Space: select a space
  - [ ] List: select "New Leads" (create this list in ClickUp first if needed)
  - [ ] Name field: click inside it — left-side panel shows webhook data fields
    - Type "Follow up: " first (literal text)
    - Then click "name" from the webhook fields to insert the variable
    - Result shows: "Follow up: {{1.name}}" or similar
  - [ ] Description field: click inside
    - Type "Email: " — map webhook > email
    - Press Enter for new line
    - Type "Message: " — map webhook > message
  - [ ] Due Date field: click inside — switch to formula mode
    - Enter: formatDate(addDays(now; 1); "YYYY-MM-DD")
    - OR if Make uses different syntax: {{formatDate(addDays(now; 1); "YYYY-MM-DD")}}
- [ ] Click OK

### Step 5: Add Gmail Send an Email (parallel branch)
- [ ] IMPORTANT: Click "+" on the WEBHOOKS MODULE — NOT on the ClickUp module
  - This creates a second branch from the same trigger
- [ ] App panel opens — search "Gmail" — click Gmail
- [ ] Click "Send an Email"
- [ ] Gmail is already connected — no need to re-authenticate
- [ ] Send an Email settings:
  - [ ] To: click field — map webhook > email
  - [ ] Subject: type "Thanks for reaching out — I'll follow up soon!"
  - [ ] Content type: Text or HTML (your choice)
  - [ ] Body: type the welcome message template below, inserting the name variable:
    ```
    Hi [map: webhook > name],

    Thank you so much for reaching out! I've received your message and I'll be back in touch within 24 hours.

    Looking forward to connecting with you!

    Best,
    [Your Name]
    ```
- [ ] Click OK

### Step 6: Test Automation 2 end to end
- [ ] Show the full scenario canvas: Webhook → (branch 1) ClickUp + (branch 2) Gmail
- [ ] Click "Run once"
- [ ] Go to Hoppscotch and send the test payload again
- [ ] Return to Make — watch all three modules light up green
- [ ] Click each module to show its output data
- [ ] Open new tab → ClickUp → New Leads list → show the created task with correct name, description, due date
- [ ] Open new tab → Gmail → Sent → show the outgoing welcome email with the correct recipient and name in body

### Step 7: Activate Scenario 2
- [ ] Return to Make scenario editor
- [ ] Toggle to ON

### Final dashboard shot
- [ ] Return to Make dashboard / Scenarios list
- [ ] Show both scenarios listed as ACTIVE (green status indicator)
- [ ] Pan cursor over both to highlight them

---

## SECTION 7 — OUTRO (20:30–22:00)
- [ ] Show the Make dashboard with both active scenarios as background
- [ ] No new interactions needed — this is a voice-over section
- [ ] Optional: show the template pack landing page briefly when mentioning the $47 offer
- [ ] End with the outro screen (add in post-production)

---

## POST-RECORDING CHECKLIST
- [ ] Review footage — confirm all mapping steps are clearly visible (zoom in during editing if needed)
- [ ] Add zoom-in annotations at key moments: webhook URL, formula fields, the branching step
- [ ] Add text overlays for all [TEXTO EN PANTALLA] callouts in the script
- [ ] Add chapter markers matching the description timestamps
- [ ] Blur or replace: any real email addresses, real names, any account-specific IDs
- [ ] Add lower thirds for affiliate links when mentioned in voiceover
- [ ] Thumbnail: design using Make.com logo + "BEGINNERS" tag + automation flow graphic

---

## NOTES FOR EDITOR
- The branching step in Section 6 Step 5 is the most complex visual moment — consider adding a callout annotation with text: "Click here — NOT on ClickUp" pointing to the Webhooks module "+" button
- The data mapping panel is key — zoom in whenever variables are being mapped so viewers can see the purple/blue variable pills clearly
- For the formula in the Due Date field — add a freeze frame or slow motion for 2 seconds so viewers can read it
- The final canvas shot showing two parallel branches is a hero visual — linger on it for 3–4 seconds before the test run
