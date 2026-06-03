# Video #08 — Screen Recording Script (English)
# All three platforms demo the SAME automation for fair comparison:
# Form Trigger → Google Sheets (Add Row) → Slack (Send Message) → Gmail (Send Email)

---

## PRE-RECORDING SETUP

Before recording any platform, prepare:

- [ ] A Google Sheet named "Leads — Video Demo" with columns: Name | Email | Company | Date
- [ ] A Slack workspace and a channel named #new-leads
- [ ] A Gmail account connected and ready
- [ ] A simple test payload: { "name": "Alex Carter", "email": "alex@example.com", "company": "Carter Media" }
- [ ] Browser: Chrome, zoom at 110%, no personal bookmarks visible
- [ ] Screen resolution: 1920x1080
- [ ] Record each platform in a separate session — do not switch between tabs mid-recording

---

## PLATFORM 1 — N8N

### What to open:
- n8n cloud dashboard: https://app.n8n.cloud
- Or local instance: http://localhost:5678

### What to build:
**Workflow name:** "Lead Capture Demo — Video #08"

**Step-by-step screens to show:**

1. **Dashboard** — Show the main n8n canvas screen. Click "New Workflow."
2. **Add Webhook node** — Search "Webhook" in node panel. Add it. Set Method to POST. Copy the Test URL. Highlight it clearly for viewer.
3. **Add Google Sheets node** — Search "Google Sheets." Add it. Connect OAuth. Select the spreadsheet "Leads — Video Demo." Set Operation to "Append Row." Map fields manually:
   - Name → {{ $json.name }}
   - Email → {{ $json.email }}
   - Company → {{ $json.company }}
   - Date → {{ $now }}
   Show the expression editor clearly — zoom into the {{ }} syntax.
4. **Add Slack node** — Search "Slack." Connect OAuth. Set Resource: Message. Set Channel: #new-leads. Compose message:
   "New lead received: {{ $json.name }} from {{ $('Webhook').item.json.company }}"
   Zoom into the expression to show how field referencing works.
5. **Add Gmail node** — Search "Gmail." Connect OAuth. Set Operation: Send. Fill:
   - To: {{ $json.email }}
   - Subject: "Welcome, {{ $json.name }}!"
   - Body: "Hi {{ $json.name }}, thanks for your interest. We'll be in touch shortly."
6. **Run test** — Click "Test Workflow." Send test POST request using a browser or Postman. Show all nodes turning green. Show the output panel for each node.
7. **Final view** — Zoom out to show full workflow with all 4 nodes connected and green.

### Key moments to zoom into:
- The expression editor when building Slack message
- All 4 nodes green after successful test
- The output data panel showing real field values

---

## PLATFORM 2 — MAKE (Make dot com)

### What to open:
- Make dashboard: https://make.com/en/login
- Log in, go to Scenarios

### What to build:
**Scenario name:** "Lead Capture Demo — Video #08"

**Step-by-step screens to show:**

1. **Dashboard** — Show the Make scenarios page. Click "Create a new scenario."
2. **Add Webhooks module** — Click the "+" center bubble. Search "Webhooks." Select "Custom Webhook." Click "Add." Copy the webhook URL. Highlight it.
3. **Determine structure** — Click "Re-determine data structure." Send test POST with the test payload. Show Make parsing the fields automatically.
4. **Add Google Sheets module** — Click "+" after Webhooks. Search "Google Sheets." Select "Add a Row." Connect Google account. Select "Leads — Video Demo" spreadsheet. Map fields using Make's click-to-insert method:
   - Name: click from Webhooks data
   - Email: click from Webhooks data
   - Company: click from Webhooks data
   Zoom in to show the visual mapping panel.
5. **Add Slack module** — Click "+" after Google Sheets. Search "Slack." Select "Create a Message." Set Channel: #new-leads. Compose message by clicking fields from Webhooks data. Show the field selector panel.
6. **Add Gmail module** — Click "+" after Slack. Search "Gmail." Select "Send an Email." Fill:
   - To: click email field from Webhooks
   - Subject: compose with name field
   - Content: compose personalized message
7. **Run scenario** — Click "Run once." Send test POST. Watch all 4 modules light up green in left-to-right sequence. Show the execution log.
8. **Final view** — Show the complete circular scenario with all 4 modules connected. Zoom out to full view.

### Key moments to zoom into:
- The point-and-click field mapping (contrast with n8n expressions)
- Modules lighting up green in sequence during test run
- The execution log showing data flow

---

## PLATFORM 3 — ZAPIER

### What to open:
- Zapier dashboard: https://zapier.com/app/dashboard

### What to build:
**Zap name:** "Lead Capture Demo — Video #08"

**Step-by-step screens to show:**

1. **Dashboard** — Show Zapier home. Click "Create Zap."
2. **Add Trigger: Webhooks by Zapier** — Search "Webhooks by Zapier." Select "Catch Hook." Click "Continue." Copy the webhook URL. Highlight it.
3. **Test trigger** — Send test POST with payload. Show Zapier finding the test record and displaying the field values. Highlight how Zapier shows real data in the dropdown.
4. **Add Action 1: Google Sheets** — Click "+" Add Step. Search "Google Sheets." Select "Create Spreadsheet Row." Connect account. Select sheet "Leads — Video Demo." Map fields:
   - Name: select from Webhooks dropdown
   - Email: select from Webhooks dropdown
   - Company: select from Webhooks dropdown
   Show the clean dropdown UI — note contrast with n8n expressions.
5. **Add Action 2: Slack** — Click "+" Add Step. Search "Slack." Select "Send Channel Message." Set channel: #new-leads. Build message by clicking fields from Webhooks trigger data.
6. **Add Action 3: Gmail** — Click "+" Add Step. Search "Gmail." Select "Send Email." Fill fields using Webhooks trigger data.
7. **Test each step** — Show Zapier testing each individual action step-by-step with green checkmarks.
8. **Publish Zap** — Click "Publish." Show the Zap status turning "On."
9. **Final view** — Show the published Zap with all steps listed vertically with checkmarks.

### Key moments to zoom into:
- The wizard-style step-by-step UI (note how guided it is vs. the other platforms)
- The field dropdown showing real test data values
- The individual step testing (unique to Zapier)
- The final published Zap view

---

## POST-RECORDING: COMPARISON TABLE SCREEN

- [ ] Show the comparison table as a full-screen graphic (see Script.md Section 3)
- [ ] Highlight each row as it's discussed in voiceover
- [ ] Transition: table dissolve to talking head for final recommendations

---

## EDITING NOTES

- Use split-screen when discussing differences between platforms (e.g., n8n expressions vs. Make click mapping)
- Color-code platform labels: n8n = orange, Make = purple, Zapier = orange/red (use their brand colors)
- Add timing counter overlay when building each workflow to show time comparison
- n8n build time target: ~12 min (speed up to show key moments)
- Make build time target: ~8 min
- Zapier build time target: ~6 min
- Final rendered demo segments per platform: keep each to 3–3.5 minutes of screen time

---
*End of Screen Recording Script — Video #08*
