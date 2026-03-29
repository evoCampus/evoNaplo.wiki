# General Usage
- Users can register and log in with credentials/google auth
# Dashboards

## Admin Dashboard

- The admin shall be able to add/update/delete students, mentors, teams, projects and semesters.
- The admin shall be able to import data from XLS.
- The admin shall be able to export data to XLS (queried list with selectable fields).
- The admin shall be able to see all students, mentors, teams, projects and semesters easily.
- The admin shall be able to search all students, mentors, teams, projects and semesters easily.

## Mentor Dashboard

- The mentor shall be able to see all teams, projects and semesters they are assigned to easily.
- The mentor shall be able to see all students who are assigned to their teams.
- The mentor shall be able to update the weekly meetings with attendance and notes.

# Data Import

## Student Data Import

- The admin shall be able to upload an XLS file that is generated from the Google Forms form.
- The admin shall be able to import all the fields from the Google Forms form.
- The admin shall be able to edit the imported data before saving.
- The admin shall be able to save the imported and edited entries to the database.
- The imported data shall contain:
  - contact information
  - current state of their studies
  - evoCampus related information:
    - if this is their first semester in evoCampus
    - personal goals for the current evoCampus semester
    - if they want to stay with the current team/project

# Stored Data

## Student Data

- The application shall store the following information about students:
  - contact information: name, email address, phone number
  - current state of their studies: university programme, current semester
  - evoCampus related information:
    - if this is their first semester in evoCampus
    - personal goals for the current evoCampus semester
    - evoCampus scholarship state
      - have they applied?
      - do they have an active scholarship?
      - for how long they have the scholarship?
    - internship state
      - have they applied?
      - are they currently an intern?
    - are they a working student?
      - for how long?
    - if they want to stay with the current team/project 
  
## Mentor Data

- The application shall store the following information about mentors:
  - contact information: name, email address, phone number
  - mentor profile in ppt format
  - teams, projects
  - semesters number, whether he is active currently

## Team Data

- The application shall store the following information about teams:
  - mentors
  - students
  - date and time of weekly meetings
  - attendance

## Project Data

- The application shall store the following information about projects:
  - name
  - short description
  - project links: GitHub, Trello, Figma
  - teams

# Entity pages
- Entitys' (student, mentor, project, teams, semester) data shall be displayed in a conspicuous way.