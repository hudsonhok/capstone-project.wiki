Required: :open_book:, Desired: :briefcase:, Aspirational :chart_with_upwards_trend:

# General Requirements

1. The application will be deployed to Digital Ocean. :open_book:  
    1.1 The application will utilize Fly.io's automated Postgre database management system. :briefcase:  
2. The application will integrate LinkedIn into its capabilities, with ideally LinkedIn profile information embedding and profile sharing. :briefcase:  
3. All data/records will be kept in the PostgreSQL database.  :open_book:

# Account Creation/Log-In 

4. Users shall be able to create an account. :open_book:  
    4.1 Users will provide their email, phone number, username, password when creating an account. :open_book:  
    4.2 Users can also provide their employee ID and department ID if applicable. :open_book:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.1 Depending on employee ID/job position, users can gain special permissions/restrictions in regards to discussion and performance capabilities. :briefcase:  
    4.3 User can upload a profile picture. :briefcase:   
    [See Sign-In Screen](https://github.com/SCCapstone/logic-terrors/assets/137818573/6ddb5ea5-1078-4d8f-8115-7a32ad6c724c)
5. Users shall be able to log-in. :open_book:  
    5.1 Users will provide their username and password when logging in. :open_book:  
    [See Log-In Screen](https://github.com/SCCapstone/logic-terrors/assets/77293019/f8b05b6b-5788-4e7b-9d08-07dc06ce2cfd)
6. Users shall be able to sign out of their accounts. :open_book:  
    [See Sign-out Screen](https://github.com/SCCapstone/logic-terrors/assets/90016653/707fe914-d3dd-4763-adf7-302db3c0eab9)  
7. Account information will be stored in the application's PostgreSQL database. :open_book:  

# Password Reset  
8. Users shall be able to change their password. :briefcase:  
   8.1 Users will supply account information to the application. :briefcase:  
   8.2 The application will then verify the user's account information and identity through a security question. :briefcase:  
   8.3 Users will then be prompted to change their password. :briefcase:  
   [See Forget Password Screen 1](https://github.com/SCCapstone/logic-terrors/assets/137818573/c46f7192-90f5-48a3-a6f1-bde685644213)  
   [See Forget Password Screen 2](https://github.com/SCCapstone/logic-terrors/assets/137818573/26dd524f-a63b-483a-b9aa-286767561148)

# User Profile
9. Users shall be able to access their user profile. :open_book:    
10. Users shall be able to edit the aspects of their User Profile, including the name, job title, supervising manager, office location, department, email address, and phone number. :open_book:    
   10.1 Users shall be able to change their profile picture. :briefcase:  
11. Users shall be able to schedule a meeting with another user when on their profile :briefcase:   
12. Users shall be able to message another user when on their profile page. :briefcase:  
[See User Profile Screen](https://github.com/SCCapstone/logic-terrors/assets/90016653/91d07cb7-396c-4aa4-a2ae-df03029a52ed)
# Navigation Bar/Side Menu
13. The user shall be able to navigate the application through the navigation bar. :open_book:  
   13.1 The navigation bar will be accessible on each screen of the application.  :open_book:  
   13.2 Users shall be able to access the calendar, messages, user profile, and the side menu from the navigation bar. :open_book:  
14. The user shall be able to navigate the application through the side menu. :open_book:    
   14.1 The side menu will be accessible on each screen of the application. :open_book:    
   14.2 Users shall be able to access the calendar, messages, tasks, performance, setting and sign out functionality from the side menu. :open_book:  
   [See Navigation Bar/Side Menu Screen](https://github.com/SCCapstone/logic-terrors/assets/90016653/be56e077-1c17-4a4f-82d4-4ec655fdb192)

# Discussions
15. Users shall be able to view discussions that they are a part of. :open_book:  
[See Discussions Screen 1](https://github.com/SCCapstone/logic-terrors/assets/137818573/d779d362-088c-4861-bb48-b47541f7ae01)
16. Users shall be able to create discussions. :open_book:  
[See Discussions Screen 2](https://github.com/SCCapstone/logic-terrors/assets/137818573/3b957b31-a33a-42e8-a7e6-b7254f772dfe)
17. Users shall be able to add or remove people from the discussions. :briefcase:  
   17.1 Users are able to remove people only from discussions that the user themselves has created. :briefcase:  

# Tasks
18. Users shall be able to create projects and assign tasks to them.  :open_book:  
   18.1 Users shall be able to create tasks using the titles, due dates, and team members of the tasks.  :open_book:    
   18.2 Users shall be able to edit task content. :open_book:     
   18.3 Users shall be able to delete tasks.  :open_book:    
   18.4 Users shall be able to mark tasks as complete/not complete.  :open_book:    
   18.5 Users shall be able to search for tasks using a search bar.  :open_book:    
   [See Tasks Screen](https://github.com/SCCapstone/logic-terrors/assets/77293019/31af3a26-ff2b-4811-ba2e-e7fe3eb29123)

# Calendar
19. Users shall be able to oversee their events through the calendar.  :open_book:   
   [See Calendar Screen](https://github.com/SCCapstone/logic-terrors/assets/89327292/68a604d7-e5ac-4136-9848-11b71731bf5a)   
   19.1 Users shall be able to view events through the calendar. :open_book:     
   19.2 Users shall be able to create events as a meeting or deadline. :open_book:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19.2.1 If creating a meeting, users will specify the meeting description, participants, start time, and end time.  :open_book:  
[See Meeting Screen](https://github.com/SCCapstone/logic-terrors/assets/89327292/2efc0ac6-f62d-4aaf-9a2b-aea07e98ada6)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;19.2.2 If creating a deadline, users will specify the deadline title, description, participants, end time, and importance/urgency. :open_book:  
[See Deadline Screen](https://github.com/SCCapstone/logic-terrors/assets/89327292/264b31c7-a9e1-4604-ac9c-1593108acd47)   
   19.3 Users shall be able to cancel events. :open_book:   
   [See Cancel Event Screen](https://github.com/SCCapstone/logic-terrors/assets/89327292/cd9a5eb8-c10e-46e6-ac8f-fe7c63f3b0e7)  
   19.4 Users shall be able to theme their meetings by color. :chart_with_upwards_trend:  
   19.5 Users shall be able to set a theme/color for specific event scenarios. :chart_with_upwards_trend:  

# Settings  
18. Users shall be able to access the settings.  :open_book:     
    [See Settings Screen](https://github.com/SCCapstone/logic-terrors/assets/90016653/b216bbeb-c339-4897-a529-a6636dc3686b)      
19. Users shall be able to change their account settings.  :open_book:  
    19.1 Users shall be able to edit their user profile.  :open_book:    
    19.2 Users shall be able to change their username.   :briefcase:  
    19.3 Users shall be able to change their password.  :briefcase:  
    [See Account Settings Screen](https://github.com/SCCapstone/logic-terrors/assets/77293019/e611fda6-475b-4228-8e52-822598987195)  
20. Users shall be able to change their notification settings.  :open_book:    
    20.1 Users shall be able to disable/enable notifications.  :open_book:  
    20.2 The User should be able to receive notifications how they have specified. :briefcase:  
    20.3 Users shall be able to select the specific topics that they are notified about. :briefcase:    
    20.4 Users shall be able to select how they want to be notified.  :briefcase:   
    20.5 Users shall be able to receive notifications within the web application. :briefcase:  
    20.6 Users shall be able to receive notifications outside of the web application. :chart_with_upwards_trend:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20.6.1 Users shall be able to receive notifications via email.  :chart_with_upwards_trend:  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;20.6.2 Users shall be able to receive notifications via SMS.  :chart_with_upwards_trend:  
    [See Notification Settings Screen](https://github.com/SCCapstone/logic-terrors/assets/90016653/2accfad8-0c56-4ecf-a6e1-d7460a76209b)      
21. Users shall be able to access the Help and Support information.  :open_book:   
    [See Help and Support Screen](https://github.com/SCCapstone/logic-terrors/assets/90016653/1a2e1c0f-3463-49b1-b81e-ca498785556a)  
22. Users shall be able to read the Privacy Policy agreement. :open_book:  
    [See Privacy Policy Screen](https://github.com/SCCapstone/logic-terrors/assets/137818573/bcb6a1e6-80f6-4acb-a4f9-0df37ccfc660)
23. Users shall be able to read the About Us information.  :open_book:  
    [See About Us Screen](https://github.com/SCCapstone/logic-terrors/assets/77293019/add5d0ba-516b-4a00-a8f6-5b2c28f848fa)
24. Users shall be able to enable/disable a "Dark Mode" appearance setting of the application.  :chart_with_upwards_trend:   
    [See Appearance Screen](https://github.com/SCCapstone/logic-terrors/assets/90016653/2fba0a0b-7de1-41ff-a2e2-16344906ff66)  
# Performance
25. Users shall be able to view information that measures their project team's performance.  :briefcase:  
    [View Performance & Statistics Screen](https://github.com/SCCapstone/logic-terrors/assets/70230861/772f4ee1-db86-4060-b11a-59faa4e67c4d)  
    25.1 Users shall be able to view the number of tasks completed, the number of tasks completed compared to what is expected, and the percentage of tasks completed on time of a particular team member.  :briefcase:  
    25.2 Users shall be able to view a line chart that plots the expected number of tasks completed over time and the actual number.  :briefcase:  
    [See Performance Screen](https://github.com/SCCapstone/logic-terrors/assets/70230861/1809ceb9-5fd1-46f1-b914-8bb4605762db)     
    25.3 Users shall be able to view the overall percentage of tasks completed and meetings attended by team members. :briefcase:   
    25.4 Users shall be able to view the number of completed tasks, uncompleted tasks, tasks completed on time, tasks completed late, meetings attended, and meetings missed of a particular team member. :briefcase:  
[See Attendance Screen](https://github.com/SCCapstone/logic-terrors/assets/70230861/aa8e23ab-93a9-4d13-a61f-e2a4d796faea)  
[See Employee Attendance Overview Screen](https://github.com/SCCapstone/logic-terrors/assets/137818573/49941801-f115-4cbb-9f1c-e77fcb28be50)  
 
