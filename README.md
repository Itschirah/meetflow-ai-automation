# 🤖 MeetFlow AI: From Meetings to Meaningful Action

An AI-powered meeting follow-up automation built with **Make.com**. It turns meeting transcripts into structured reports and sends follow-up emails to participants automatically.

![MeetFlow AI overview](images/meetflow-explainer.png)

🔗 [View the Make.com scenario](https://eu1.make.com/public/shared-scenario/LBlIxkPS2Q6/meet-flow-ai)

## 🎯 The problem
Many meetings end without documented decisions, clear owners for tasks, or timely follow-up. That leads to missed tasks, weak accountability and communication gaps.

## 💡 The solution
MeetFlow AI combines AI with workflow automation. Someone submits the meeting details and transcript through a Google Form. The system analyses the transcript, produces a summary, key decisions and action items, saves the report, and emails it to everyone who needs it.

## 🛠️ Tools
| Tool | Purpose |
|---|---|
| Google Forms | Collects meeting details and the transcript |
| Google Sheets | Stores submissions and the generated reports |
| Make.com | Connects the services and runs the workflow |
| Make AI Toolkit | Analyses the transcript and writes the report and email |
| Text Parser | Extracts individual email addresses from the recipient field |
| Gmail | Sends the follow-up emails |

## ⚙️ How it works
![Make.com scenario](images/scenario.png)

1. **Google Sheets, Watch New Rows:** detects a new form submission and starts the automation.
2. **Make AI Toolkit, Meeting Analysis:** generates a summary, key decisions, action items with owners and deadlines where given, and a follow-up email draft.
3. **Google Sheets, Add a Row:** saves the report with the meeting information.
4. **Make AI Toolkit, Email Formatting:** turns the email draft into HTML.
5. **Text Parser, Email Extraction:** pulls each recipient address out of the recipient field, so several people can be emailed.
6. **Gmail, Send an Email:** sends the formatted follow-up to every recipient.

The scenario is set to check for new submissions every 15 minutes. I switched the schedule off after testing to save my Make.com credits, and it can be switched back on at any time.

## 📥 Input: the Google Form
![Google Form](images/google-form.png)

## 📊 Output: the AI-generated report
![Generated report](images/generated-report.png)

## ✉️ Output: the follow-up email
![Follow-up email, part 1](images/follow-up-email-1.png)
![Follow-up email, part 2](images/follow-up-email-2.png)

## ✅ Testing
I tested it with a sample meeting and transcript submitted through the form. The test confirmed that:
- the submission appeared in Google Sheets and triggered the automation
- the AI generated the meeting report and it was saved to the reports sheet
- the email was formatted in HTML
- three recipient addresses were extracted
- Gmail delivered the follow-up to all three recipients

![Successful run](images/successful-run.png)

## 🚧 Limitations and next steps
- Save the summary, decisions, action items and email into separate spreadsheet columns
- Add email address validation
- Prevent duplicate submissions
- Send an alert when a module fails
- Connect a calendar or task tool to track action items
- Improve the report format so it is easier to search

## 👩🏾‍💻 Author
**Chinaza Deborah Emerengini**, 
Data Analyst
[LinkedIn](https://www.linkedin.com/in/chinaza-deborah-emerengini/) • [X](https://x.com/ItsChirah)
