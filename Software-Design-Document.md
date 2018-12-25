1. INTRODUCTION
NGOs are non-profit and voluntariness-based groups organized in the fields of social development, human rights and the environment at different levels such local, national or international. In spite of the fact that they share a few attributes with state and private sector organizations, NGOs have particular organizational features. They manage relationships with various actors, run different projects and face special challenges. At this point, NGO management differs from business management and public-sector administration. Management of NGOs is complex in terms of design and implementation of such systems. This project aims to develop a non-profitable NGO (Non-Governmental Organization) management system by developing client interfaces and efficient-multi server implementations. This document indicates the software design of the project. In the “Architecture Design” section, design approach is discussed and the project’s work plan is indicated. In addition, mockups of the system are designed and explained in this report. 
1.1.	Purpose
The aim of Software Design Document is to provide details of Intelligent NGO (I-NGO) Management System Project. This project is designed for ILKYAR, which is an NGO serves an education era in Turkey. The system implementation is expected to be in the form of a server-client model in the form of a cloud service. The system controls volunteer membership (join/leave), participation request for a particular project, approval of participation, project details and schedule, etc. There are several client roles and each needs a different interface. Each interface and properties of the system are designed and explained in this report. 
1.2.	Scope
I-NGO management system is a server-client model system in the form of a cloud service. Its purpose to ease NGOs management system and make them run their all processes via this software. Functions specified according to participants. Each participant needs different interfaces. This report indicates designs, which are categorized by functions. Client could be mobile (IOS, Android) as well immobile (desktop or laptop). Thus, three type of designs such Web, Android and iOS demonstrated in the report. 
1.3.	Glossary
Term	Definition
NGO	Non-Governmental Organization (NGO) is a citizen-based association that works independently of the government and is often used to provide resources or to serve certain social or political purposes [1].
I-NGO Management System 	It is a server-client model system in the form of a cloud service, controlling participant activities such as volunteer membership (join/leave), participation request for a particular project, approval of participation, project details and schedule, etc. 
Intelligent System	Technologically advanced machines that can perceive their environment, interact with users via interfaces and react to the world around them [2].
ILKYAR	It is an NGO serves an education era in Turkey.
Participant 	A user interacts with the interfaces.
Interface	It is the program, which enables user to interact with a computer [3]. 

2. ARCHITECTURE DESIGN
2.1. I-NGOS Design Approach

I-NGOS Project is developed using Scrum methodology; since, it provides better scheduling and controlling of the project. To apply an agile methodology, it is enough to understand the proper perspective of the system design. Then, details should be divided into aspects. Incremental design reduces the cost of changes. This method emphasizes real-time communication and face-to-face discussion with NGO. Besides, as the NGO is on site, team gets feedback instantly so, identifies the areas for improvement and can revise their practices, so continuous integration and tests are provided. Scrum process helps the NGO to enlarge the quality of software, expect and manage better with changes, render better predictions while spending less time to form software, control the project schedule and state easily. High value features are evolved and delivered to NGO quickly with short cycles. Team members enjoy work, since the nonproductive work reduced, and see their work valued and used which increases their motivation. Scrum makes alignment of development work and NGO’s needs easier by re-prioritizing work frequently, to ensure maximum valued delivery. Besides, it helps to monitor the project easily, catch and address the issues quickly. The meetings are scheduled weekly with the project advisors. Team members communicate with each other daily (around 15 mins) to figure out the information flow. Scrum methodology has 3 main roles which provides the work balance between project members. The Product Owner is responsible for the vision of a product, the gathering and the prioritization of the requirements, control over the budget and the ROI [4]. Scrum master is known as guardian of Scrum Team, someone that resolves impediment and have control over the scrum processes [2]. Therefore, Scrum Team is the team that develops the project. Therefore, to manage project better; a desktop Scrum application MeisterTask is used. Hence, to do lists, in progress tasks, done tasks are determined obviously thanks to the application. During the project, the tasks are divided into sprints and all of these sprints form sprint backlogs. Feedbacks are given at the end of each sprint by the project advisors.  Then, to observe the enhancements intentionally the scrum board structure is being observed. On this board, each column reflects the level of each sprint. To illustrate, “To Do” column refers to the all sprints that has not started yet. The “In Progress” column refers to the sprints that are still handling. And the third column “Done” yields to the completed sprints. By using this technique, the flow of the project could be observed simultaneously and continuous improvement is operated successfully. 

 
Figure 1 MeisterTask usage as Scrum Board.

    
 
Figure 2 Script detail example on Scrum Board





On the Gannt chart below, the work plan of the project is reflected for only CENG-407 content. According to the Gantt chart the most busiest section is the SDD part; since, the designs of Web, Android and iOS platforms were accomplished on Balsamiq Mockups. Each detail and user functions that specified in SRS were handled on mockup designs. After completing the modeling phase, test and release operations were done at the end of each sprint. Since Scrum methodolody is used in the project, planning, modeling, testing and releasing are crucial steps that were handled.


 
Figure 3 Work Plan of the project

2.1.1. Class Diagram

 
Figure 4 Class Diagram of the system

Figure 4 mainly illustrates that the class diagram of the system in terms of each type of users defined. To hold the common qualifications, “Users” class is defined. The “Users” class includes common attributes and operations for each type of user; so, they are written as public; since, these class attributes and operations are accessible from other classes. By using inheritance property, NGO Head, Scholarship Committee, Donator, Volunteer, Scholarship Holder, Schoolmaster and Student are directed from Users class. However, Project Manager, Yön-Der and Host School Teacher is directed from NGO Head, Scholarship Committee and Schoolmaster seperately; since, they have an aggregation property. To illustrate, NGO Head can do every function that Project Manager can do and also it is same for Scholarship Committee – Yön-Der and Schoolmaster – Host School Teacher. The operations for Project Manager, Yön-Der and Host School Teacher (except Host School Teacher’s last operation) are written as protected; since, these class attributes and operations are accessable from the same class or from classes derived from them. Other classes such as NGO Head, Scholarship Committee, Donator, Volunteer, Scholarship Holder, Schoolmaster and Student’s class attributes and operations are written as private; since, they are only accessible from inside the class.
2.2. I-NGOS Interfaces
2.2.1. Profile Management
Summary: Profile management allows users to control their accounts. All users use profile management to login shown in Figure 5 for web and Figure 6 for Android/iOS, update personal information shown in Figure 7 and Figure 8-10 for Android/iOS and exit from the system.
 
Figure 5 Login for Web platform


 
Figure 6 Login for Android/iOS platform

 
Figure 7 Personal Information for Web platform

 
Figure 8 Personal Information for Android/iOS platform
 
Figure 9 Personal Information for Android/iOS platform (cont'd)
 
Figure 10 Personal Information for Android/iOS platform (cont'd)
This management system differs slightly due to user role. NGO head adds users such project manager, scholarship committee, scholarship holder, Yön-Der, schoolmaster, host schoolteachers and students. Its interface shown in Figure 11 and Figure 12 for Android/iOS. 
 
Figure 11 Add User for Web platform
 
Figure 12 Add User for Android/iOS
On the other hand, volunteers need to apply for volunteering. NGO head is able to see the applications and approve them, thus, volunteers are registered the system. Besides, donators register the system. 
Actor: NGO head, project manager, scholarship committee, scholarship holder, Yön-der, schoolmaster, host schoolteachers, students, volunteer, donator. 
Precondition: User must have a stable internet connection and visit the webpage or run the application.
Basic Sequence for Web:
1.	If user is donator and does not have an account, s/he registers. If user is volunteer and does not have an account, s/he applies for volunteering. 
a.	If volunteer applies for volunteering NGO head should approve volunteering request. 
2.	User logins to the system by entering her/his username and password.
3.	User is able to see her/his personal information by clicking “Profile” button placed at the right upper corner of the webpage.
4.	NGO head can list users by clicking “Kullanıcılar” tab, choosing user group and clicking “Listele” button.
5.	NGO head is able to add users by clicking “Ekle” button placed in “User” tab.
6.	User can exit from the system by clicking “Çıkış” button located at the right upper corner of the page. 
Basic Sequence for Android/iOS:
1.	If user is donator and does not have an account, s/he registers. If user is volunteer and does not have an account, s/he applies for volunteering. 
a.	If volunteer applies for volunteering NGO head should approve volunteering request. 
2.	User logins to the system by entering her/his username and password.
3.	User is able to see her/his personal information by clicking “Profile” button placed at the options menu.
4.	NGO head can list users by clicking “Kullanıcılar” button, choosing user group and clicking “Listele” button.
5.	NGO head is able to add users by clicking “Ekle” button placed in “Users” page.
6.	User can exit from the system by clicking “Çıkış” button located at the option menu.
Exception: Database connection can fail.
Post Conditions: None.
Priority: Low.
2.2.3. Project Management
Projects are the most important part of I-NGO management system. Project management consists of creating, editing and displaying project functions. Users manage projects by the ‘Projeler’ button shown in Figure 13 for Web platform and Figure 14 for Android/iOS platform. This button leads to “Projeler” tab shown in Figure 15 for Web platform and “Projeler” menu in Android/iOS platform shown in Figure 16. Sub-tabs depends on the user type, since not all of the users are able to create or update projects. 
 
Figure 13 Main page of NGO Head for Web platform
 
Figure 14 Main page of NGO Head for Android/iOS platform
 
Figure 15 "Projeler" tab for Web platform
 
Figure 16 "Projeler" menu
2.2.3.1. Creating a Project
Summary: User can create a new project and add details. Interfaces for creating a project function shown in Figure 17 and Figure 18. Details are added via pop-up screen at Web platform (Figure 19-20). At Android/iOS platform, details are added via new window shown in Figure 21-23.
 
Figure 17 Create a project at Web platform
 
Figure 18 Create a project at Android/iOS platform
Actor: NGO Head
Precondition: User must login to the system and click on “Projeler” button then, “‘Proje Oluştur’ tab. 
Basic Sequence for Web platform:
1)	The user must login to the system with related e-mail and password information.
2)	User must click on button “Projeler”.
3)	User must click “Proje Oluştur” tab.
4)	User must choose the project name from the combo box.
5)	User must choose project manager from the combo box.
6)	User must choose project start and end date from the date chooser.
7)	User must save the project. 
Exception: None
Post Conditions: After saving project, project should transferred to the ongoing projects list by the system automatically. 
Priority: High
Basic Sequence for Android/iOS platform: 
1)	The user must login to the system with related e-mail and password information.
2)	User must click on button “Projeler”.
3)	User must click “Proje Oluştur” button.
4)	User must choose the project name from the combo box.
5)	User must choose project manager from the combo box.
6)	User must choose project start and end date from the date chooser.
7)	User must save the project. 
Exception: None
Post Conditions: After saving project, project should transferred to the ongoing projects list by the system automatically. 
Priority: High
2.2.3.2. Adding Details to Project
Summary: User can add details via pop-up screen at Web platform (Figure 19-20). At Android/iOS platform, details are added via new window shown in Figure 21-23.

 
Figure 19 Add details at Web platform
 
Figure 20 Add details at Web platform (cont'd)
 
Figure 21 Add details at Android/iOS platform
 
Figure 22 Add details at Android/iOS platform (cont'd)
 
Figure 23 Add details at Android/iOS platform (cont'd)

Actor: NGO Head, Project Manager
Precondition: User must login to the system and click on “Projeler” button then, “‘Proje Oluştur’ tab or “Devam Eden Projeler” tab and “Düzenle” button. 
Basic Sequence for Web platform:
1)	The user must login to the system with related e-mail and password information.
2)	User must click on button “Projeler”.
3)	If user wants to create a new project and add details, user should follow the basic sequence for creating project, then click “Detay Ekle” button to add details. User must choose the project name from the combo box.
4)	If user wants to add details to ongoing projects, user should click on “Devam Eden Projeler” tab, and then click on “Düzenle” button. 
5)	User must choose city from the combo box.
6)	User must choose district from the combo box.
7)	User must choose school from the combo box.
8)	User must choose detail start and end date from the date chooser.
9)	User may add activities from the combo box.
10)	User may add materials from the combo box.
11)	User may add transportation details by choosing departure and arrival time from the date chooser.
a.	User must choose the transportation tab and type related information to related input box.
12)	User may add accommodation details by typing the inn’s name to input box.
a.	User must enter the number of people who will benefit accommodation. 
13)	User may add notes.
14)	User must save the project. 
Exception: None
Post Conditions: None 
Priority: High
Basic Sequence for Android/iOS platform: 
1)	The user must login to the system with related e-mail and password information.
2)	User must click on button “Projeler”.
3)	If user wants to create a new project and add details, user should follow the basic sequence for creating project, then click “Detay Ekle” button to add details. User must choose the project name from the combo box.
4)	If user wants to add details to ongoing projects, user should click on “Devam Eden Projeler” tab, and then click on “Düzenle” button. 
5)	User must choose city from the combo box.
6)	User must choose district from the combo box.
7)	User must choose school from the combo box.
8)	User must choose detail start and end date from the date chooser.
9)	User may add activities from the combo box.
10)	User may add materials from the combo box.
11)	User may add transportation details by choosing departure and arrival time from the date chooser.
a.	User must choose the transportation tab and type related information to related input box.
12)	User may add accommodation details by typing the inn’s name to input box.
a.	User must enter the number of people who will benefit accommodation. 
13)	User may add notes.
14)	User must save the project. 
Exception: None
Post Conditions: None 
Priority: High
2.2.3.3. Editing Project
Summary: User can edit a project and add details. Interfaces for editing a project function shown in Figure 24 and Figure 25. Details are added via pop-up screen at Web platform shown above in Figure 19-20. At Android/iOS platform, details are added via new window shown above in Figure 21-23.

 
Figure 24 Edit project at Web platform
 
Figure 25 Edit project at Android/iOS platform

Actor: NGO Head, Project Manager
Precondition: User must login to the system and click on “Projeler” button then, “Devam Eden Projeler” tab. 
Basic Sequence for Web platform:
1)	The user must login to the system with related e-mail and password information.
2)	User must click on button “Projeler”.
3)	User must click “Devam Eden Projeler” tab.
4)	User is able to choose the project from the grid to see its details on the right side as shown in Figure 24.
Exception: None
Post Conditions: After saving project, project should transferred to the ongoing projects list by the system automatically. 
Priority: High
Basic Sequence for Android/iOS platform:
1)	The user must login to the system with related e-mail and password information.
2)	User must click on button “Projeler”.
3)	User must click “Devam Eden Projeler” button.
4)	User can click “Düzenle” to choose the project from the grid to see its details.
5)	User is able to add new details to the project.
Exception: None
Post Conditions: After saving project, project should transferred to the ongoing projects list by the system automatically. 
Priority: High

2.2.3.4. Displaying Project
Summary: User can edit a project and add details. Interfaces for editing a project function shown in Figure 26 and Figure 27. Details are added via pop-up screen at Web platform shown above in Figure 19-20. At Android/iOS platform, details are added via new window shown above in Figure 21-23.

 
Figure 26 Display project at Web platform
 
Figure 27 Display project at Android/iOS platform

Actor: NGO Head, Project Manager, Volunteer
Precondition: User must login to the system and click on “Projeler” button then, “Tamamlanan Projeler” tab. 
Basic Sequence for Web platform:
1)	The user must login to the system with related e-mail and password information.
2)	User must click on button “Projeler”.
3)	User must click “Tamamlanan Projeler” tab.
4)	User is able to choose the project from the grid to see its details on the right side as shown in Figure 26.
Exception: None
Post Conditions: After saving project, project should transferred to the ongoing projects list by the system automatically. 
Priority: High
Basic Sequence for Android/iOS platform:
1)	The user must login to the system with related e-mail and password information.
2)	User must click on button “Projeler”.
3)	User must click “Tamamlanan Projeler” button.
4)	User can click “Detay” to choose the project from the grid to see its details.
Exception: None
Post Conditions: After saving project, project should transferred to the ongoing projects list by the system automatically. 
Priority: High
2.2.3.5. Feedback Mechanism Management
Summary: User can give feedback to projects that s/he took placed. 
 
Figure 28 Figure 28 Feedback interface for Web platform
 
Figure 29 Feedback interface for Android/iOS platform
Actor: Volunteer, Student
Precondition: The user must login to the system and click on “Geri Bildirim Ver” button. This button leads a feedback page, which are shown in Figure 28 and Figure 29 for different platforms. 
Basic Sequence for Web:
1)	The user must login to the system with related e-mail and password information.
2)	User must click on button “Geri Bildirim Ver”.
3)	User must choose the project.
4)	User needs to give feedbacks to questions.
5)	User may add a note. 
6)	User must save the feedback or is able to cancel.
Exception: None
Post Conditions: None 
Priority: Medium
Basic Sequence for Android/iOS platform:
1)	The user must login to the system with related e-mail and password information.
2)	User must click on button “Geri Bildirim Ver”.
3)	User must choose the project.
4)	User needs to give feedbacks to questions.
5)	User may add a note. 
6)	User must save the feedback or is able to cancel.
Exception: None
Post Conditions: None 
Priority: Medium
2.2.4. Communication Management
2.2.4.1. Communication via Message 
Summary: User can receive and send messages via message tab inside the application.
Actor: All users.
Precondition: The user must login to the system and click on “MESAJ” tab. If s/he would like to write new message, s/he must choose the user group first as it is shown in Figure 30 for Web and Figure 35 for Android and iOS. Then, the person whom the message is sent must be selected to write the message which is illustrated in Figure 31 for Web and Figure 36 for Android and iOS. After the writing the message, it is sent by clicking on “Gönder” button in Figure 32 for Web and Figure 37-38 for Android and iOS. If the user wants to see details of conversation, s/he should view them at the “Sohbetlerim” section in Figure 33 and 34 for Web, Figure 39-40-41-42 for Android and iOS.
Basic Sequence: 
1)	The user must login to the system with related e-mail and password information.
2)	The user must click on the “MESAJ” tab.
3)	If the user wants to send new message, s/he must select the user group at first.
4)	Then, the person should be selected.
5)	After typing the message, s/he must send the message by clicking the “Gönder” button.
6)	If the user wants to see the conversation details, s/he can see them at the “Sohbetlerim” section.
Exception: None 
Post Conditions: After sending the message, “Sohbetlerim” section should be re-organized.
Priority: High
 
Figure 30 Message operations on Web platform

 
Figure 31 Message operations on Web platform (cont'd)

 
Figure 32 Message operations on Web platform (cont'd)

 
Figure 33 Message operations on Web platform (cont'd)

 
Figure 34 Message operations on Web platform (cont'd)

 
Figure 35 Message operations on Android and iOS platforms
 
Figure 36 Message operations on Android and iOS platforms (cont'd)
 
Figure 37 Message operations on Android and iOS platforms (cont'd)
 
Figure 38 Message operations on Android and iOS platforms (cont'd)
 
Figure 39 Message operations on Android and iOS platforms (cont'd)
 
Figure 40 Message operations on Android and iOS platforms (cont'd)
 
Figure 41 Message operations on Android and iOS platforms (cont'd)

 
Figure 42 Message operations on Android and iOS platforms (cont'd)
2.2.4.2.	Communication via E-Mail 
Summary: User can receive and send messages via E-Mail tab inside the application.
Actor: All users.
Precondition: The user must login to the system and click on “E-MAIL” tab. If s/he would like to write new mail, s/he must fill the form on the page. Then, the person whom the message is sent must be selected to write the message. After the writing the message, it is sent by clicking on “Gönder” button. If the user wants to see the received, sent and deleted mails s/he can click the buttons seperately.
Basic Sequence: 
1)	The user must login to the system with related e-mail and password information.
2)	The user must click on the “E-MAIL” tab.
3)	If the user wants to send new mail, s/he must fill the form on the page.
4)	After typing the mail, s/he must send the message by clicking the “Gönder” button as it is shown in Figure 48.
5)	If the user wants to see the mails in Inbox, s/he should click on “Gelen E-Postalar” button as it is shown in Figure 43-44-47.
6)	If the user wants to see the sent mails, s/he should click on “Gönderilen E-Postalar” button as it is shown in Figure 45.
7)	If the user wants to see the deleted mails, s/he should click on “Çöp Kutusu” button as it is shown in Figure 46.
Exception: None 
Post Conditions: After each operation, mail boxes should be re-organized.
Priority: High
 
Figure 43 E-Mail Operations on Web platform

 
Figure 44 E-Mail Operations on Web platform (cont'd)

 
Figure 45 E-Mail Operations on Web platform (cont’d)

 
Figure 46 E-Mail Operations on Web platform (cont’d)
 
Figure 47 E-Mail Operations on Android and iOS platforms
 
Figure 48 E-Mail Operations on Android and iOS platforms (cont'd)

2.2.5. User Detail Management
2.2.5.1. User Listing & User Detail Accessing
Summary: User can list the other users that s/he would like to see details of if the user is allowed by the system.
Actor: All users.
Precondition: The user must login to the system and click on related tab.
Basic Sequence: 
1)	The user must login to the system with related e-mail and password information.
2)	The user must click on the “KULLANICILAR” button if s/he would like to see the list of his/her connections as it is shown in Figures 49-53.
3)	The user must select the related group, which s/he wants to list from the combo box which is illustrated in Figures 50-54.
4)	Then, the user should click on “Listele” button to see the list as it is shown in Figure 51.
5)	If the user wants to examine the details of a selected user, s/he can move on to the profile information by clicking on the user name on the list in Figures 52-55.
Exception: None 
Post Conditions: None
Priority: Low
 
Figure 49 User listing and user detail accessing on Web platform

 
Figure 50 User listing and user detail accessing on Web platform (cont'd)

 
Figure 51 User listing and user detail accessing on Web platform (cont'd)

 
Figure 52 User listing and user detail accessing on Web platform (cont'd)

 
Figure 53 User listing and user detail accessing on Andriod and iOS platforms
 
Figure 54 User listing and user detail accessing on Andriod and iOS platforms (cont'd)

 
Figure 55 User listing and user detail accessing on Andriod and iOS platforms (cont'd)
2.2.5.2. New User Adding 
Summary: User can add new user for the selected type of user group.
Actor: NGO Head, Project Manager, and Scholarship Comittee.
Precondition: The user must login to the system and click on related tab. Then the user must click on “Yeni Kullanıcı Ekle” button.
Basic Sequence: 
1)	The user must login to the system with related e-mail and password information.
2)	The user must click on the “KULLANICILAR” button if s/he would like to see the list of his/her connections.
3)	The user must select the related group which s/he wants to add to from the combobox.
4)	Then, the user must click on the “Yeni Kullanıcı Ekle” button.
5)	The user must enter the related information about the new user as it is shown in Figures 56 and 57.
6)	After entering all information, the user must click on “Kaydet” button.
Exception: None 
Post Conditions: The user list should be re-organized.
Priority: Medium
 
Figure 56 New user adding on Web platform
 
Figure 57 New user adding on Android and iOS platforms

2.2.5.3. Listing and Viewing Reports
Summary: User can list the reports about scholarship holders’ academic standings.
Actor: Scholarship Comittee, Yön-Der, and Scholarhip Holder.
Precondition: The user must login to the system and click on related tab. Then the user must click on “Raporları Listele” button as it is shown in Figures 58-61. Then, s/he should click on the report name that s/he would like to view as it is illustrated in Figures 59-52. Hence s/he can examine the reports as it is shown in Figures 60-63.
Basic Sequence: 
1)	The user must login to the system with related e-mail and password information.
2)	The user must click on the “Raporları Listele” button on detail page to list the reports.
3)	Then, the user must click on the report name that s/he would like to view.
Exception: None 
Post Conditions: None
Priority: Low
 
Figure 58 Listing and viewing reports on Web platform

 
Figure 59 Listing and viewing reports on Web platform (cont'd)

 
Figure 60 Listing and viewing reports on Web platform (cont’d)

 
Figure 61 Listing and viewing reports on Android and iOS platforms
 
Figure 62 Listing and viewing reports on Android and iOS platforms (cont'd)
 
Figure 63 Listing and viewing reports on Android and iOS platforms (cont'd)
2.2.5.4. Writing New Report
Summary: User can write new report about scholarship holders’ academic standings.
Actor: Yön-Der
Precondition: The user must login to the system and click on related tab. Then the user must click on “BURSİYERLERİM” tab. Then, s/he can write a new report about the related Scholarship Holder on detail page.
Basic Sequence: 
1)	The user must login to the system with related e-mail and password information.
2)	The user must click on the “BURSİYERLERİM” tab.
3)	Then, the user must click on the detail of related Scholarhip Holder.
4)	The user can write new report about the Scholarship Holder by using the form as it is shown in Figures 64-66.
5)	After writing the report, the user must save the record by clicking on “Kaydet” button as it is illustrated in Figures 65-67.
Exception: None 
Post Conditions: After saving the report, a validation message should be seen on the screen.
Priority: Medium
 
Figure 64 Writing new report on Web platform
 
Figure 65 Writing new report on Web platform (cont'd)

 
Figure 66 Writing new report on Android and iOS platforms

 
Figure 67 Writing new report on Android and iOS platforms (cont'd)
2.3. Entity Relationship Diagram
An entity relationship (ER) diagram illustrated in the Figure 68 indicates the relation between entities within a system. In this design, there are twenty-seven entities relating with each other. Since the figure pressed to allow seeing the whole picture, details are explained by the extended pieces of the Figure 69-73. 


  
Figure 68 Entity Relationship Diagram
 “PROJECTS” entity have “DETAILS” and each detail includes accommodation details, transportation details activities and requirements as shown in Figure 70-72.
 
Figure 69 First piece of Figure 68
Project manager can edit projects and details. Besides, NGO Head is able to create and edit projects and details. S/he can approve or reject volunteer applications as well indicated by Figure 70. 
 
Figure 70 Second piece of Figure 68


 
Figure 71 Third piece of Figure 68
“USERS” entity related with the “ADDRESS” and “ROLES” shown in Figure 72.
 
Figure 72 Fourth piece of Figure 68


 
Figure 73 Fifth peice of Figure 68
4. ENVIRONMENT 
In the project, for the software design pre-working Balsamiq Mockups is used to illustrate each platform separately and effectively. It is essential for the flow of the project to observe and examine the requirements and other issues. Also, to draw the Use Case Diagrams and Class Diagrams; Creately: Diagram Maker online drawing application is used. On the following of the project, Visual Studio ASP.NET Framework is planned to use for Web platform design and development by using C# programming language. Therefore, while developing the mobile application on Android and iOS, a Visual Studio extension Xamarin is planned to use. Owing to the fact that the project is managed by using Scrum methodology, a Microsoft Store Windows application MeisterTask is preferred to use to follow the sprints. 
REFERENCES
[1] Rouse, M. (2018, 11 19). NGO (non-governmental organization). Retrieved from TechTarget: https://whatis.techtarget.com/definition/NGO-non-governmental-organization

[2] University of Nevada. (2018, 11 20). What Are Intelligent Systems? Retrieved from University of Nevada, Reno: https://www.unr.edu/cse/prospective-students/what-are-intelligent-systems
[3] Interface. (2018, December 9). Retrieved from Cambridge Dictionary: https://dictionary.cambridge.org/dictionary/english/interface
[4] Scrum Master Job Descriptions and Responsibilities In Agile Methodology. (2018, 12 07). Retrieved from Yodiz: https://www.yodiz.com/blog/scrum-master-job-descriptions-and-responsibilities-in-agile-methodology/
[5] Scrum Master Job Descriptions and Responsibilities In Agile Methodology. (2018, 12 07). Retrieved from Yodiz: https://www.yodiz.com/blog/scrum-master-job-descriptions-and-responsibilities-in-agile-methodology/

