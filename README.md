# Application Tracker

CSC 381 / CSC 481 capstone project for Kenneth Hendricks, Trajan Womack, and Mohamad Ghazia.

A web app where students keep track of their internship and job applications in one place: status, deadlines and reminders, contacts, interviews, and the documents they sent for each position. Users enter their own data; there are no job-site integrations.

## Planned stack

- Pages: Jinja templates with HTML, Bootstrap, and a little JavaScript
- Back end: Flask, Flask-Login, WTForms
- Database: SQLite with SQLAlchemy
- Uploads: PDF and DOCX only, stored in an uploads folder with the path saved in the database

## Sprints (Spring 2027)

20 stories, 52 points. Full details are on our Trello board.

- Sprint 1 (12 points): accounts, adding, editing, and listing applications, status, job posting details
- Sprint 2 (19 points): contacts, interviews, document upload and download, company page, account settings
- Sprint 3 (21 points): dashboard, reminders, filter, sort, and search, notes, status history, archive

## Running it

Once there is code:

```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
flask run
```
