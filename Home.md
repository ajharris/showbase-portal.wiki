Showbase is designed to streamline the planning, scheduling, execution, and debrief of technical event production. It aims to offer a more cohesive and efficient workflow compared to traditional methods like email, Excel, and PDFs. The platform reduces redundant work, consolidates all relevant information for event staff, and ultimately creates a less stressful work environment for everyone involved.

## Sections:
- [Getting Started](./Getting-Started.md)
- [Feature Guides](./Feature-Guides.md)
- [Workflows](./Workflows.md)
- [Technical Documentation](./Technical-Documentation.md)
- [FAQ & Troubleshooting](./FAQ-Troubleshooting.md)
- [Contributing](./Contributing.md)

---

# Getting Started
This guide will help you set up Showbase for development and use.

## Installation
- **Clone the repository**: `git clone <repository-url>`
- **Install dependencies**: `pip install -r requirements.txt`
- **Run the app**: `flask run`

## Initial Setup
- [ ] Create an admin account
- [ ] Configure event settings

---

# Feature Guides
Detailed breakdowns of Showbase features.

## Managing Location Data
Explanation of how to manage and edit location data within the Showbase app.

## Editing Role Capabilities
Admins can modify role capabilities for workers by following these steps.

---

# Workflows
How to use Showbase in daily operations for event production.

### Planning Phase
- Setting up an event and adding staff
- Managing schedules

### Running an Event
- Real-time coordination using Showbase
- Tracking progress

### Debriefing
- Capturing feedback
- Analyzing event data

---

# Technical Documentation
This section covers the technical aspects of the Showbase application.

## Architecture Overview
- **Front-end**: HTML and Flask
- **Back-end**: Python, Flask
- **Database**: PostgreSQL

## API Documentation
[Link to API documentation](./API.md)

## Database Schema
Details about tables, relationships, and key fields.

---

# FAQ & Troubleshooting
### Common Issues:
1. **App not starting**: Check if Flask is properly configured.
2. **Database errors**: Ensure the database is running.

### Debugging Tips:
- Check logs for errors using `heroku logs --tail`
- Verify environment variables.

---

# Contributing
We welcome contributions to Showbase! Follow these steps to get involved.

### How to Contribute:
1. Fork the repository
2. Create a new branch: `git checkout -b feature-branch`
3. Submit a pull request.

### Coding Guidelines:
- Follow PEP8 for Python code
- Ensure all new code is properly tested

---