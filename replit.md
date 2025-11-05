# Email Sender for Replit

## Overview
A Flask-based web application for sending bulk emails via the SparkPost API. This application provides a simple web interface for sending mass emails to a list of recipients using customizable HTML templates.

**Current State**: Fully functional with Reply-To feature, ready for use
**Last Updated**: November 4, 2025

## Project Architecture

### Technology Stack
- **Backend**: Python 3.11 with Flask 2.3.3
- **Email Service**: SparkPost API (sparkpost 1.3.10)
- **Frontend**: Simple HTML/CSS/JavaScript interface
- **Server**: Flask development server on port 5000

### File Structure
```
email-sender-replit/
├── main.py              # Flask server with email sending logic
├── template.html        # HTML email template
├── recipients.txt       # List of email recipients (one per line)
├── requirements.txt     # Python dependencies
├── templates/
│   └── index.html      # Web interface
├── DEPLOYMENT_GUIDE.md  # Deployment instructions
├── README.md           # Project documentation
└── replit.md          # This file
```

### Key Components
1. **Web Interface** (`templates/index.html`): Form for entering sender info, reply-to address, subject, and display name
2. **Email Template** (`template.html`): Customizable HTML template for the email body
3. **Recipients List** (`recipients.txt`): Plain text file with one email per line
4. **Flask Server** (`main.py`): Handles web requests and sends emails via SparkPost API

## Configuration

### Required Secrets
The application requires the following secret to be configured in Replit Secrets:
- `SPARKPOST_API_KEY`: Your SparkPost API key (get from https://sparkpost.com)

### Workflow
- **Name**: flask-server
- **Command**: `python main.py`
- **Port**: 5000
- **Output**: webview

## Recent Changes
- **2025-11-04**: Added Reply-To feature
  - Added optional Reply-To email field in the web interface
  - Updated backend to handle reply_to parameter
  - Configured SparkPost to use reply_to header when sending emails
  - Replies from recipients now go to the specified reply-to address instead of sender
  - Added globe background image to the web interface
- **2025-10-31**: Migration from Resend to SparkPost API
  - Replaced Resend API with SparkPost Python library (sparkpost 1.3.10)
  - Updated all code to use SPARKPOST_API_KEY environment variable
  - Modified email sending logic to use SparkPost transmission API
  - Updated all documentation (README, DEPLOYMENT_GUIDE, templates)
  - Test email changed from onboarding@resend.dev to sandbox@sparkpostbox.com
- **2025-10-31**: Initial setup for Replit environment
  - Installed Python 3.11 and dependencies (Flask 2.3.3, requests 2.31.0, gunicorn 23.0.0)
  - Updated port from 8080 to 5000 for Replit compatibility
  - Added cache control headers to prevent caching issues
  - Created workflow for Flask server
  - Added .gitignore for Python project

## User Preferences
None specified yet.

## How to Use

### Setup
1. Configure `SPARKPOST_API_KEY` in Replit Secrets
2. Edit `recipients.txt` to add email addresses (one per line)
3. Customize `template.html` if needed

### Running
1. Click the "Run" button - the Flask server will start automatically
2. The web interface will open in the webview
3. Enter your details:
   - **Display Name** (optional): Name shown to recipients
   - **Sender Email** (required): The email address appearing as sender
   - **Reply-To Email** (optional): Where replies will be sent (if different from sender)
   - **Subject** (required): Email subject line
4. Click "Execute Transmission" to send emails

### Customization
- **Recipients**: Edit `recipients.txt` - one email per line
- **Email Template**: Edit `template.html` - full HTML customization
- **From Email**: Must be verified in SparkPost or use `sandbox@sparkpostbox.com` for testing

## Important Notes
- The application REQUIRES `SPARKPOST_API_KEY` to be configured in Secrets
- Cache control headers prevent browser caching of updates
- Server binds to 0.0.0.0:5000 for Replit compatibility
- Use verified email addresses or SparkPost's test email for sending
