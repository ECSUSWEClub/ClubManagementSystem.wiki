# Database Plan

## Tables Needed (primary keys are unique ids) (26 Tables):
### Users
> This table is used to capture info from members/users. This will contain sensitive data that pertains to the user. The fields used for this table are below:
- first_name (VARCHAR)
- last_name (VARCHAR)
- member_username (VARCHAR)
- discord_username (VARCHAR)
- github_username CARVHAR
- email (VARCHAR)
- role (Foriegn Key with Roles Table)
- password (VARCHAR) (encrypted)
- data_joined (DATE)
- active (boolean)
- Foreign Key to Club Table (Semester + Year)
### Roles
> This table contains information about the club's different roles
 - Role Name (VARCHAR)
 - Role Description (VARCHAR)
### Club
> This table is used to capture info on the current club 'season', each season is basically the semester and year since people sometimes are able to be there for one semester, but not the next. As well as being able to have the current project since the current project could be different for each 'season'
- Semester (VARCHAR)
- Year (INT)
- Project Title (VARCHAR)
- Project Description (VARCHAR)
- Repository Link (VARCHAR)
### Email List
> This table is used to see who is a part of our email list, and for what club 'season' As well as other important emails for other tasks. The fields used for this table are below:
- Foreign Key to Users Table (email)
- Foreign Key to Club Table (Semester + Year)
- Subscribed (boolean)
### Events
> This table is used to capture info on current, future, and past dates. 
 - Event Name (VARCHAR)
 - Event Description (VARCHAR)
 - Event Date (DATE)
### Documentation
> This table is used to capture info on documentation.
 - Documentation Title (VARCHAR)
 - Date Created (DATE)
 - Category (VARCHAR) (i.e. resource, tutorial, etc.)
 - Created By (Foreign Key to Users)
 - Last Edited By (Foreign Key to Users NULL)
### Documentation Sections
> This table is used to capture info on sections for documentation. This is primarily used with the Documentation table to give it more a modular way.
 - Documentation (Foreign Key with Documentation Table)
 - Section Title (VARCHAR)
 - Section Text (VARCHAR)
### Minutes
> This table is used to capture the minutes info based on the meeting. This will hold info for what minutes the meeting was for, and as well as a link to where the document is located in.
 - Meeting Date (Foreign Key with Meeting Table)
 - Minutes location (VARCHAR) *This is the location as to where the document has been stored at in the S3*
 - Emailed (BOOLEAN) *This is to say whether or not the minutes have been emailed, and if not then mark as false*
### Motions
> This table is used to capture any motions that were done in the club
 - Motion Number (INT)
 - Motion Title (VARCHAR)
 - Meeting Date (Foreign Key with Meeting Table)
 - Agreed (INT)
 - Disagree (INT)
 - Neutral (INT)
 - Minutes (Foreign Keywith Minute Table)
### Alumni
> This table is used to capture info on Alumni. This will have the user information if they're an alumni or not
 - Member (Foreign Key with Users Table)
 - Email *Different from school email* (VARCHAR)
 - Phone Number (INT NULL)
 - Date Left/Graduated (DATE)
### Achievements
> This table will contain achievements of users that will be given by the E-Board
 - Member (Foreign Key with Users Table)
 - Achievement Title (VARCHAR)
 - Achievement Description (VARCHAR)
 - Date Given (DATE)
 - Given By (Foreign Key with Users Table *E-Board*)
### Recognition
> This table will contain recognition of users that will be given by the E-Board
 - Member (Foreign Key with Users Table)
 - Recognition Title (VARCHAR)
 - Recognition Description (VARCHAR)
 - Date Given (DATE)
 - Given By (Foreign Key with Users Table *E-Board*) 
### Member Skills
> This table will contain skills of members within the club
 - Member (Foreign Key with Users Table)
 - Skills (ARRAY[])
### Interests
> This table will contain interets of members within the club
 - Member (Foreign Key with Users Table)
 - Interests (Array[])
### Tasks
> This table will contain info on tasks that need to be done, and can be assigned to people, or entire roles. People will be able to check their tasks, and mark it as complete
 - Task Name (VARCHAR)
 - Task Description (VARCHAR NULL)
 - Assigned To User (Foreign Key with Users NULL)
 - Assigned To Role (Foreign Key with Role Table Null)
 - Task Created Date (DATE)
 - Task Completion Date (DATE NULL)
 - Completed (BOOLEAN)
### GitHub Tasks
> This table will contain info on tasks that need to be done in GitHub. This may not be possible, or it may be possible, but not sure how it will be done. This is a table that is not required, but an idea if we can find a way to get it working
 - Ticket Name (VARCHAR)
 - Ticket Description (VARCHAR)
 - Assigned to User (Foreign Key with Users NULL)
 - Issue Number (INT)
 - Issue Link (VARCHAR)
 - Issue Milestone (VARCHAR)
 - Issue Progress (VARCHAR)
### Attendance
> This table will track attendance of people in the club
### Suggestions
> This table will contain suggestions from members within the club
 - Suggestion Title (VARCHAR)
 - Suggestion Description (VARCHAR)
 - Created By (VARCHAR DEFAULT NULL)
 - Date Created (DATE)
 - Checked (BOOLEAN)
### Feedback
> This table will contain feedback from members within the club
 - Feedback Title (VARCHAR)
 - Feedback Description (VARCHAR)
 - Created By (VARCHAR DEFAULT NULL)
 - Date Created (DATE)
 - Checked (BOOLEAN)
### Recommendations
> This table will contain recommendations from members within the club
 - Feedback Title (VARCHAR)
 - Feedback Description (VARCHAR)
 - Created By (VARCHAR DEFAULT NULL)
 - Date Created (DATE)
 - Checked (BOOLEAN)
### Budget
> This table will contain budget information for the club
- Month (VARCHAR)
- Year (VARCHAR)
- Current Budget (INT)
- Club (Foreign Key with Club Table)
### Transaction History
> This table will contain recent and past transactions made by the club, as well as what motion it was passed under.
 - Trasanaction Title (VARCHAR)
 - Transaction Description (VARCHAR)
 - Price (INT)
 - Motion (Foreign Key with Motion Table)
 - Date Paid (DATE)
 - Invoice Location (VARCHAR)
### Dues/Subscriptions
> This table will contain any subscriptions/dues that are owed from the club that will be shown in the budget
 - Subscription Title (VARCHAR)
 - Subscription Description (VARCHAR)
 - Motion (Foreign Key with Motion Table)
 - First Time Date (DATE)
 - Next Pay Date (DATE)
 - Price (INT)
 - Yearly (BOOLEAN NULL)
 - Monthly (BOOLEAN NULL)
 - Weekly (BOOLEAN NULL)
 - Daily (BOOLEAN NULL)
### Surveys
> This table will contain info on surveys that have been created, and as well as how many people answered
 - Survery Title (VARCHAR)
 - Survey Description (VARCHAR)
 - Amount Answered (INT)
### Survey Questions
> This table will contain survey questions based off the survey that was given
 - Survey (Foreign Key with Surveys Table)
 - Survey Question (VARCHAR)
 - Question Type (VARCHAR/CHOICE)
### Meeting
> This table will contain info on meetings based on when it was held, where, and how many were in attendance.