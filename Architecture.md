# General Architecture

1. This will be a web application written in Python and JavaScript. We will be using React for building the front-end and Django for the back-end. We will using PostgreSQL's database for cloud data and records.

2. The package/build manager that we will use is pip/npm.

3. Everyone will be doing full-stack development for the project.   
   Rebecca: Calendar, Notification Settings  
   Carson:  User Profile, User Accounts/Account Settings, Navigation Bar/Side Menu  
   Hudson:  Sign-up/Log-in, User Accounts/Account Settings, Tasks  
   Mario:   Performance, Analysis, Settings Information Pages  
   Devon:   Discussions, Password Reset  

# Web-app Specifics
## 1. Deployment
The application will be deployed to DigitalOcean. DigitalOcean's automated PostgreSQL database management system will be used.

## 2. VMs or Containers?
The deployment platform mentioned, DigitalOcean, has a virtual machine-based hosting service called Droplets. It uses virtual machines for deployment.

## 3. SPA, Traditional, or Mixed Application?
SPA; This application type is more robust, providing a greater interactive user experience as they load content dynamically without full page refreshes.

## 4. URLs
* [https://workplace-wise-27kxy.ondigitalocean.app/#/login](https://github.com/SCCapstone/logic-terrors/assets/77293019/f8b05b6b-5788-4e7b-9d08-07dc06ce2cfd) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Login Screen
* [https://workplace-wise-27kxy.ondigitalocean.app/#/register](https://github.com/SCCapstone/logic-terrors/assets/137818573/6ddb5ea5-1078-4d8f-8115-7a32ad6c724c)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Sign-Up Screen
* [https://workplace-wise-27kxy.ondigitalocean.app/#/](https://github.com/SCCapstone/logic-terrors/assets/70230861/a00a0232-0c4e-4010-8897-a05be39da998)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Home Screen
* [https://workplace-wise-27kxy.ondigitalocean.app/#/profile/](https://github.com/SCCapstone/logic-terrors/assets/90016653/91d07cb7-396c-4aa4-a2ae-df03029a52ed)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; User Profile Screen
* [https://workplace-wise-27kxy.ondigitalocean.app/#/discussions/](https://github.com/SCCapstone/logic-terrors/assets/137818573/d779d362-088c-4861-bb48-b47541f7ae01)
&nbsp;&nbsp;&nbsp;&nbsp; Discussions Screen
* [https://workplace-wise-27kxy.ondigitalocean.app/#/messages/:discussionId](https://github.com/SCCapstone/logic-terrors/assets/137818573/2af8bd90-cc8b-4ba8-8372-8c511d2f7ece)&nbsp;&nbsp;&nbsp;&nbsp; Messages Screen
* [https://workplace-wise-27kxy.ondigitalocean.app/#/tasks/](https://github.com/SCCapstone/logic-terrors/assets/77293019/31af3a26-ff2b-4811-ba2e-e7fe3eb29123)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Task Management Screen
* [https://workplace-wise-27kxy.ondigitalocean.app/#/calendar/](https://github.com/SCCapstone/logic-terrors/assets/89327292/68a604d7-e5ac-4136-9848-11b71731bf5a)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Calendar Screen
* [https://workplace-wise-27kxy.ondigitalocean.app/#/settings/](https://github.com/SCCapstone/logic-terrors/assets/90016653/b216bbeb-c339-4897-a529-a6636dc3686b)
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; User Settings Screen  
[https://workplace-wise-27kxy.ondigitalocean.app/#/settings/account](https://github.com/SCCapstone/logic-terrors/assets/77293019/e611fda6-475b-4228-8e52-822598987195)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  Account Settings Screen  
[https://workplace-wise-27kxy.ondigitalocean.app/#/settings/notifications](https://github.com/SCCapstone/logic-terrors/assets/90016653/2accfad8-0c56-4ecf-a6e1-d7460a76209b)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Notification Settings Screen             
[https://workplace-wise-27kxy.ondigitalocean.app/#/settings/help](https://github.com/SCCapstone/logic-terrors/assets/90016653/1a2e1c0f-3463-49b1-b81e-ca498785556a)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Help/Support Screen     
[https://workplace-wise-27kxy.ondigitalocean.app/#/settings/privacy](https://github.com/SCCapstone/logic-terrors/assets/137818573/bcb6a1e6-80f6-4acb-a4f9-0df37ccfc660)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;   Privacy Policy Screen       
[https://workplace-wise-27kxy.ondigitalocean.app/#/settings/about](https://github.com/SCCapstone/logic-terrors/assets/77293019/add5d0ba-516b-4a00-a8f6-5b2c28f848fa)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  About Us Screen        
* [https://workplace-wise-27kxy.ondigitalocean.app/#/performance/](https://github.com/SCCapstone/logic-terrors/assets/70230861/772f4ee1-db86-4060-b11a-59faa4e67c4d)&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Performance Metrics Screen  

## 5. REST API
<table style="margin-left: auto; margin-right: auto;" border="1" cellspacing="1" cellpadding="1">
	<tbody>
		<tr>
			<td><p><span style="font-weight: 400;">URL</span></p></td>
			<td><p><span style="font-weight: 400;">Request Type</span></p></td>
			<td><p><span style="font-weight: 400;">Description</span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">/api/register</span></p></td>
			<td><p><span style="font-weight: 400;">POST</span></p></td>
			<td><p><span style="font-weight: 400;">Create a user account</span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">/api/login</span></p></td>
			<td><p><span style="font-weight: 400;">POST</span></p></td>
			<td><p><span style="font-weight: 400;">User login</span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">/api/user-info/</span></p></td>
			<td><p><span style="font-weight: 400;">GET</span></p></td>
			<td><p><span style="font-weight: 400;">Retrieve user information</span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">/api/update-user/</span></p></td>
			<td><p><span style="font-weight: 400;">PUT</span></p></td>
			<td><p><span style="font-weight: 400;">Updates user information</span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">/api/discussions/</span></p></td>
			<td><p><span style="font-weight: 400;">GET, POST</span></p></td>
			<td><p><span style="font-weight: 400;">Create, edit, and list discussions</span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">/api/messages/{id}</span></p></td>
			<td><p><span style="font-weight: 400;">GET, PUT, POST</span></p></td>
			<td><p><span style="font-weight: 400;">Create and get messages</span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">/api/tasks/{id}</span></p></td>
			<td><p><span style="font-weight: 400;">GET, POST, PUT, DELETE</span></p></td>
			<td><p><span style="font-weight: 400;">Manage tasks</span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">/api/calendar/events/{id}</span></p></td>
			<td><p><span style="font-weight: 400;">GET, POST, PUT, DELETE</span></p></td>
			<td><p><span style="font-weight: 400;">Manage calendar events</span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">/api/settings</span></p></td>
			<td><p><span style="font-weight: 400;">GET, PUT</span></p></td>
			<td><p><span style="font-weight: 400;">Access and modify user settings</span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">/api/performance</span></p></td>
			<td><p><span style="font-weight: 400;">GET</span></p></td>
			<td><p><span style="font-weight: 400;">Retrieve performance data</span></p></td>
		</tr>
	</tbody>
</table>

## 6. Views

### Account Creation
![registration](https://github.com/SCCapstone/logic-terrors/assets/77293019/84627841-2d7f-4244-ac28-ca3b0c8cf2ae)

RegistrationForm
* Functional component allowing the user to provide input to the fields provided as well as upload a profile image to create an account (or cancel which takes the user back to the login screen)

### Log-In
![login](https://github.com/SCCapstone/logic-terrors/assets/77293019/48c38d88-1119-47d8-b017-aca4c96fb613)

LoginForm
* Functional component that takes the inputs Username and Password from the user: A valid login takes the user to the home page but an invalid yields an error
* Includes a link to create an account or reset the user’s password

### Password Reset

![Forgot Password](https://github.com/SCCapstone/logic-terrors/assets/137818573/ea3b0752-64f3-47c2-99ea-ce9f8c889efd)

ResetPasswordOneForm
* Functional component that will take alternate authentication information from the user
* Includes a button to cancel

![Set](https://github.com/SCCapstone/logic-terrors/assets/89327292/45f5e6b7-a7a1-487f-b7f9-96f04d73c019)

SetNewPasswordForm
* Functional component that allows the user to reset their password
* Includes a button to cancel
 
### User Profile

![image](https://github.com/SCCapstone/logic-terrors/assets/90016653/96bbcbe5-a8c0-400b-9614-992decb7aefa)

UserForm
* Functional component that displays a user's: basic information, contact information, and profile picture

EditUserForm
* Functional component that allows a user to edit information (basic, contact, and profile picture) for their own profile

MeetingForm
* Functional component that allows users to schedule a meeting with another user (assuming you are selecting this option on another user's profile page)

MessageForm
* Functional component that allows users to message another user (assuming you are selecting this option on another user's profile page)

### Navigation Bar/Side Menu

![image](https://github.com/SCCapstone/logic-terrors/assets/90016653/10986986-9300-4138-b07e-9ac68922f612)

NavigationBar
* Component that displays navigation buttons to navigate between different sections of the app (e.g. Calendar, Messages, User, and side menu)

SideMenuForm
* Functional Component that contains buttons to navigate to all sections of the web app as well as display user's name and profile picture

### Discussions
![Discussions](https://github.com/SCCapstone/logic-terrors/assets/137818573/aa271cf6-d14e-44f0-9ba8-a65d3e6e9b2f)

DiscussionMainForm
* Functional component that allows users to select a discussion to view of the discussions they are apart of
* Includes a button to create a new message

ContactForm
* Functional component that allows users to select other users in order to message them

![Discussion](https://github.com/SCCapstone/logic-terrors/assets/137818573/10dac252-ab30-479b-b702-df6d394fa3a5)

DiscussionForm
* Functional component that allows users to communicate with one another
* Users may add or remove other users as necessary

ContactForm
*Functional component that displays recently messaged users, that are not in the current discussion, that may be added to the current discussion

### Tasks

![tasks](https://github.com/SCCapstone/logic-terrors/assets/77293019/776333b1-991f-489a-acdd-762cb0353bb0)

NavigationBar
* Component that displays navigation buttons to navigate between different sections of the app (e.g. Calendar, Messages, User, and side menu)

SearchBar
* Component that includes an input field for users to enter search queries for tasks or projects and provides an icon to trigger the search action

Projects
* Component that displays a list of projects; iterates over the projects and renders a ProjectForm component for each project

ProjectForm
* Component that represents a single project and displays project name and associated tasks; iterates over the tasks, rendering a TaskForm component for each task
* Allows for creation, edit, and deletion of projects

TaskForm
* Component that provides a form for creating, editing, or deleting a task, depending on the action selected

### Calendar
![Frame 1](https://github.com/SCCapstone/logic-terrors/assets/89327292/eb1051d3-6094-4d58-aa2b-dcdad5bd993f)

CalendarView
* Functional component that displays the days of the month along with any events that the user is involved in to the user

EventView
* Functional component that displays the user-specific events of the specific day to the user

AddEvent
* Button that prompts user to the event creation screen

![Frame 2](https://github.com/SCCapstone/logic-terrors/assets/89327292/96e73f38-e399-4f34-9a87-c1721df5805a)

ExitCancel
* Button that takes the user out of the cancellation process if pressed

CancelDescription
* Textbox that allow the user to put in the reason/description of the cancellation

ConfirmCancel
* Button that cancels the event if pressed

![Frame 4](https://github.com/SCCapstone/logic-terrors/assets/89327292/e45cb32b-03ae-4a8b-8ce4-2561c44703b8)

ExitCreateEvent
* Button that takes the user out of the event creation process if pressed

EventTypeSelection
* Checkbox that allows user to pick which event they want to create

MeetingEventForm
* Form that prompts user to enter in the meeting-specific info for the event

ThemeSelect
* Checkbox that allows users to pick the specific theme for the event

ConfirmEvent
* Button that creates the event if pressed

![Frame 3](https://github.com/SCCapstone/logic-terrors/assets/89327292/6756a195-e0d7-4825-bd10-dc49a522ca3b)

DeadlineEventForm
* Form that prompts user to enter in the deadline-specific info for the event

### Settings
![account settings](https://github.com/SCCapstone/logic-terrors/assets/77293019/8298e809-0e4b-47ef-8182-574eac692073)

AccountSettingsForm
* Functional component that manages routing for different account settings components including editing profile, changing username, or resetting password
* Includes a button to take the user back to the main settings page

![Frame 5](https://github.com/SCCapstone/logic-terrors/assets/89327292/38a4d44d-e22c-4662-9c39-6b5c7ac3b03d)

SettingsHome
* Button that brings user to the main settings screen if pressed

AllowNotif
* Widgets that allow users to enable/disable notifications

NotifTypeList
* List that sets which notification type that the user wants

NotificationAbout
* Widgets that allows user to specific which circumstances that they want to receive notifications about

![IMG_1814](https://github.com/SCCapstone/logic-terrors/assets/70230861/7f06e694-30eb-44c3-8675-56bc14cac869)
![IMG_1815](https://github.com/SCCapstone/logic-terrors/assets/70230861/105608c9-c3d4-4693-b9cd-fcb2f4c3651f)

PrivacyPolicyForm
* Functional component that displays the app's privacy policy and allows the user to scroll up or down to view it

![IMG_1817](https://github.com/SCCapstone/logic-terrors/assets/70230861/3f516761-5631-494e-833c-f27546ada9ee)

HelpSupportForm
* Functional component that displays contact information for help and support
* Includes a button to take the user back to the main settings page

![IMG_1818](https://github.com/SCCapstone/logic-terrors/assets/70230861/a93b9ba5-9a69-4ad2-910a-0376c73ed7bf)

AboutUsForm
* Functional component that displays information about the app

### Performance, Analysis, Summary, and Model

![IMG_1819](https://github.com/SCCapstone/logic-terrors/assets/70230861/a29a25b3-cc3e-41db-bd4e-164d9afae8ec)

PeformanceStatsForm
* Functional component that manages routing for the Performance & Statistics pages, including the Performance Summary, Attendance and Analysis pages
* Renders a PerformanceGauge component

PerformanceGauge
* Functional component that calculates the overall performance of the user and their team and displays it in a gauge

![IMG_1820](https://github.com/SCCapstone/logic-terrors/assets/70230861/c883c8ce-e2c3-41a9-a3dd-046f57a1235d)

PerformanceSummaryForm
* Functional component that displays a summary of the user and their team's performance
* Renders a TasksPlot component
* Includes a button to take the user to the Attendance page, and a button to take the user back to the Performance & Statistics page

TasksPlot
* Functional component that plots the number of tasks expected to be completed over time with the number of tasks actually completed over time

![IMG_1821](https://github.com/SCCapstone/logic-terrors/assets/70230861/8bd92261-1cea-489f-b2cf-9f5e5fab4052)

AttendanceOverviewForm
* Functional component that displays the team member's performance, including the number of completed and uncompleted tasks and the number of tasks completed on time and late
* Includes a button to take the user back to the Attendance page

![IMG_1823](https://github.com/SCCapstone/logic-terrors/assets/70230861/008c29b8-628c-47df-ba9c-52a146d09835)

## 7. Database Schema

### User Type

Users: Collection of data pertaining to user info. 
* user_id (UUID): An identifier for the user.
* email (String): User's email address.
* phone_number (String): User's phone number.
* first_name (String): User's first name.
* last_name (String): User's last name.
* username (String): User's username.
* password (String): User's hashed password.
* employee_id (String): User's employee ID.
* department (String): References the department the user belongs to.
* supervisor (String): References the supervisor that oversees the user.
* profile_picture (String): URL or file path to the user's profile picture.
<table style="margin-left: auto; margin-right: auto;" border="1" cellspacing="1" cellpadding="1">
	<tbody>
		<tr>
			<td><p><span style="font-weight: 400;"><b>User ID</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Email Address</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Phone Number</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>First Name</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Last Name</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Username</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Password</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Employee ID</b></span></p></td>
                        <td><p><span style="font-weight: 400;"><b>Department ID</b></span></p></td>
                        <td><p><span style="font-weight: 400;"><b>Profile Picture</b></span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">hf612hs1-23j1-1931-1b21-23y1u29h1123</span></p></td>
			<td><p><span style="font-weight: 400;">{"JSmith@workplaceWise.com"}</span></p></td>
			<td><p><span style="font-weight: 400;">{"8034567812}"</span></p></td>
			<td><p><span style="font-weight: 400;">{"John"}</span></p></td>
			<td><p><span style="font-weight: 400;">{"Smith"}</span></p></td>
			<td><p><span style="font-weight: 400;">{"JSmith"}</span></p></td>
			<td><p><span style="font-weight: 400;">{"Password51221"}</span></p></td>
			<td><p><span style="font-weight: 400;">{"E14512"}</span></p></td>
			<td><p><span style="font-weight: 400;">{"D12751"}</span></p></td>
			<td><p><span style="font-weight: 400;">{"Jsmith.png"}</span></p></td>
		</tr>
	</tbody>
</table>

### Project Type

Project: Collection containing information about individual projects
* project_id (UUID): An identifier for the project.
* name (String): The name or title of the project.
* description (String): A description of the project.
* created_at (Timestamp): The timestamp when the project was created.
* updated_at (Timestamp): The timestamp when the project was last updated.

<table style="margin-left: auto; margin-right: auto;" border="1" cellspacing="1" cellpadding="1">
	<tbody>
		<tr>
			<td><p><span style="font-weight: 400;"><b>Project ID</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Name</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Description</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Created at</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Updated at</b></span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">3212842c-124e-5712-bc42-db12384kdjf1</span></p></td>
			<td><p><span style="font-weight: 400;">{"Rocket Design"}</span></p></td>
			<td><p><span style="font-weight: 400;">{"A project dedicated towards the design of the new rocket designated for Mars"}</span></p></td>
			<td><p><span style="font-weight: 400;">{2023-10-21 03:16:35}</span></p></td>
			<td><p><span style="font-weight: 400;">{2023-10-23 03:16:35}</span></p></td>
		</tr>
	</tbody>
</table>


### Task Type

Task: Collection containing information about individual tasks
* task_id (UUID): An identifier for the task.
* project_id (UUID): References the project_id in the Projects table to associate a task with a project.
* name (String): The name or title of the task.
* description (String): A description of the task.
* due_date (Date or Timestamp): The due date or deadline for the task.
* status (String or Enum): The status of the task (e.g., "To Do" or "Completed").
* created_at (Timestamp): The timestamp when the task was created.
* updated_at (Timestamp): The timestamp when the task was last updated.

<table style="margin-left: auto; margin-right: auto;" border="1" cellspacing="1" cellpadding="1">
	<tbody>
		<tr>
			<td><p><span style="font-weight: 400;"><b>Task ID</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Project ID</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Name</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Description</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Due Date</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Status</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Created at</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Updated at</b></span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">ab12iu42-94e1-24k1-kdi1-bdi1i28123nf</span></p></td>
			<td><p><span style="font-weight: 400;">3212842c-124e-5712-bc42-db12384kdjf1</span></p></td>
			<td><p><span style="font-weight: 400;">{"Create Wing Model"}</span></p></td>
			<td><p><span style="font-weight: 400;">{"Create a model for the Rocketwing"}</span></p></td>
			<td><p><span style="font-weight: 400;">{2023-10-23}</span></p></td>
			<td><p><span style="font-weight: 400;">{"To Do"}</span></p></td>
			<td><p><span style="font-weight: 400;">{2023-10-22 03:16:35}</span></p></td>
			<td><p><span style="font-weight: 400;">{2023-10-23 03:16:35}</span></p></td>
		</tr>
	</tbody>
</table>

### Discussion/Message Type

Discussion: Collection containing information about discussions
* discussion_id (UUID): An identifier for the discussion
* title (String): The name of the discussion
* created_at (Date): The date the discussion was created
* last_message (Date): The date the last message was posted
* participants (String): The list of users participating in the discussion

<table style="margin-left: auto; margin-right: auto;" border="1" cellspacing="1" cellpadding="1">
	<tbody>
		<tr>
			<td><p><span style="font-weight: 400;"><b>Discussion ID</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Title</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Date Created</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Last Message Data</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Participants</b></span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">b50e8b9e-8f73-4184-956b-e5fcad336560</span></p></td>
			<td><p><span style="font-weight: 400;">{"Ideas For Project"}</span></p></td>
			<td><p><span style="font-weight: 400;">{2023-10-21}</span></p></td>
			<td><p><span style="font-weight: 400;">{2023-10-23}</span></p></td>
			<td><p><span style="font-weight: 400;">{"Celest Lude","Tyler Joseph"}</span></p></td>
		</tr>
	</tbody>
</table>

Message: Collection containing information about discussion posts
* message_id (UUID): An identifier for the message.
* discussion_id (UUID): The discussion_id of the discussion this post was a part of
* user_id (UUID): The user_id of the person who made the post
* post_content (String): The content of the discussion post
* post_date (Date): The date the message was sent

<table style="margin-left: auto; margin-right: auto;" border="1" cellspacing="1" cellpadding="1">
	<tbody>
		<tr>
			<td><p><span style="font-weight: 400;"><b>Message ID</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Discussion ID</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>User ID</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Post Content</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Post Date</b></span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">14d0e00a-a0fc-4081-b918-24e6e5de3187</span></p></td>
			<td><p><span style="font-weight: 400;">53c58dbd-8dc6-4b32-94d9-b0f479104c6e</span></p></td>
			<td><p><span style="font-weight: 400;">a999bf15-8b17-47ed-9ee9-65e82ca3a5e4</span></p></td>
			<td><p><span style="font-weight: 400;">{"Hello, everyone! Let's try to have the progress reports done by today!"}</span></p></td>
			<td><p><span style="font-weight: 400;">{2023-10-22}</span></p></td>
		</tr>
	</tbody>
</table>

### Event Types

Events: Collection containing information about events
* event_id (UUID): An identifier for the event
* title (String): The name of the event
* description (String): The description of the event
* creator (User): The creator of the event
* participants (Users): A list of users who are associated with the event
* date (Date): The date of the event
* end_time (Time): The ending time of the event
* theme (String): The theme of the event

Meeting: Collection containing information about meetings (derives from Events)
* start_time (Time): The starting time of the event

<table style="margin-left: auto; margin-right: auto;" border="1" cellspacing="1" cellpadding="1">
	<tbody>
		<tr>
			<td><p><span style="font-weight: 400;"><b>Event ID</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Title</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Description</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Creator</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Participants</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Date</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Start Time</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>End Time</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Theme</b></span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">339823bc-22e8-4732-b4c7-c6f91c900114</span></p></td>
			<td><p><span style="font-weight: 400;">{"Design Meeting"}</span></p></td>
			<td><p><span style="font-weight: 400;">{"Meeting to discuss project design aspects with team"}</span></p></td>
			<td><p><span style="font-weight: 400;">{"Triska Walk"}</span></p></td>
			<td><p><span style="font-weight: 400;">{"Trisha Walk", "Nao Egokoro", "Dante Infern"}</span></p></td>
			<td><p><span style="font-weight: 400;">{2023-10-22}</span></p></td>
			<td><p><span style="font-weight: 400;">{19:00:00}</span></p></td>
			<td><p><span style="font-weight: 400;">{20:00:00}</span></p></td>
			<td><p><span style="font-weight: 400;">{"Red"}</span></p></td>
		</tr>
	</tbody>
</table>

Deadline: Collection containing information about meetings (derives from Events)
* importance (String or Enum): The decided importance of the deadline (Low, Medium, Urgent)

<table style="margin-left: auto; margin-right: auto;" border="1" cellspacing="1" cellpadding="1">
	<tbody>
		<tr>
			<td><p><span style="font-weight: 400;"><b>Event ID</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Title</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Description</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Participants</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Date</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>End Time</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Theme</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Importance</b></span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">92913246-0c9c-4c12-817c-dbd5fb6d5b2e</span></p></td>
			<td><p><span style="font-weight: 400;">{"Progess Report"}</span></p></td>
			<td><p><span style="font-weight: 400;">{"Having progress reports written and submitted"}</span></p></td>
			<td><p><span style="font-weight: 400;">{"Trisha Walk", "Nao Egokoro", "Dante Infern"}</span></p></td>
			<td><p><span style="font-weight: 400;">{2023-10-22}</span></p></td>
			<td><p><span style="font-weight: 400;">{23:59:00}</span></p></td>
			<td><p><span style="font-weight: 400;">{"Red"}</span></p></td>
			<td><p><span style="font-weight: 400;">{"Urgent"}</span></p></td>
		</tr>
	</tbody>
</table>

### Attendance Types

Attendance: Collection containing information about performance and meeting attendance for users
* user_id (UUID): References the user_id in the Users table to associate an identifier for the user.
* total_tasks (Integer): The total number of tasks assigned to the user.
* completed_tasks (Integer): The number of total tasks completed by the user.
* on_time_tasks (Integer): The number of completed tasks that were done so on time.
* meetings_attended (Integer): The number of meetings attended by the user.
* excused_absences (Integer): The number of meetings for which the user missed, but their absence is excused
* unexcused_absences (Integer): The number of meetings for which the user missed and their absence is unexcused

<table style="margin-left: auto; margin-right: auto;" border="1" cellspacing="1" cellpadding="1">
	<tbody>
		<tr>
			<td><p><span style="font-weight: 400;"><b>User ID</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Total Task</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Completed Tasks</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>On-time Tasks</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Meetings Attended</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Excused Absences</b></span></p></td>
			<td><p><span style="font-weight: 400;"><b>Unexcused Absences</b></span></p></td>
		</tr>
		<tr>
			<td><p><span style="font-weight: 400;">8a526912-7a41-443c-905a-15378f95bdb5</span></p></td>
			<td><p><span style="font-weight: 400;">20</span></p></td>
			<td><p><span style="font-weight: 400;">16</span></p></td>
			<td><p><span style="font-weight: 400;">12</span></p></td>
			<td><p><span style="font-weight: 400;">5</span></p></td>
			<td><p><span style="font-weight: 400;">3</span></p></td>
			<td><p><span style="font-weight: 400;">1</span></p></td>
		</tr>
	</tbody>
</table>

## 8. Common Queries

Users:
* Get all users.
* Get a user by their email, username, or employee ID.
* Get users in a specific department (may require a join with the Departments table).
* Get all users in a discussion
* Update user information.
* Delete a user.

Projects:
* Get all projects.
* Get a project by its project_id.
* Get all tasks associated with a specific project (may require a join with the Tasks table).
* Update project information (e.g., change project name or description).
* Delete a project.

Tasks:
* Get all tasks.
* Get a task by its task_id.
* Get all tasks in a specific project.
* Get tasks assigned to a specific user.
* Update task information (e.g., change task name, description, due date, or status).
* Delete a task.

Discussion:
* Get all discussions.
* Get a discussion by its discussion_id.
* Delete a discussion by title.
* Get a selection of user_id's for a given discussion_id.
* Get a selection of discussion_id's for a given user_id
* Delete a discussion.

Messages:
* Get all messages
* Get all messages by discussion_id.
* Get all messages by user_id.

Events:
* Get all events.
* Get events by date.
* Get events by participants (user_id).
* Get all events by event type (meeting, deadline)
* Delete events.
* Delete events by end dates.
* Update event information.

Attendance:
* Get all attendance information from all users.
* Get attendance information pertaining to a specific user (e.g., completed tasks or meetings attended. Completed tasks may require a join with the Tasks table).
* Update attendance information (e.g., add to completed tasks or meetings attended).