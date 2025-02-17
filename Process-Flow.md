# Process Flow for the Club Management System

## User Authentication & Access Control
- User logs in -> System verifies credentials -> Redirects user to appropriate dashboard based on role
  - User logs in with role P/VP -> Redirects to President & VP Dashboard
  - User logs in with role Secretary -> Redirects to Secretary dashboard
  - User logs in with role treasurer -> Redirects to treasury dashboard
  - User logs in with role PR Officer -> Redirects to PR dashboard
  - User logs in with role General Body -> Redirects to General Body Dashboard
  - User logs in with no role/no user in database -> error page (i.e. you do not have an account)
- User logs in -> Change application based off role

## President & Vice-President Flow
- View & Manage Tasks
  - Access Task manager -> View pending/completed tasks -> Add/Edit/Delete Tasks
  - Add Tasks -> Name task -> Assign to user/role -> Assign due date
- Track Attendance
  - View attendance reports -> Identify absent members
- Manage Member Feedback
  - Access Feedback & Suggestions page -> View Submissions -> Checkmark if looked at suggestion/feedback
- View Member Skills & Interests
  - Browser or filter members based on skills & Interets
- Give Achievements/Recognition
  - Assign achievements/recognition to memers -> update public recognition page

## Secretary Flow
- Track Meeting Attendance (This should be done first)
  - Access Attendance -> Mark present/absent members -> save attendance records
- Submit Meeting Minutes (Should be done second)
  - Fill out Minutes Form -> Generate .docx or .pdf -> store in S3 bucket
  - Lands in S3 Bucket -> Activate Lambda Script -> Auto-email to minutes@easternct.edu (not possible yet)
- Send emails to Club member (not possible yet)
  - Use email system to send bulk emails (meeting updatse, reminders, etc.)

## Treasurer Flow
- Manage Budget & Finances
  - View Budget Dashboard -> Trak available funds & expenses
- Track Upcoming Expenses
  - Add/Edit Recurring Subscriptions
  - System alerts if budget exceeds limits
