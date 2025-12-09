<!-- Shiva -->
2. **Import Workflow** – Create a new workflow in n8n and import `workflow.json`.
3. **Configure Credentials** – Connect Google account in:
- **Append row in sheet** node.
- **Create an event** node.
4. **Link to Sheet/Calendar** – Select your Google Sheet & Calendar in their respective nodes.
5. **Activate Workflow** – Switch to **Active** and copy the **Production URL** from the Webhook node.

---

### 2️⃣ Set up the Vapi Assistant

1. **Create Assistant** in Vapi.
2. **Configure Model** – Select **GPT-4o** and paste the full system prompt for *Riley*.
3. **Create Tool:**
- Name: `scheduleAppointment`
- Type: API Request
- **Server URL:** Paste n8n Production URL.
- Add all 8 required parameters as strings:
  - `fullName`
  - `dateOfBirth`
  - `phone`
  - `appointmentType`
  - `provider`
  - `dateTime`
  - `symptoms`
  - `urgency`
4. **Assign Phone Number** – Purchase or assign a number to the assistant in the **Phone Numbers** section.

---

### 3️⃣ Testing

1. **Call the Vapi Number** – Go through the conversational flow to book an appointment.  
2. **Verify Google Sheets** – Check if the row was appended with the correct details.  
3. **Verify Google Calendar** – Confirm that the appointment event was created.  
4. **Debug if Needed** – If something fails:
- Check **n8n execution logs**.
- Adjust node mappings based on actual Vapi JSON payload.

---

## 📄 License
This project is released under the MIT License.

