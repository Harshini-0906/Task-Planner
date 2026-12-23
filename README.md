Task Planner is an automated task management system built using n8n, Google Sheets, and Gmail.

It helps users create tasks, manage deadlines, receive automated reminders, view daily task summaries, and update task completion status.

The project consists of three independent automation workflows that work together to simplify everyday task management.
- Task Creation: Users can submit tasks through an n8n form. Task details are automatically stored in Google Sheets.
- Deadline Reminders: Automatically checks stored tasks and sends email reminders for approaching deadlines.
- Daily Task Summary: Generates and sends a daily summary of tasks.
- Task Status Update: Allows users to update their task status through a form.
- Email Notifications: Sends automated email notifications for task-related activities.
- Collects task details through an n8n form.
- Processes the submitted information.
- Stores tasks in Google Sheets.
- Sends a confirmation email.
- Uses a Schedule Trigger to execute automatically.
- Retrieves existing tasks from Google Sheets.
- Processes task information using JavaScript.
- Sends deadline reminder emails.
- Generates and sends daily task summaries.
- Collects task status updates through a form.
- Searches for the existing task in Google Sheets.
- Validates the task using an IF condition.
- Updates the task record.
- Sends an appropriate email notification.
- n8n – Workflow Automation
- Google Sheets – Task Storage
- Gmail – Email Notifications
- JavaScript – Task Processing
- JSON – Workflow Export and Import
```
n8n-task-planner/
│
├── 01_Task_Creation.json
├── 02_Deadline_Reminder_and_Daily_Summary.json
├── 03_Task_Status_Update.json
│
├── screenshots/
│
└── README.md
```
1. Download the required workflow JSON files.
2. Open your n8n instance.
3. Import each JSON file as a separate workflow.
4. Connect your Google Sheets account.
5. Configure your Gmail credentials.
6. Verify the Google Sheets references and form settings.
7. Test each workflow before activating it.
- An n8n account or self-hosted n8n instance.
- A Google account.
- Google Sheets access.
- Gmail access.
Note: Users must configure their own credentials and Google Sheets references before running the workflows.
This project demonstrates how workflow automation can simplify everyday task management by reducing manual work, organizing tasks, and providing timely notifications.

Built with n8n Automation.
