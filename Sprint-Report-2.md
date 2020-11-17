**Author** Harshani Aitharaju

**Date** 11/16/2020

**1 Communication: How did your team communicate and interact during this sprint?**

**Quantitative evaluation:** 5-(very effectively&productively)

**1.2.1.forms of communications:** We communicated over slack, zoom and i-messages for discussion about the project. 

**1.2.2 frequency:** We spoke 7-8 times in this week

**1.2.3 time estimates for work you've done together:** 15-16 hours

**2 Work Assignments:** What did your team do this sprint?

**Quantitative evaluation: 2.1 Give a measure of overall task completion relative to the Actionable Plan (%):** 10

**Qualitative evaluation 2.2 Include your team plan from previous sprint (not applicable for sprint 1)**
Generating fake data using Faker and load data to database

**2.3 Briefly describe the tasks and team member work assignments.** 

Harshani's work done for Sprint 2:
* updated models to add/delete some fields
* created views.py to add logic to import data from excel
* Created urls.py to navigate to import_file page
* created template for import_file page
* Created Fake data to generate and load into db
* tested app for Heroku deployment

Snehitha's work done for Sprint 2:
* Modified settings.py to point to postgres db
* Created Student,Internship and InternshipAssignment models
* Created base.html and home.html page
* Created navigation-bar and added import button in the nav-link
* Checked and fixed pylint errors for sprint-2 code
* Deployed the project to Heroku

**2.4 Reflect on:**

**2.4.1 what went as planned**: 

We planned to load the data to database from the excel file and generate and load fake data using faker.
Everthing went well as planned. 

**2.4.2 what had to change and why:** 
we did not change or modify anything from what we planned.

**2.4.3 what is missing from full task completion (if applicable)** :
We completed the assigned task


**3 Problems**

**3.1 What impediments/difficulties/problems did the team encounter?**
* Student_id was not generating as planned, when we deleted the student records it auto increments from the old student id.
* Sometimes when we delete the tables from the database and rerun the migrations, the tables are never created again, we had to switch to a new db.
* Had some challenges in Heroku deployment with certain packages in requirements.txt


**3.2 What's the source/cause of the problem?** 
* We are not sure why the student-id is not generating properly
* Heroku deployment issues was due to installing unwanted packages.

**3.2 What decisions did the team make to address the problem**. 
* We decided to ask the professor in next class.
* We deleted the unwanted and unused packages which are in requirements.txt

**4 Next Sprint Actionable Plan: What tasks does your team plan for the coming sprint?**
* Implement the login and signup feature and also read data from database

**4.1 Briefly describe time-bound, specific tasks to be assigned to team members.**
* login and signup-Snehitha
* Read data from db- Harshani

We will change according to the tasks assigned for Sprint - 3

**4.2 Name the work products that will evidence the team members' expected work.**

GitHub will be the best evidence for our work, different attributes like wiki, issues,project board,commits and pull requests are great identiifers of how much effort was put for this sprint-2. 

Heroku Deployment URL:
[https://agile-island-64831.herokuapp.com/](https://agile-island-64831.herokuapp.com/)