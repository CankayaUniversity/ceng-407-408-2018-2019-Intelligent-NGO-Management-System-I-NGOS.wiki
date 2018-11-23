ÇANKAYA UNIVERSITY
COMPUTER ENGINEERING DEPARTMENT

CENG – 407 / SENIOR PROJECT

SOFTWARE REQUIREMENTS SPECIFICATIONS

__________________________________________________________________________________
INTELLIGENT NON – GOVERNMENTAL ORGANIZATION MANAGEMENT SYSTEM / (I-NGOS)




by
Gizem ULUĞ / 201312066
Özge KÖKTÜRK	/ 201312046


1.	INTRODUCTION
Non-Governmental Organizations (NGOs) are complex organizations to manage. This project aims to ease NGOs’ management process via Intelligent Non-Governmental Organization Management Systems, which will be called as I-NGOs management system hereupon.  
1.1.	Purpose
This document’s purpose is to describe the software requirements specifications of I-NGOs management system. First of all, the scope of project is explained. In this part, some terms, commonly used during the project, are explained and attached to the glossary.  Overall description part aims to give the perspective of the product and the system. In the following section, development methodology, which is applied during the project is explained.  Moreover, user characteristics are explained. In the requirements specification section, external interface requirements, functional requirements and performance requirements are given in detail. This section includes technical details and use cases briefly for software developers.
1.2.	Scope of Project
NGO can be defined as non-profit and voluntariness-based group, which is organized in the fields of social development, human rights and the environment at different levels such local, national or international. In spite of the fact that they share a few attributes with state and private sector organizations, NGOs have particular organizational features. They manage relationships with various actors, run different projects and face special challenges. At this point, NGO management differs from business management and public-sector administration.  Management of NGOs is complex in terms of design and implementation of such systems. This project aims to a non-profitable NGO (Non-Governmental Organization) management system by developing client interfaces and efficient-multi serve implementations. The vision is to design a generic system to adapt other NGOs according to their nature. On the other hand, the mission is to develop Intelligent NGOs management system for ILKYAR. It is an NGO serves an education era in Turkey. The purpose of ILKYAR is to provide motivation to keep students, who have relatively limited opportunities, excited about their education and contribute their academic lives without carrying any political concern, and to realize the activities by knowing that people are equal. The system implementation is expected to be in the form of a server-client model in the form of a cloud service. The system controls volunteer membership (join/leave), participation request for a particular project, approval of participation, project details and schedule, etc. There are several client roles and each needs a different interface. The system is expected to learn from every project to become more intelligent in providing feedback in organizing future projects and controlling the participation for both volunteers and target organization (school or others). Client could be mobile (IOS, Android) as well immobile (desktop or laptop). 
1.3.	Glossary
Term	Definiton
NGO	Non-Governmental Organization (NGO) is a citizen-based association that works independently of the government and is often used to provide resources or to serve certain social or political purposes [1].
I-NGO Management Sytem 	It is a server-client model system in the form of a cloud service, controlling participant activities such as volunteer membership (join/leave), participation request for a particular project, approval of participation, project details and schedule, etc. 
Intellligent System	Technologically advanced machines that can perceive their environement, interract with users via interfaces and react to the world around them [2].
ILKYAR	It is an NGO serves an education era in Turkey.
Participant 	A user interacts with the interfaces.

2.	OVERALL DESCRIPTION
2.1.	Product Perspective
I-NGO management system is a server-client model system in the form of a cloud service. Its purpose to ease NGOs management system and make them run their all processes via this software. Functions specified according to participants. Each participant needs different functions so different interfaces. 
2.2.	Participants
There are ten types of participant, who are supposed to interact with I-NGO management system. Functional requirements identified according to these participants. All participants are supposed to read and understand Turkish language, because I-NGOs management system language is Turkish. 
2.2.1.	NGO Head
NGO Head is the head of NGO responsible for administration. One of main responsibility is to manage users by adding new users, listing existing ones and authenticate them according to their roles in the NGO. Furthermore, s/he creates, edits, displays projects and project schedule, manages logistics and materials sent to schools within the scope of projects. 
2.2.2.	Project Manager
NGO Head adds Project Manager to the system. System allows creating more than one project manager. Project managers are responsible for editing the projects assigned to them and their schedules. They decide tasks needed in the projects, designates volunteers to projects, communicates with the related schoolmaster and manages logistic functions. 
2.2.3.	Scholarship Committee 
Scholarship Committee must be added by NGO Head. There might be more than one Scholarship Committee user. They appoint scholarship holders and Yön-Der and manage relations between scholarship holders.
2.2.4.	Yön-Der
Yön-Der is a person who is responsible from scholarship holders’ education background. Scholarship Committee appoints scholarship holders to Yön-Der. Yön-Der monitors scholarship holders, communicates with them and creates report about them via I-NGOs management system.    
2.2.5.	Donator
Donator contributes to NGO and provide fund for scholarships. Donator differs from other participants at the point of registration. Donator must register to system by her/himself. I-NGOs management system keep the records of donations. Donator is able to choose type of donation and scholarship holder to donate. 
2.2.6.	Scholarship Holder
Scholarship Holders receives financial aid from the NGO. Scholarship Holders are registered by NGO Head to the system. They must fulfill their personal information and upload their transcripts or needed documents. Yön-Der might be appointed them through the system, and then they become able to communicate with her/him. 
2.2.7.	Volunteer
Volunteer freely offers to take part in NGO and its projects. S/he needs to apply for volunteering. If their application is approved, they become able to participate projects.  
2.2.8.	Schoolmaster
Schoolmaster is the head of school that the NGO visits during its projects. NGO Head registers schoolmaster to the system. Schoolmaster is able to communicate with the NGO, reply its invitations, invite the NGO and suggest successful students for scholarships through the I-NGO management system. 
2.2.9.	Host School Teacher
Host school teacher is the teacher where the NGO carries out its projects. Host school teachers can follow project details and suggest successful students for scholarships via the system. 
2.2.10.	Student
Student is the user who participates projects when NGO visits their school. S/he is able to provide feedback and apply for scholarships. 

2.3.	Development Methodology
I-NGOS Project is developed using Scrum methodology; since, it provides better scheduling and controlling of the project. To apply an agile methodology, it is enough to understand the proper perspective of the system design. Then, details should be divided into aspects. Incremental design reduces the cost of changes. This method emphasizes real-time communication and face-to-face discussion with NGO. Besides, as the NGO is on site, team gets feedback instantly so, identifies the areas for improvement and can revise their practices, so continuous integration and tests are provided. Scrum process helps the NGO to enlarge the quality of software, expect and manage better with changes, render better predictions while spending less time to form software, control the project schedule and state easily. High value features are evolved and delivered to NGO quickly with short cycles. Team members enjoy work, since the nonproductive work reduced, and see their work valued and used which increases their motivation. Scrum makes alignment of development work and NGO’s needs easier by re-prioritizing work frequently, to ensure maximum valued delivery. Besides, it helps to monitor the project easily, catch and address the issues quickly. Project tasks are divided into sprints. Feedbacks are given at the end of each sprint by the project advisors. The meetings are scheduled weekly with the project advisors. Team members communicate with each other daily (around 15 mins) to figure out the information flow. Therefore, to manage project better; a desktop Scrum application MeisterTask is used. Hence, the stories, to do lists, in progress tasks, done tasks and verified tasks are determined obviously thanks to the application. 
3.	REQUIREMENTS SPECIFICATION
3.1.	External Interface Requirements
3.1.1.	User Interfaces
The user interface is decided as it will be performed on both Web, Android and iOS platforms.
3.1.2.	Hardware Interfaces
The system might require a barcode reader to scan the barcodes of the materials in depot. In addition to this, to use the system on Android or iOS, any smartphone or tablet which uses Android or iOS is needed.   
3.1.3.	Software Interfaces
To use barcode reader, some barcode reader software may be required. 
3.1.4.	Communications Interfaces
No external communications interfaces are required.

3.2.	Functional Requirements
3.2.1.	NGO Head
Use Case:
-	Login
-	List Project Operations
-	Create Project
-	Create Project Schedule
-	List Completed Projects
-	List Ongoing Projects
-	Edit Projects
-	View Project Schedule
-	Edit Project Schedule
-	Manage Logistic Functions
-	Manage Materials Sent
-	List Project Managers
-	View Details of Project Manager
-	Add Project Manager
-	Appoint Project Manager to Project
-	List Scholarship Committee
-	View Details of Scholarship Committee Member
-	Add Scholarship Committee
-	List Yön-Ders
-	View Details of Yön-Der
-	Add Yön-Der
-	View Yön-Der Reports
-	List Schoolmasters
-	View Details of Schoolmaster
-	Add Schoolmaster
-	List Host School Teachers
-	View Details of Host School Teachers
-	List Students
-	View Details of Student
-	List Volunteers
-	List Volunteering Applications
-	Approve Volunteering 
-	Reject Volunteering
-	View Details of Volunteer
-	List Donators
-	View Details of Donators
-	List Scholarship Holders
-	View Details of Scholarship Holders
-	Add Scholarship Holders
-	Authenticate Users
-	Perform E-Mail Operations
-	Perform Message Operations
-	Edit Profile
Diagram:
 
Figure 1: Use case diagram of NGO Head.
Brief Description: 
NGO Head is able to perform main operations, which is explained in Figure 4, NGO Head use case diagram when s/he logins to the system. These main functions are to list project operations, create project, create project schedule, list completed projects, list ongoing projects, edit projects, view project schedule, edit project schedule, manage logistic functions, manage materials sent, list Project Managers, view details of Project Manager, add Project Manager, appoint Project Manager to project, list Scholarship Committee, view details of Scholarship Committee member, add Scholarship Committee, list Yön-Ders, view details of Yön-Der, add Yön-Der, view Yön-Der reports, list Schoolmasters, view details of Schoolmaster, add Schoolmaster, list Host School Teachers, view details of Host School Teachers, list Students, view details of Student, list Volunteers, list volunteering applications, approve volunteering, reject volunteering, view details of Volunteer, list Donators, view details of Donators, list Scholarship Holders, view details of Scholarship Holders, add Scholarship Holders, authenticate users, perform e-mail operations, perform message operations, and edit his/her profile.
Initial Step by Step Description: 
1.	NGO Head should login by the Login Interface.
1.1.	If the password is invalid for the user name, NGO Head must re-login. 
1.2.	NGO Head can list project operations.
1.2.1.	NGO Head can create project.
1.2.1.1.	NGO Head can create project schedule
1.2.2.	NGO Head can list completed projects.
1.2.3.	NGO Head can list ongoing projects.
1.2.3.1.	NGO Head can edit projects.
1.2.3.1.1.	NGO Head can view project schedule.
1.2.3.1.1.1.	NGO Head can edit project schedule.
1.2.3.1.2.	NGO Head can manage logistic functions.
1.2.3.1.3.	NGO Head can manage materials sent.
1.3.	NGO Head can list Project Managers.
1.3.1.	NGO Head can view details of Project Manager.
1.3.2.	NGO Head can add Project Manager.
1.3.3.	NGO Head can appoint Project Manager to project.
1.4.	NGO Head can list Scholarship Committee.
1.4.1.	NGO Head can view details of Scholarship Committee Member.
1.4.2.	NGO Head can add Scholarship Committee.
1.5.	NGO Head can list Yön-Ders.
1.5.1.	NGO Head can view details of Yön-Der.
1.5.2.	NGO Head can add Yön-Der.
1.5.3.	NGO Head can view Yön-Der reports.
1.6.	NGO Head can list Schoolmasters.
1.6.1.	NGO Head can view details of Schoolmaster.
1.6.2.	NGO Head can add Schoolmaster.
1.7.	NGO Head can list Host School Teachers.
1.7.1.	NGO Head can view details of Host School Teachers.
1.8.	.NGO Head can list Students.
1.8.1.	NGO Head can view details of Student.
1.9.	NGO Head can list Volunteers.
1.9.1.	NGO Head can list volunteering applications.
1.9.1.1.	NGO Head can approve volunteering. 
1.9.1.2.	NGO Head can reject volunteering.
1.9.2.	NGO Head can view details of Volunteer.
1.10.	NGO Head can list Donators.
1.10.1.	NGO Head can view details of Donators.
1.11.	NGO Head can list Scholarship Holders.
1.11.1.	NGO Head can view details of Scholarship Holders.
1.11.2.	NGO Head can add Scholarship Holders.
1.12.	NGO Head can authenticate users.
1.13.	NGO Head can perform E-Mail operations.
1.14.	NGO Head can perform message operations.
1.15.	NGO Head can edit profile.





3.2.2.	Project Manager
Use Case:
-	Login
-	List Project Operations
-	List Completed Projects
-	List Ongoing Projects
-	Edit Projects
-	Specify Project Requirements
-	View Project Schedule
-	Edit Project Schedule
-	Manage Logistic Functions
-	Manage Materials Sent
-	List Schoolmasters
-	View Details of Schoolmaster
-	List Host School Teachers
-	View Details of Host School Teachers
-	List Students
-	View Details of Student
-	List Volunteers
-	View Details of Volunteer
-	Assign Volunteers
-	Define Tasks
-	Perform E-Mail Operations
-	Perform Message Operations
-	Edit Profile






Diagram:
 
Figure 2: Use case diagram of Project Manager.
Brief Description:
As it could be seen on Figure 5 Use case diagram of Project Manager, s/he is able to login to the system. After the login operation, s/he might list project operations, list completed projects, list ongoing projects, edit projects, specify project requirements, view project schedule, edit project schedule, manage logistic functions, manage materials sent, list Schoolmasters, view details of Schoolmaster, list Host School Teachers, view details of Host School Teachers, list Students, view details of Student, list Volunteers, view details of Volunteer, assign Volunteers, define tasks, perform e-mail operations, perform message operations, and edit his/her profile.
Initial Step by Step Description: 
1.	Project Manager should login the system.
1.1.	If the password is invalid for the user name, Project Manager must re-login.
1.2.	Project Manager can list project operations.
1.2.1.	Project Manager can list completed projects.
1.2.2.	Project Manager can list ongoing projects.
1.2.2.1.	Project Manager can edit projects.
1.2.2.1.1.	Project Manager can specify project requirements.
1.2.2.1.2.	Project Manager can view project schedule.
1.2.2.1.2.1.	Project Manager can edit project schedule.
1.2.2.1.3.	Project Manager can manage logistic functions.
1.2.2.1.4.	Project Manager can manage materials sent.
1.3.	Project Manager can list Schoolmasters.
1.3.1.	Project Manager can view details of Schoolmaster.
1.4.	Project Manager can list Host School Teachers.
1.4.1.	Project Manager can view details of Host School Teachers.
1.5.	Project Manager can list Students.
1.5.1.	Project Manager can view details of Student.
1.6.	Project Manager can list Volunteers.
1.6.1.	Project Manager can view details of Volunteer.
1.6.2.	Project Manager can assign Volunteers to projects.
1.7.	Project Manager can define tasks.
1.8.	Project Manager can perform E-Mail operations.
1.9.	Project Manager can perform message operations.
1.10. Project Manager can edit profile.

3.2.3.	Scholarship Committee
Use Case:
-	Login
-	List Scholarship Holders
-	View Details of Scholarship Holder
-	Appoint Scholarship Holder
-	Communicate w/ Scholarship Holder
-	List Yön-Ders
-	View Details of Yön-Der
-	Appoint Yön-Der 
-	Add Yön-Der 
-	Communicate w/ Yön-Der
-	List Yön-Der Reports
-	View Yön-Der Reports
-	Perform E-Mail Operations
-	Perform Message Operations
-	Edit Profile
Diagram:
 
Figure 3: Use case diagram of Scholarship Committee.
Brief Description: 
Scholarship Committee can perform some functions such as login, list Scholarship Holders, view details of Scholarship Holder, appoint Scholarship Holder, communicate w/ Scholarship Holder, list Yön-Ders, view details of Yön-Der, appoint Yön-Der, add Yön-Der, communicate w/ Yön-Der, list Yön-Der reports, view Yön-Der reports, perform e-mail operations, perform message operations, and edit his/her profile.
Initial Step by Step Description: 
1.	Scholarship Committee should enter the system with login.
1.1.	If the password is invalid for the user name, Scholarship Committee must re-login.
1.2.	Scholarship Committee can list Scholarship Holders.
1.2.1.	Scholarship Committee can view details of Scholarship Holders.
1.2.2.	Scholarship Committee can appoint Scholarship Holder.
1.2.3.	Scholarship Committee can communicate w/ Scholarship Holder.
1.3.	Scholarship Committee can list Yön-Ders.
1.3.1.	Scholarship Committee can view details of Yön-Der.
1.3.2.	Scholarship Committee can appoint Yön-Der.
1.3.3.	Scholarship Committee can add Yön-Der.
1.3.4.	Scholarship Committee can communicate w/ Yön-Der.
1.3.5.	Scholarship Committee can list Yön-Der reports to figure out the Scholarship Holder’s situation.
1.3.5.1.	Scholarship Committee can view Yön-Der report details.
1.4.	Scholarship Committee can perform E-Mail operations.
1.5.	Scholarship Committee can perform message operations.
1.6.	Scholarship Committee can edit profile.

3.2.4.	Yön-Der
Use Case:
-	Login
-	List Scholarship Holders
-	View Details of Scholar Holder
-	Check Own Scholarship Holders’ Academic Standings
-	List Reports
-	View Details of Reports
-	Write Report about the Scholarship Holder
-	Communicate with Scholarship Holder
-	Communicate with Scholarship Committee 
-	Perform E-Mail Operations
-	Perform Message Operations
-	Edit Profile
Diagram:
 
Figure 4: Use case diagram of Yön-Der.

Brief Description: 
Yön-Der use case diagram (Figure 10) explains main operations that a Yön-Der can perform when s/he logins to the system. Yön-Der can perform functions such that, list Scholarship Holders, view details of Scholar Holder, check own Scholarship Holders’ academic standings, list reports, view details of reports, write report about the Scholarship Holder, communicate with Scholarship Holder, communicate with Scholarship Committee, perform e-mail operations, perform message operations, edit his/her profile.
Initial Step by Step Description: 
1.	Yön-Der should enter the system with login.
1.1.	If the password is invalid for the user name, Yön-Der must re-login.
1.2.	Yön-Der can list Scholarship Holders.
1.2.1.	Yön-Der can view details of Scholarship Holder.
1.2.2.	Yön-Der can check Scholarship Holders’ academic standings.
1.2.3.	Yön-Der can list reports.
1.2.3.1.	Yön-Der can view details of reports
1.2.3.2.	Yön-Der can also write report about Scholarship Holders to inform their donators in detail.
1.3.	Yön-Der can communicate with Scholarship Holders assigned to him.
1.4.	Yön-Der can communicate with Donators to inform them about Scholarship Holders that they give scholarship.
1.5.	Yön-Der can perform E-Mail operations.
1.6.	Yön-Der can perform message operations.
1.7.	Yön-Der can edit profile.

3.2.5.	Donator
Use Case:
-	Register
-	Login
-	List Donation Types
-	Make Donations 
-	Select Type of Donations 
-	List Scholarship Holders
-	View the Detail of Scholarship Holder
-	Perform E-Mail Operations
-	Perform Message Operations
-	Edit Profile
Diagram:
 
Figure 5: Use case diagram of Donator.
Brief Description:
As it can be seen in Figure 9, donator can perform register, login, list donation types, make donations, select type of donations, list Scholarship Holders, view the detail of Scholarship Holder, perform e-mail operations, perform message operations, and edit his/her profile.
Initial Step by Step Description: 
1.	Donator needs to register to the system. 
1.1.	If NGO Head approves her/his volunteering then, s/he can use following functions.
2.	Donator should login by the Login Interface.
2.1.	If the password is invalid for the user name, Donator must re-login.
2.2.	Donator can list all type of donations.
2.2.1.	Donator is able to make donations.
2.2.1.1.	Donator must select the donation type to make donation.
2.3.	Donator can list the list of Scholarship Holders.
2.3.1.	Donator can view the details of Scholarship Holder.
2.4.	Donator can perform E-Mail operations.
2.5.	Donator can perform message operations.
2.6.	Donator can edit profile.

3.2.6.	Scholarship Holder 
Use Case:
-	Login
-	View Details of Yön-Der
-	Communicate with Yön-Der
-	Perform E-Mail Operations
-	Perform Message Operations
-	Edit Profile
Diagram:
 
Figure 6: Use case diagram of Scholarship Holder.
Brief Description: 
The Scholarship Holder is capable of doing some functions as it is shown In Figure 7 - Use case diagram of Scholarship Holder. These functions are login, view details of Yön-Der, communicate with Yön-Der, perform e-mail operations, perform message operations, and edit his/her profile.
Initial Step by Step Description: 
1.	Scholarship Holder should enter the system with login.
1.1.	If the password is invalid for the user name, Scholarship Holder must re-login.
1.2.	Scholarship Holder could view the details of his/her Yön-Der.
1.2.1.	Scholarship Holder could communicate with his/her Yön-Der.
1.3.	Scholarship Committee can perform E-Mail operations.
1.4.	Scholarship Committee can perform message operations.
1.5.	Scholarship Committee can edit profile.

3.2.7.	Volunteer
Use Case:
-	Login
-	Register 
-	List Project Operations
-	List Attending Projects
-	List New Coming Projects
-	Choose Projects to Participate
-	Select Project Activities
-	List Attended Projects
-	Provide Feedback
-	Perform E-Mail Operations
-	Perform Message Operations
-	Edit Profile



Diagram:
 
Figure 7: Use case diagram of Volunteer.
Brief Description: 
Volunteer is able to perform main operations, which explained in Figure 8 volunteer use case diagram when s/he logins or registers to the system. These main functions are to list project operations, list attending projects, list new coming projects, choose projects to participate, select project activities, list attended projects, provide feedback, perform e-mail operations, perform message operations, and edit his/her profile.
Initial Step by Step Description: 
1.	Volunteer needs to register to the system. 
1.1.	If NGO Head approves her/his volunteering then, s/he can use following functions.
2.	Volunteer should login by the Login Interface.
2.1.	If the password is invalid for the user name, volunteer must re-login. 
2.2.	Volunteer can list all project operations. 
2.2.1.	Volunteer can list her/his attending projects.
2.2.2.	Volunteer can list upcoming projects.
2.2.2.1.	Volunteer can choose the project that s/he wants to participate.
2.2.2.2.	Volunteer can select project activities that s/he would like to perform.
2.2.3.	Volunteer can list attended projects.
2.2.4.	Volunteer can provide feedback about the projects s/he took place. 
2.2.5.	Volunteer can perform E-Mail operations.
2.2.6.	Volunteer can perform message operations.
2.2.7.	Volunteer can edit profile.

3.2.8.	Schoolmaster
Use Case:
-	Login
-	List Invitations(extend)
-	List Unanswered Invitations
-	List Approved Invitations
-	List Rejected Invitations
-	View the Details of Invitation
-	Reply Invitations
-	View Activity List and Schedule 
-	Specify Requirements
-	Give Approvals to Students Selected by HST
-	Add Student to Project
-	Add Host School Teacher to Project
-	Provide Feedback
-	Invite İLKYAR for Project
-	Suggest Successful Students for Scholarship 
-	Suggest Successful Students for Projects
-	Perform E-Mail Operations
-	Perform Message Operations
-	Edit Profile



Diagram:
 
Figure 8: Use case diagram of Schoolmaster.
Brief Description: 
Schoolmaster use case diagram (Figure 3) explains the main operations that a Schoolmaster can perform when s/he logins to the system. Schoolmaster can perform functions such that list invitations, list unanswered invitations, list approved invitations, list rejected invitations, view the details of invitation, reply invitations, view activity list and schedule, specify requirements, give approvals to students selected by HST, add student to project, add Host School Teacher to project, provide feedback, invite İLKYAR for project, suggest successful students for scholarship, perform e-mail operations, perform message operations and edit his/her profile.
Initial Step by Step Description: 
1.	Schoolmaster should login the system.
1.1.	If the password is invalid for the user name, Schoolmaster must re-login.
1.2.	Schoolmaster can list all project invitations that are sent from İLKYAR.
1.2.1.	Schoolmaster can list the unanswered project invitations.
1.2.1.1.	Schoolmaster can reply project invitations.
1.2.1.2.	Schoolmaster can view the details of project invitation.
1.2.2.	Schoolmaster can list the rejected project invitations.
1.2.2.1.	Schoolmaster can view the details of rejected project invitation.
1.2.3.	Schoolmaster can list the approved project invitations.
1.2.3.1.	Schoolmaster can view the details of approved project invitation.
1.2.3.2.	Schoolmaster can view activity list and schedule of the related project.
1.2.3.3.	Schoolmaster can specify requirements of the related project.
1.2.3.4.	Schoolmaster can give approvals to Students selected by HST for related project to guarantee that selected Student is allowed to participate to project by his family.
1.2.3.5.	Schoolmaster can add Student to the related project.
1.2.3.6.	Schoolmaster can add HST to related project.
1.3.	Schoolmaster can provide feedback for the project s/he participates.	
1.4.	Schoolmaster can invite İLKYAR for project.
1.5.	Schoolmaster can suggest successful Students for scholarship.
1.6.	Schoolmaster can suggest successful Students for projects.
1.7.	Schoolmaster can perform e-mail operations.
1.8.	Schoolmaster can perform message operations using message service in system.
1.9.	Schoolmaster can edit his/her profile as s/he wishes.





3.2.9.	Host School Teacher
Use Case:
-	Login
-	View Activity List and Schedule 
-	Suggest Successful Students for Scholarship 
-	Suggest Successful Students for Projects
-	Provide Feedback
-	Perform E-Mail Operations
-	Perform Message Operations
-	Edit Profile
Diagram:
 
Figure 9: Use case diagram of Host School Teacher.
Brief Description: 
Host School Teacher use case diagram (Figure 2) explains the main operations that a Host School Teacher can perform when s/he logins to the system. Host School Teacher can perform functions such that view activity list and schedule, suggest successful students for scholarship, suggest successful students for projects, provide feedback, perform e-mail operations, perform message operations and edit his/her profile.
Initial Step by Step Description: 
1.	Host School Teacher should enter the system with login.
1.1.	If the password is invalid for the user name, Host School Teacher must re-login.
1.2.	Host School Teacher can view activity list and schedule that belongs to his/her school.
1.3.	Host School Teacher can suggest successful students for scholarship.
1.4.	Host School Teacher can suggest successful students for projects.
1.5.	Host School Teacher can provide feedback for projects that took part in.
1.6.	Student can perform e-mail operations.
1.7.	Student can perform message operations using message service in system.
1.8.	Student could edit his/her profile as s/he wishes.

3.2.10.	Student
Use Case:
-	Login
-	List Scholarship Options
-	Apply for Scholarship(extend)
-	Provide Feedback
-	Perform E-Mail Operations
-	Perform Message Operations
-	Edit Profile








Diagram:
 
Figure 10: Use case diagram of Student.
Brief Description: 
Student use case diagram (Figure 1) explains the main operations that a student can perform when s/he logins to the system. Student can perform functions such that list scholarship options, apply for scholarship, provide feedback, perform e-mail operations, perform message operations and edit his/her profile.
Initial Step by Step Description: 
1.	Student should enter the system with login.
1.1.	If the password is invalid for the user name, student must re-login.
1.2.	Student can list the scholarship options that s/he desires to apply. 
1.3.	Student can apply for any scholarship option.
1.4.	Student can provide feedback for projects that took part in.
1.5.	Student can perform e-mail operations.
1.6.	Student can perform message operations using message service in system.
1.7.	Student could edit his/her profile as s/he wishes.

3.3.	Performance Requirement
I-NGO Project aims to support at least 50 users’ usage simultaneously without any error occurred.  

3.4.	Software System Attributes
3.4.1.	Portability
The system could be used both in Web, Android and iOS platforms. The minimum operating system requirements are Windows 7, Windows 8.1 or later, Windows 10 on Web; Android 9.0 Pie and later versions and iOS 12.0 and later versions
3.4.2.	Usability
The system is developed as user-friendly interface. Hence, every user at each category can use the system efficiently. Thus, thanks to the reminders; user could perform actions easily.

3.5.	Safety Requirement
Since the system contains a payment system for scholarship/donation activities, the users should be careful about data security. 

4.	REFERENCES

[1] Rouse, M. (2018, 11 19). NGO (non-governmental organization). Retrieved from TechTarget: https://whatis.techtarget.com/definition/NGO-non-governmental-organization

[2] University of Nevada. (2018, 11 20). What Are Intelligent Systems? Retrieved from University of Nevada, Reno: https://www.unr.edu/cse/prospective-students/what-are-intelligent-systems


https://drive.google.com/open?id=1fHY_lAeFR0znb1BpIikWk1gkWGZeytU_