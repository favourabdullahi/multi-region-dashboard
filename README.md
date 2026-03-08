Multi-Region AWS Dashboard

 Project Overview
A cloud infrastructure project built with Terraform to connect, manage, and monitor AWS resources across multiple regions. This project demonstrates real-world DevOps practices including Infrastructure as Code (IaC), version control, and cloud security best practices.

 Tools & Technologies
- AWS CLI v2
- Terraform v1.0+
- Git & GitHub
- VS Code

 What I Built
- Configured AWS CLI and connected it to my AWS account
- Written Terraform configuration files (.tf) to verify AWS connectivity
- Retrieved AWS Account ID programmatically using Terraform
- Created a .gitignore to protect sensitive credentials from being pushed to GitHub
- Initialized Git repository and pushed project to GitHub

Project Structure
multi-region-dashboard/
├── test.tf              # Terraform config to verify AWS connection
├── .gitignore           # Protects sensitive files
├── main.tf              # Main Terraform configuration
└── README.md            # Project documentation

 Progress Tracker
- [x] Day 1 - Project setup, AWS + Terraform connected, Git initialized
- [ ] Day 2 - Coming soon...

 Author
Favour Abdullahi
GitHub: https://github.com/favourabdullahi
Save with Ctrl+S then close Notepad.

Step 2 — Stage all your files
cmdgit add .
Step 3 — Commit with a message
cmdgit commit -m "Add README and project setup files"
Step 4 — Create repo on GitHub

Go to github.com
Click "+" → "New repository"
Name it exactly: multi-region-dashboard
Don't tick any checkboxes
Click "Create repository"

Step 5 — Link and push to GitHub
cmdgit remote add origin https://github.com/favourabdullahi/multi-region-dashboard.git
cmdgit branch -M main
cmdgit push -u origin main
Step 6 — Verify
Go to https://github.com/favourabdullahi/multi-region-dashboard in your browser — you should see all your files and the README displayed! 🎉
Share any errors that come up and I'll help you fix them!where can i find notepad.readme8:32 PMYou don't need to find it — the command creates and opens it for you! Just run this in your CMD:
cmdnotepad README.md
Since README.md already exists in your folder, it will open it directly in Notepad. Then just:

Select all existing text with Ctrl+A
Delete it
Paste the new README content I gave you
Save with Ctrl+S
Close Notepad

That's it!