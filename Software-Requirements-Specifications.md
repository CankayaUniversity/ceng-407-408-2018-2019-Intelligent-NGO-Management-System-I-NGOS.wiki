<h1 style="text-align: center; line-height: 150%;"><strong><span style="font-size: 20.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">&Ccedil;ANKAYA UNIVERSITY</span></strong></h1>
<p style="text-align: center;"><strong><span style="font-size: 18.0pt; line-height: 107%; font-family: 'Times New Roman',serif;">COMPUTER ENGINEERING DEPARTMENT</span></strong></p>
<p style="text-align: center;"><strong><span style="font-size: 20.0pt; line-height: 107%; font-family: 'Times New Roman',serif;">&nbsp;</span></strong></p>
<p style="text-align: center;"><strong><span style="font-size: 16.0pt; line-height: 107%; font-family: 'Times New Roman',serif;">CENG &ndash; 407 / SENIOR PROJECT</span></strong></p>
<h1 style="text-align: center; line-height: 150%;"><strong><span style="font-size: 32.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">&nbsp;</span></strong></h1>
<h1 style="text-align: center; line-height: 150%;"><strong><span style="font-size: 32.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">SOFTWARE REQUIREMENTS SPECIFICATIONS</span></strong></h1>
<p style="text-align: center;">&nbsp;</p>
<p style="text-align: center;">__________________________________________________________________________________</p>
<p style="text-align: center;"><strong><span style="font-size: 14.0pt; line-height: 107%;">INTELLIGENT NON &ndash; GOVERNMENTAL ORGANIZATION MANAGEMENT SYSTEM / (I-NGOS)</span></strong></p>
<p style="margin-left: 180.0pt; text-align: center; text-indent: 36.0pt;"><strong><span style="font-size: 14.0pt; line-height: 107%;">&nbsp;</span></strong></p>
<p style="margin-left: 180.0pt; text-align: center; text-indent: 36.0pt;"><strong><span style="font-size: 14.0pt; line-height: 107%;">&nbsp;</span></strong></p>
<p style="margin-left: 180.0pt; text-align: center; text-indent: 36.0pt;"><strong><span style="font-size: 14.0pt; line-height: 107%;">&nbsp;</span></strong></p>
<p style="margin-left: 180.0pt; text-align: center; text-indent: 36.0pt;"><strong><span style="font-size: 14.0pt; line-height: 107%;">&nbsp;</span></strong></p>
<p style="text-align: center;"><strong>by</strong></p>
<p style="text-align: center;"><strong><span style="font-size: 16.0pt; line-height: 107%;">Gizem ULUĞ / 201312066</span></strong></p>
<p style="text-align: center;"><strong><span style="font-size: 16.0pt; line-height: 107%;">&Ouml;zge K&Ouml;KT&Uuml;RK / 201312046</span></strong></p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<ol style="margin-top: 0cm;">
<li style="color: black; line-height: 150%; border: none;"><strong><span style="font-size: 16.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">INTRODUCTION</span></strong></li>
</ol>
<p style="text-align: justify; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Non-Governmental Organizations (NGOs) are complex organizations to manage. This project aims to ease NGOs&rsquo; management process via Intelligent Non-Governmental Organization Management Systems, which will be called as I-NGOs management system hereupon.&nbsp; </span></p>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%;"><strong><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Purpose</span></strong></li>
</ul>
<p style="text-align: justify; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">This document&rsquo;s purpose is to describe the software requirements specifications of I-NGOs management system. First of all, the scope of project is explained. In this part, some terms, commonly used during the project, are explained and attached to the glossary.&nbsp; Overall description part aims to give the perspective of the product and the system. In the following section, development methodology, which is applied during the project is explained.&nbsp; Moreover, user characteristics are explained. In the requirements specification section, external interface requirements, functional requirements and performance requirements are given in detail. This section includes technical details and use cases briefly for software developers.</span></p>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%;"><strong><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scope of Project</span></strong></li>
</ul>
<p style="text-align: justify; line-height: 150%; margin: 0cm 0cm 9.0pt 0cm;"><span style="line-height: 150%;">NGO can be defined as non-profit and voluntariness-based group, which is organized in the fields of social development, human rights and the environment at different levels such local, national or international. In spite of the fact that they share a few attributes with state and private sector organizations, NGOs have particular organizational features. They manage relationships with various actors, run different projects and face special challenges. At this point, NGO management differs from business management and public-sector administration.&nbsp; Management of NGOs is complex in terms of design and implementation of such systems. This project aims to </span><span style="background: white;">a&nbsp;<em><strong>non-profitable NGO (Non-Governmental Organization) management system</strong></em></span><span style="line-height: 150%;"> by developing client interfaces and efficient-multi serve implementations. </span><span style="background: white;">The vision is to design a generic system to adapt other NGOs according to their nature. On the other hand, the mission is to develop Intelligent NGOs management system for ILKYAR. It is an NGO serves an education era in Turkey. The purpose of ILKYAR is to provide motivation to keep students, who have relatively limited opportunities, excited about their education and contribute their academic lives without carrying any political concern, and to realize the activities by knowing that people are equal. The system implementation is expected to be in the form of a server-client model in the form of a cloud service. The system controls volunteer membership (join/leave), participation request for a particular project, approval of participation, project details and schedule, etc. There are several client roles and each needs a different interface. The system is expected to learn from every project to become more intelligent in providing feedback in organizing future projects and controlling the participation for both volunteers and target organization (school or others). Client could be mobile (IOS, Android) as well immobile (desktop or laptop). </span></p>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%;"><strong><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Glossary</span></strong></li>
</ul>
<table style="width: 464.95pt; margin-left: -.5pt; border-collapse: collapse;" width="620">
<tbody>
<tr style="height: 16.65pt;">
<td style="width: 206.5pt; border: solid black 1.0pt; padding: 0cm 3.5pt 0cm 3.5pt; height: 16.65pt;" width="275">
<p style="margin-bottom: .0001pt; line-height: 150%;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Term</span></strong></p>
</td>
<td style="width: 258.45pt; border: solid black 1.0pt; border-left: none; padding: 0cm 3.5pt 0cm 3.5pt; height: 16.65pt;" width="345">
<p style="margin-bottom: .0001pt; line-height: 150%;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Definiton</span></strong></p>
</td>
</tr>
<tr style="height: 16.65pt;">
<td style="width: 206.5pt; border: solid black 1.0pt; border-top: none; background: #D9D9D9; padding: 0cm 3.5pt 0cm 3.5pt; height: 16.65pt;" width="275">
<p style="margin-bottom: .0001pt; line-height: 150%;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">NGO</span></strong></p>
</td>
<td style="width: 258.45pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; background: #D9D9D9; padding: 0cm 3.5pt 0cm 3.5pt; height: 16.65pt;" width="345">
<p style="margin-bottom: .0001pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Non-Governmental Organization (NGO) is a citizen-based association that works independently of the government and is often used to provide resources or to serve certain social or political purposes [1].</span></p>
</td>
</tr>
<tr style="height: 16.65pt;">
<td style="width: 206.5pt; border: solid black 1.0pt; border-top: none; padding: 0cm 3.5pt 0cm 3.5pt; height: 16.65pt;" width="275">
<p style="margin-bottom: .0001pt; line-height: 150%;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">I-NGO Management Sytem </span></strong></p>
</td>
<td style="width: 258.45pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; padding: 0cm 3.5pt 0cm 3.5pt; height: 16.65pt;" width="345">
<p style="margin-bottom: .0001pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">It is a server-client model system in the form of a cloud service, controlling participant activities such as volunteer membership (join/leave), participation request for a particular project, approval of participation, project details and schedule, etc. </span></p>
</td>
</tr>
<tr style="height: 16.65pt;">
<td style="width: 206.5pt; border: solid black 1.0pt; border-top: none; background: #D9D9D9; padding: 0cm 3.5pt 0cm 3.5pt; height: 16.65pt;" width="275">
<p style="margin-bottom: .0001pt; line-height: 150%;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Intellligent System</span></strong></p>
</td>
<td style="width: 258.45pt; border-top: none; border-left: none; border-bottom: solid black 1.0pt; border-right: solid black 1.0pt; background: #D9D9D9; padding: 0cm 3.5pt 0cm 3.5pt; height: 16.65pt;" width="345">
<p style="margin-bottom: .0001pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Technologically advanced machines that can perceive their environement, interract with users via interfaces and react to the world around them [2].</span></p>
</td>
</tr>
<tr style="height: 16.65pt;">
<td style="width: 206.5pt; border-top: none; border-left: solid black 1.0pt; border-bottom: solid windowtext 1.0pt; border-right: solid black 1.0pt; padding: 0cm 3.5pt 0cm 3.5pt; height: 16.65pt;" width="275">
<p style="margin-bottom: .0001pt; line-height: 150%;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">ILKYAR</span></strong></p>
</td>
<td style="width: 258.45pt; border-top: none; border-left: none; border-bottom: solid windowtext 1.0pt; border-right: solid black 1.0pt; padding: 0cm 3.5pt 0cm 3.5pt; height: 16.65pt;" width="345">
<p style="margin-bottom: .0001pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">It is an NGO serves an education era in Turkey.</span></p>
</td>
</tr>
<tr style="height: 16.65pt;">
<td style="width: 206.5pt; border-top: none; border-left: solid windowtext 1.0pt; border-bottom: solid windowtext 1.0pt; border-right: solid black 1.0pt; background: #D9D9D9; padding: 0cm 3.5pt 0cm 3.5pt; height: 16.65pt;" width="275">
<p style="margin-bottom: .0001pt; line-height: 150%;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Participant </span></strong></p>
</td>
<td style="width: 258.45pt; border-top: none; border-left: none; border-bottom: solid windowtext 1.0pt; border-right: solid windowtext 1.0pt; background: #D9D9D9; padding: 0cm 3.5pt 0cm 3.5pt; height: 16.65pt;" width="345">
<p style="margin-bottom: .0001pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">A user interacts with the interfaces.</span></p>
</td>
</tr>
</tbody>
</table>
<p style="line-height: 150%; border: none; margin: 0cm 0cm .0001pt 36.0pt;"><strong><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">&nbsp;</span></strong></p>
<ol style="margin-top: 0cm;">
<li style="color: black; margin-bottom: .0001pt; line-height: 150%; border: none;"><strong><span style="font-size: 16.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">OVERALL</span></strong> <strong><span style="font-size: 16.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">DESCRIPTION</span></strong></li>
</ol>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 36.0pt;"><strong><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Product Perspective</span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">I-NGO management system is a </span><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">server-client model system in the form of a cloud service. Its purpose to ease NGOs management system and make them run their all processes via this software. Functions specified according to participants. Each participant needs different functions so different interfaces. </span></p>
<ul>
<li style="margin-bottom: .0001pt; text-indent: -18.0pt; line-height: 150%; border: none;"><strong><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Participants</span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">There are ten types of participant, who are supposed to interact with I-NGO management system. Functional requirements identified according to these participants. All participants are supposed to read and understand Turkish language, because I-NGOs management system language is Turkish. </span></p>
<ul>
<li style="text-align: justify; text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">NGO Head</span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">NGO Head is the head of NGO responsible for administration. One of main responsibility is to manage users by adding new users, listing existing ones and authenticate them according to their roles in the NGO. Furthermore, s/he creates, edits, displays projects and project schedule, manages logistics and materials sent to schools within the scope of projects. </span></p>
<ul>
<li style="text-align: justify; text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Project Manager</span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">NGO Head adds Project Manager to the system. System allows creating more than one project manager. Project managers are responsible for editing the projects assigned to them and their schedules. They decide tasks needed in the projects, designates volunteers to projects, communicates with the related schoolmaster and manages logistic functions. </span></p>
<ul>
<li style="text-align: justify; text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Scholarship Committee </span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Scholarship Committee must be added by NGO Head. There might be more than one Scholarship Committee user. They appoint scholarship holders and Y&ouml;n-Der and manage relations between scholarship holders.</span></p>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Y&ouml;n-Der</span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Y&ouml;n-Der is a person who is responsible from scholarship holders&rsquo; education background. Scholarship Committee appoints scholarship holders to Y&ouml;n-Der. Y&ouml;n-Der monitors scholarship holders, communicates with them and creates report about them via I-NGOs management system.&nbsp; &nbsp;&nbsp;</span></p>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Donator</span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Donator contributes to NGO and provide fund for scholarships. Donator differs from other participants at the point of registration. Donator must register to system by her/himself. I-NGOs management system keep the records of donations. Donator is able to choose type of donation and scholarship holder to donate. </span></p>
<ul>
<li style="text-align: justify; text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Scholarship Holder</span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Scholarship Holders receives financial aid from the NGO. Scholarship Holders are registered by NGO Head to the system. They must fulfill their personal information and upload their transcripts or needed documents. Y&ouml;n-Der might be appointed them through the system, and then they become able to communicate with her/him. </span></p>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Volunteer</span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Volunteer freely offers to take part in NGO and its projects. S/he needs to apply for volunteering. If their application is approved, they become able to participate projects. &nbsp;</span></p>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Schoolmaster</span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Schoolmaster is the head of school that the NGO visits during its projects. NGO Head registers schoolmaster to the system. Schoolmaster is able to communicate with the NGO, reply its invitations, invite the NGO and suggest successful students for scholarships through the I-NGO management system. </span></p>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Host School Teacher</span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Host school teacher is the teacher where the NGO carries out its projects. Host school teachers can follow project details and suggest successful students for scholarships via the system. </span></p>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Student</span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Student is the user who participates projects when NGO visits their school. S/he is able to provide feedback and apply for scholarships. </span></p>
<p style="margin-bottom: .0001pt; text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">&nbsp;</span></p>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 36.0pt;"><strong><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Development Methodology</span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">I-NGOS Project is developed using Scrum methodology; since, it provides better scheduling and controlling of the project. To apply an agile methodology, it is enough to understand the proper perspective of the system design. Then, details should be divided into aspects. Incremental design reduces the cost of changes. This method emphasizes real-time communication and face-to-face discussion with NGO. Besides, as the NGO is on site, team gets feedback instantly so, identifies the areas for improvement and can revise their practices, so continuous integration and tests are provided. Scrum process helps the NGO to enlarge the quality of software, expect and manage better with changes, render better predictions while spending less time to form software, control the project schedule and state easily. High value features are evolved and delivered to NGO quickly with short cycles. Team members enjoy work, since the nonproductive work reduced, and see their work valued and used which increases their motivation. Scrum makes alignment of development work and NGO&rsquo;s needs easier by re-prioritizing work frequently, to ensure maximum valued delivery. Besides, it helps to monitor the project easily, catch and address the issues quickly. Project tasks are divided into sprints. Feedbacks are given at the end of each sprint by the project advisors. The meetings are scheduled weekly with the project advisors. Team members communicate with each other daily (around 15 mins) to figure out the information flow. Therefore, to manage project better; a desktop Scrum application MeisterTask is used. Hence, the stories, to do lists, in progress tasks, done tasks and verified tasks are determined obviously thanks to the application. </span></p>
<ol style="margin-top: 0cm;">
<li style="color: black; margin-bottom: .0001pt; line-height: 150%; border: none;"><strong><span style="font-size: 16.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">REQUIREMENTS SPECIFICATION</span></strong></li>
</ol>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 36.0pt;"><strong><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">External Interface Requirements</span></strong>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">User Interfaces</span></strong></li>
</ul>
</li>
</ul>
<p style="margin-bottom: .0001pt; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">The user interface is decided as it will be performed on both Web, Android and iOS platforms</span><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">.</span></p>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Hardware Interfaces</span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">The system might require a barcode reader to scan the barcodes of the materials in depot. In addition to this, to use the system on Android or iOS, any smartphone or tablet which uses Android or iOS is needed.&nbsp;&nbsp; </span></p>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Software Interfaces</span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">To use barcode reader, some barcode reader software may be required. </span></p>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Communications Interfaces</span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">No external communications interfaces are required.</span></p>
<p style="line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">&nbsp;</span></p>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 36.0pt;"><strong><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Functional Requirements</span></strong>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">NGO Head</span></strong></li>
</ul>
</li>
</ul>
<p style="text-indent: 35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Use Case:</span></u></strong></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Login</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; List Project Operations</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Create Project</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Create Project Schedule</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; List Completed Projects</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; List Ongoing Projects</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Edit Projects</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; View Project Schedule</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Edit Project Schedule</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Manage Logistic Functions</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Manage Materials Sent</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; List Project Managers</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; View Details of Project Manager</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Add Project Manager</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Appoint Project Manager to Project</span></p>
<p style="line-height: 150%; margin: 0cm 0cm .0001pt 36.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; List Scholarship Committee</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; View Details of Scholarship Committee Member</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Add Scholarship Committee</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; List Y&ouml;n-Ders</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; View Details of Y&ouml;n-Der</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Add Y&ouml;n-Der</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; View Y&ouml;n-Der Reports</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; List Schoolmasters</span></p>
<p style="line-height: 150%; margin: 0cm 0cm .0001pt 36.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; View Details of Schoolmaster</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Add Schoolmaster</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; List Host School Teachers</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; View Details of Host School Teachers</span></p>
<p style="line-height: 150%; margin: 0cm 0cm .0001pt 36.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; List Students</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; View Details of Student</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; List Volunteers</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; List Volunteering Applications</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Approve Volunteering </span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Reject Volunteering</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; View Details of Volunteer</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; List Donators</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; View Details of Donators</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; List Scholarship Holders</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; View Details of Scholarship Holders</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Add Scholarship Holders</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Authenticate Users</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">- &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; List Invitation Requests</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">- &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Approve Invitation Requests</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">- &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Reject Invitation Request</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Perform E-Mail Operations</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Perform Message Operations</span></p>
<p style="margin-bottom: .0001pt; text-indent: 36.0pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Edit Profile</span></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Diagram:</span></u></strong></p>
<p style="margin-bottom: 10.0pt; text-align: center; line-height: 150%; border: none;"><em><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: #44546a;">Figure 1: Use case diagram of NGO Head.</span></em></p>
<p style="text-align: justify; text-indent: 36.0pt; line-height: 150%; border: none;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Brief Description: </span></u></strong></p>
<p style="text-align: justify; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: #222222; background: white;">NGO Head is able to perform main operations, which is explained in Figure 4, NGO Head use case diagram when s/he logins to the system. These main functions are to </span><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; background: white;">list project operations, create project, create project schedule, list completed projects, list ongoing projects, edit projects, view project schedule, edit project schedule, manage logistic functions, manage materials sent, list Project Managers, view details of Project Manager, add Project Manager, appoint Project Manager to project, list Scholarship Committee, view details of Scholarship Committee member, add Scholarship Committee, list Y&ouml;n-Ders, view details of Y&ouml;n-Der, add Y&ouml;n-Der, view Y&ouml;n-Der reports, list Schoolmasters, view details of Schoolmaster, add Schoolmaster, list Host School Teachers, view details of Host School Teachers, list Students, view details of Student, list Volunteers, list volunteering applications, approve volunteering, reject volunteering, view details of Volunteer, list Donators, view details of Donators, list Scholarship Holders, view details of Scholarship Holders, add Scholarship Holders, authenticate users, perform e-mail operations, perform message operations, and edit his/her profile.</span></p>
<p style="text-align: justify; text-indent: 36.0pt; line-height: 150%; border: none;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Initial Step by Step Description:</span></u></strong></p>
<ol>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 18.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head should login by the Login Interface.</span>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">If the password is invalid for the user name, NGO Head must re-login.&nbsp;</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can list project operations.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can create project.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 106.85pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can create project schedule</span></li>
</ul>
</li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can list completed projects.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can list ongoing projects.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 106.85pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can edit projects.</span>
<ul>
<li style="text-indent: -54.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 160.3pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can view project schedule.</span>
<ul>
<li style="text-indent: -54.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 209.9pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can edit project schedule.</span></li>
</ul>
</li>
<li style="text-indent: -54.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 160.3pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can manage logistic functions.</span></li>
<li style="text-indent: -54.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 160.3pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can manage materials sent.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can list Project Managers.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can view details of Project Manager.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can add Project Manager.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can appoint Project Manager to project.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can list Scholarship Committee.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can view details of Scholarship Committee Member.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can add Scholarship Committee.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can list Y&ouml;n-Ders.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can view details of Y&ouml;n-Der.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can add Y&ouml;n-Der.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can view Y&ouml;n-Der reports.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can list Schoolmasters.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can view details of Schoolmaster.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can add Schoolmaster.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can list Host School Teachers.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can view details of Host School Teachers.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">.NGO Head can list Students.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can view details of Student.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can list Volunteers.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can list volunteering applications.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 106.85pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can approve volunteering. </span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 106.85pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can reject volunteering.</span></li>
</ul>
</li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can view details of Volunteer.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can list Donators.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can view details of Donators.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can list Scholarship Holders.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can view details of Scholarship Holders.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can add Scholarship Holders.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can authenticate users.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can perform E-Mail operations.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can perform message operations.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">NGO Head can edit profile.</span></li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ol>
<p style="text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">&nbsp;</span></p>
<p style="text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">&nbsp;</span></p>
<p style="text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">&nbsp;</span></p>
<p style="text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">&nbsp;</span></p>
<p style="text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">&nbsp;</span></p>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Project Manager</span></strong></li>
</ul>
<p style="margin-left: 35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Use Case:</span></u></strong></p>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Login</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Project Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Completed Projects</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Ongoing Projects</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Edit Projects</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Specify Project Requirements</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">View Project Schedule</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Edit Project Schedule</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Manage Logistic Functions</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Manage Materials Sent</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Schoolmasters</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">View Details of Schoolmaster</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Host School Teachers</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">View Details of Host School Teachers</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Students</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">View Details of Student</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Volunteers</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">View Details of Volunteer</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Assign Volunteers</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Define Tasks</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Manage Accommodation Functions</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Scores Volunteers</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform E-Mail Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform Message Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Edit Profile</span></li>
</ul>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Diagram:</span></u></strong></p>
<p style="margin-bottom: 10.0pt; text-align: center; line-height: 150%; border: none;"><strong><em><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: #44546a;">Figure 2: Use case diagram of Project Manager.</span></em></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Brief Description:</span></u></strong></p>
<p style="text-align: justify; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">As it could be seen on Figure 5 Use case diagram of Project Manager, s/he is able to login to the system. After the login operation, s/he might list project operations, list completed projects, list ongoing projects, edit projects, specify project requirements, view project schedule, edit project schedule, manage logistic functions, manage materials sent, list Schoolmasters, view details of Schoolmaster, list Host School Teachers, view details of Host School Teachers, list Students, view details of Student, list Volunteers, view details of Volunteer, assign Volunteers, define tasks, perform e-mail operations, perform message operations, and edit his/her profile.</span></p>
<p style="text-align: justify; text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Initial Step by Step Description:</span></u></strong></p>
<ol>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 18.0pt;"><span style="color: black;">Project Manager should login the system.</span>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="color: black;">If the password is invalid for the user name, Project Manager must re-login.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="color: black;">Project Manager can list project operations.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 71.4pt;"><span style="color: black;">Project Manager can list completed projects.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 71.4pt;"><span style="color: black;">Project Manager can list ongoing projects.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 99.75pt;"><span style="color: black;">Project Manager can edit projects.</span>
<ul>
<li style="text-indent: -54.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 153.2pt;"><span style="color: black;">Project Manager can specify project requirements.</span></li>
<li style="text-indent: -54.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 153.2pt;"><span style="color: black;">Project Manager can view project schedule.</span>
<ul>
<li style="text-indent: -54.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 202.8pt;"><span style="color: black;">Project Manager can edit project schedule.</span></li>
</ul>
</li>
<li style="text-indent: -54.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 153.2pt;"><span style="color: black;">Project Manager can manage logistic functions.</span></li>
<li style="text-indent: -54.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 153.2pt;"><span style="color: black;">Project Manager can manage materials sent.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="color: black;">Project Manager can list Schoolmasters.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 71.4pt;"><span style="color: black;">Project Manager can view details of Schoolmaster.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="color: black;">Project Manager can list Host School Teachers.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 71.4pt;"><span style="color: black;">Project Manager can view details of Host School Teachers.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="color: black;">Project Manager can list Students.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 71.4pt;"><span style="color: black;">Project Manager can view details of Student.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="color: black;">Project Manager can list Volunteers.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 71.4pt;"><span style="color: black;">Project Manager can view details of Volunteer.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 71.4pt;"><span style="color: black;">Project Manager can assign Volunteers to projects.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="color: black;">Project Manager can define tasks.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="color: black;">Project Manager can perform E-Mail operations.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="color: black;">Project Manager can perform message operations.</span></li>
</ul>
</li>
</ul>
</li>
</ul>
</li>
</ol>
<p style="line-height: 150%; margin: 0cm 0cm .0001pt 14.15pt;"><span style="color: black;">1.10. Project Manager can edit profile.</span></p>
<p style="margin-bottom: .0001pt; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">&nbsp;</span></p>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Scholarship Committee</span></strong></li>
</ul>
<p style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 72.0pt;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Use Case:</span></u></strong></p>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Login</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Scholarship Holders</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">View Details of Scholarship Holder</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Approve Scholarship Holder</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Y&ouml;n-Ders</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">View Details of Y&ouml;n-Der</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Appoint Y&ouml;n-Der </span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Add Y&ouml;n-Der </span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Y&ouml;n-Der Reports</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">View Y&ouml;n-Der Reports</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform E-Mail Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform Message Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Edit Profile</span></li>
</ul>
<p style="margin-left: 71.4pt; text-indent: -35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Diagram:</span></u></strong></p>
<p style="margin-bottom: 10.0pt; text-align: center; line-height: 150%; border: none;"><em><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: #44546a;">Figure 3: Use case diagram of Scholarship Committee.</span></em></p>
<p style="text-align: justify; text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Brief Description: </span></u></strong></p>
<p style="text-align: justify; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can perform some functions such as login, list Scholarship Holders, view details of Scholarship Holder, appoint Scholarship Holder, communicate w/ Scholarship Holder, list Y&ouml;n-Ders, view details of Y&ouml;n-Der, appoint Y&ouml;n-Der, add Y&ouml;n-Der, communicate w/ Y&ouml;n-Der, list Y&ouml;n-Der reports, view Y&ouml;n-Der reports, perform e-mail operations, perform message operations, and edit his/her profile.</span></p>
<p style="text-align: justify; text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Initial Step by Step Description:</span></u></strong></p>
<ol>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 18.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee should enter the system with login.</span>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">If the password is invalid for the user name, Scholarship Committee must re-login.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can list Scholarship Holders.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can view details of Scholarship Holders.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can appoint Scholarship Holder.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 71.4pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can communicate w/ Scholarship Holder.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can list Y&ouml;n-Ders.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 71.4pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can view details of Y&ouml;n-Der.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can appoint Y&ouml;n-Der.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can add Y&ouml;n-Der.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 71.4pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can communicate w/ Y&ouml;n-Der.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can list Y&ouml;n-Der reports to figure out the Scholarship Holder&rsquo;s situation.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 99.75pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can view Y&ouml;n-Der report details.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can perform E-Mail operations.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can perform message operations.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can edit profile.</span></li>
</ul>
</li>
</ul>
</li>
</ol>
<p style="line-height: 150%; border: none; margin: 0cm 0cm .0001pt 78.5pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">&nbsp;</span></strong></p>
<ul>
<li style="margin-left: 71.4pt; text-indent: -36.0pt; line-height: 150%; border: none;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Y&ouml;n-Der</span></strong></li>
</ul>
<p style="margin-left: 35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Use Case:</span></u></strong></p>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Login</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Scholarship Holders</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">View Details of Scholar Holder</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Reports</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">View Details of Reports</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Write Report about the Scholarship Holder</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform E-Mail Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform Message Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Edit Profile</span></li>
</ul>
<p style="margin-left: 35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Diagram</span></u></strong><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">:</span></strong></p>
<p style="margin-left: 35.4pt; text-align: center; line-height: 150%;"><em><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: #44546a;">Figure 4: Use case diagram of Y&ouml;n-Der.</span></em></p>
<p style="margin-bottom: 10.0pt; text-align: center; line-height: 150%; border: none;"><em><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: #44546a;">&nbsp;</span></em></p>
<p style="text-indent: 35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Brief Description: </span></u></strong></p>
<p style="text-align: justify; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Y&ouml;n-Der use case diagram (Figure 10) explains main operations that a Y&ouml;n-Der can perform when s/he logins to the system. Y&ouml;n-Der can perform functions such that, list Scholarship Holders, view details of Scholar Holder, check own Scholarship Holders&rsquo; academic standings, list reports, view details of reports, write report about the Scholarship Holder, communicate with Scholarship Holder, communicate with Scholarship Committee, perform e-mail operations, perform message operations, edit his/her profile.</span></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Initial Step by Step Description:</span></u></strong></p>
<ol>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 18.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Y&ouml;n-Der should enter the system with login.</span>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">If the password is invalid for the user name, Y&ouml;n-Der must re-login.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Y&ouml;n-Der can list Scholarship Holders.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 64.35pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Y&ouml;n-Der can view details of Scholarship Holder.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 64.35pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Y&ouml;n-Der can check Scholarship Holders&rsquo; academic standings.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 64.35pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Y&ouml;n-Der can list reports.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 85.6pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Y&ouml;n-Der can view details of reports</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 85.6pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Y&ouml;n-Der can also write report about Scholarship Holders to inform their donators in detail.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Y&ouml;n-Der can communicate with Scholarship Holders assigned to him.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Y&ouml;n-Der can communicate with Donators to inform them about Scholarship Holders that they give scholarship.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Y&ouml;n-Der can perform E-Mail operations.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Y&ouml;n-Der can perform message operations.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Y&ouml;n-Der can edit profile.</span></li>
</ul>
</li>
</ul>
</li>
</ol>
<p style="line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">&nbsp;</span></p>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Donator</span></strong></li>
</ul>
<p style="line-height: 150%; border: none; margin: 0cm 0cm .0001pt 36.0pt;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Use Case:</span></u></strong></p>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Register</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Login</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Donation Types</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Make Donations </span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Select Type of Donations </span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Scholarship Holders</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">View the Detail of Scholarship Holder</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform E-Mail Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform Message Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Edit Profile</span></li>
</ul>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Diagram:</span></u></strong></p>
<p style="margin-bottom: 10.0pt; text-align: center; line-height: 150%; border: none;"><em><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: #44546a;">Figure 5: Use case diagram of Donator.</span></em></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Brief Description:</span></u></strong></p>
<p style="text-align: justify; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">As it can be seen in Figure 9, donator can perform register, login, list donation types, make donations, select type of donations, list Scholarship Holders, view the detail of Scholarship Holder, perform e-mail operations, perform message operations, and edit his/her profile.</span></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Initial Step by Step Description:</span></u></strong></p>
<ol>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 18.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Donator needs to register to the system. </span>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">If NGO Head approves her/his volunteering then, s/he can use following functions.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 18.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Donator should login by the Login Interface.</span>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">If the password is invalid for the user name, Donator must re-login.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Donator can list all type of donations.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 64.35pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Donator is able to make donations.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 85.6pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Donator must select the donation type to make donation.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Donator can list the list of Scholarship Holders.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 64.35pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Donator can view the details of Scholarship Holder.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Donator can perform E-Mail operations.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Donator can perform message operations.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Donator can edit profile.</span></li>
</ul>
</li>
</ul>
</li>
</ol>
<p style="margin-bottom: .0001pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">&nbsp;</span></p>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Scholarship Holder </span></strong></li>
</ul>
<p style="margin-left: 71.4pt; text-indent: -35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Use Case:</span></u></strong></p>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Login</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">View Details of Y&ouml;n-Der</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform E-Mail Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform Message Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Edit Profile</span></li>
</ul>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Diagram:</span></u></strong></p>
<p style="margin-bottom: 10.0pt; text-align: center; line-height: 150%; border: none;"><em><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: #44546a;">Figure 6: Use case diagram of Scholarship Holder.</span></em></p>
<p style="text-align: justify; text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Brief Description: </span></u></strong></p>
<p style="text-align: justify; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">The Scholarship Holder is capable of doing some functions as it is shown In Figure 7 - Use case diagram of Scholarship Holder. These functions are login, view details of Y&ouml;n-Der, communicate with Y&ouml;n-Der, perform e-mail operations, perform message operations, and edit his/her profile.</span></p>
<p style="text-align: justify; text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Initial Step by Step Description:</span></u></strong></p>
<ol>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 18.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Holder should enter the system with login.</span>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">If the password is invalid for the user name, Scholarship Holder must re-login.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Holder could view the details of his/her Y&ouml;n-Der.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Holder could communicate with his/her Y&ouml;n-Der.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can perform E-Mail operations.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can perform message operations.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Scholarship Committee can edit profile.</span></li>
</ul>
</li>
</ol>
<p style="line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">&nbsp;</span></p>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Volunteer</span></strong></li>
</ul>
<p style="margin-left: 35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Use Case:</span></u></strong></p>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Login</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Register </span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Project Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Attending Projects</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List New Coming Projects</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Choose Projects to Participate</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Select Project Activities</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Attended Projects</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Provide Feedback</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform E-Mail Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform Message Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Edit Profile</span></li>
</ul>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Diagram:</span></u></strong></p>
<p style="margin-bottom: 10.0pt; text-align: center; line-height: 150%; border: none;"><em><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: #44546a;">Figure 7: Use case diagram of Volunteer.</span></em></p>
<p style="text-indent: 36.0pt; line-height: 150%; border: none;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Brief Description:</span></u></strong></p>
<p style="margin-bottom: .0001pt; text-align: justify; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: #222222; background: white;">Volunteer is able to perform main operations, which explained in Figure 8 volunteer use case diagram when s/he logins or registers to the system. These main functions are to </span><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">list project operations, list attending projects, list new coming projects, choose projects to participate, select project activities, list attended projects, provide feedback<strong>, </strong>perform e-mail operations, perform message operations, and edit his/her profile<span style="color: black;">.</span></span></p>
<p style="text-indent: 36.0pt; line-height: 150%; border: none;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Initial Step by Step Description:</span></u></strong></p>
<ol>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 18.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Volunteer needs to register to the system. </span>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">If NGO Head approves her/his volunteering then, s/he can use following functions.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 18.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Volunteer should login by the Login Interface.</span>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">If the password is invalid for the user name, volunteer must re-login.&nbsp;</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Volunteer can list all project operations.&nbsp;</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Volunteer can list her/his attending projects.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Volunteer can list upcoming projects.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 106.85pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Volunteer can choose the project that s/he wants to participate.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 106.85pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Volunteer can select project activities that s/he would like to perform.</span></li>
</ul>
</li>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Volunteer can list attended projects.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Volunteer can provide feedback about the projects s/he took place. </span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Volunteer can perform E-Mail operations.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Volunteer can perform message operations.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 78.5pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Volunteer can edit profile.</span></li>
</ul>
</li>
</ul>
</li>
</ol>
<p style="margin-bottom: .0001pt; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">&nbsp;</span></p>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Schoolmaster</span></strong></li>
</ul>
<p style="margin-left: 71.4pt; text-indent: -35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Use Case:</span></u></strong></p>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Login</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Invitations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">View the Details of Invitation</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Reply Invitations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">View Project Schedule </span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Specify Requirements</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Give Approvals to Students </span><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Selected by HST</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Add Student to Project</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Add </span><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Host School T<span style="color: black;">each</span>er to Project</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Provide Feedback</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Invite İLKYAR for Project</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Suggest Successful Students for Scholarship </span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Suggest Successful Students for Projects</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform E-Mail Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform Message Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Edit Profile</span></li>
</ul>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Diagram:</span></u></strong></p>
<p style="margin-bottom: 10.0pt; text-align: center; line-height: 150%; border: none;"><em><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: #44546a;">Figure 8: Use case diagram of Schoolmaster.</span></em></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Brief Description:</span></u></strong></p>
<p style="text-align: justify; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster use case diagram (Figure 3) explains the main operations that a Schoolmaster can perform when s/he logins to the system. Schoolmaster can perform functions such that list invitations, list unanswered invitations, list approved invitations, list rejected invitations, view the details of invitation, reply invitations, view activity list and schedule, specify requirements, give approvals to students selected by HST, add student to project, add Host School Teacher to project, provide feedback, invite İLKYAR for project, suggest successful students for scholarship, perform e-mail operations, perform message operations and edit his/her profile.</span></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Initial Step by Step Description:</span></u></strong></p>
<ol>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 18.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster should login the system.</span>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 46.35pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">If the password is invalid for the user name, Schoolmaster must re-login.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 46.35pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can list all project invitations that are sent from İLKYAR.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 85.6pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can list the unanswered project invitations.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 113.95pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can reply project invitations.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 113.95pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can view the details of project invitation.</span></li>
</ul>
</li>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 85.6pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can list the rejected project invitations.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 113.95pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can view the details of rejected project invitation.</span></li>
</ul>
</li>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 85.6pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can list the approved project invitations.</span>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 113.95pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can view the details of approved project invitation.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 113.95pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can view activity list and schedule of the related project.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 113.95pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can specify requirements of the related project.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 113.95pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can give approvals to Students selected by HST for related project to guarantee that selected Student is allowed to participate to project by his family.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 113.95pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can add Student to the related project.</span></li>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 113.95pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can add HST to related project.</span></li>
</ul>
</li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 46.35pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can provide feedback for the project s/he participates. </span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 46.35pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can invite İLKYAR for project.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 46.35pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can suggest successful Students for scholarship.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 46.35pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can suggest successful Students for projects.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 46.35pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can perform e-mail operations.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 46.35pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can perform message operations using message service in system.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 46.35pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Schoolmaster can edit his/her profile as s/he wishes.</span></li>
</ul>
</li>
</ul>
</li>
</ol>
<p style="margin-bottom: .0001pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">&nbsp;</span></p>
<ul>
<li style="margin-left: 71.4pt; text-indent: -36.0pt; line-height: 150%; border: none;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Host School Teacher</span></strong></li>
</ul>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Use Case:</span></u></strong></p>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Login</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">View Project Schedule </span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Suggest Successful Students for Scholarship </span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Suggest Successful Students for Projects</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Provide Feedback</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Add Student</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform E-Mail Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform Message Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Edit Profile</span></li>
</ul>
<p style="text-indent: 35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Diagram:</span></u></strong></p>
<p style="margin-bottom: 10.0pt; text-align: center; line-height: 150%; border: none;"><em><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: #44546a;">Figure 9: Use case diagram of Host School Teacher.</span></em></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Brief Description:</span></u></strong></p>
<p style="text-align: justify; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Host School Teacher use case diagram (Figure 2) explains the main operations that a Host School Teacher can perform when s/he logins to the system. Host School Teacher can perform functions such that view activity list and schedule, suggest successful students for scholarship, suggest successful students for projects, provide feedback, perform e-mail operations, perform message operations and edit his/her profile.</span></p>
<p style="text-align: justify; text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Initial Step by Step Description:</span></u></strong></p>
<ol>
<li style="text-align: justify; text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 18.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Host School Teacher should enter the system with login.</span>
<ul>
<li style="text-align: justify; text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">If the password is invalid for the user name, Host School Teacher must re-login.</span></li>
<li style="text-align: justify; text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Host School Teacher can view activity list and schedule that belongs to his/her school.</span></li>
<li style="text-align: justify; text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Host School Teacher can suggest successful students for scholarship.</span></li>
<li style="text-align: justify; text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Host School Teacher can suggest successful students for projects.</span></li>
<li style="text-align: justify; text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Host School Teacher can provide feedback for projects that took part in.</span></li>
<li style="text-align: justify; text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Student can perform e-mail operations.</span></li>
<li style="text-align: justify; text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Student can perform message operations using message service in system.</span></li>
<li style="text-align: justify; text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 39.25pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Student could edit his/her profile as s/he wishes.</span></li>
</ul>
</li>
</ol>
<p style="margin-bottom: .0001pt; text-align: justify; line-height: 150%; border: none;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">&nbsp;</span></strong></p>
<ul>
<li style="margin-left: 71.4pt; text-indent: -36.0pt; line-height: 150%; border: none;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Student</span></strong></li>
</ul>
<p style="margin-left: 36.0pt; line-height: 150%; border: none;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Use Case:</span></u></strong></p>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Login</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">List Scholarship Options</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Apply for Scholarship(extend)</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Provide Feedback</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform E-Mail Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Perform Message Operations</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 54.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Edit Profile</span></li>
</ul>
<p style="text-indent: 35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;"><span style="text-decoration: none;">&nbsp;</span></span></u></strong></p>
<p style="text-indent: 35.4pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Diagram:</span></u></strong></p>
<p style="margin-bottom: 10.0pt; text-align: center; line-height: 150%; border: none;"><em><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: #44546a;">Figure 10: Use case diagram of Student.</span></em></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Brief Description: </span></u></strong></p>
<p style="line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Student use case diagram (Figure 1) explains the main operations that a student can perform when s/he logins to the system. Student can perform functions such that list scholarship options, apply for scholarship, provide feedback, perform e-mail operations, perform message operations and edit his/her profile.</span></p>
<p style="text-indent: 36.0pt; line-height: 150%;"><strong><u><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Initial Step by Step Description:</span></u></strong></p>
<ol>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 18.0pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Student should enter the system with login.</span>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">If the password is invalid for the user name, student must re-login.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Student can list the scholarship options that s/he desires to apply. </span></li>
<li style="text-indent: -18.0pt; line-height: 150%; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Student can apply for any scholarship option.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Student can provide feedback for projects that took part in.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Student can perform e-mail operations.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Student can perform message operations using message service in system.</span></li>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 32.15pt;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Student could edit his/her profile as s/he wishes.</span></li>
</ul>
</li>
</ol>
<p style="line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">&nbsp;</span></p>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 36.0pt;"><strong><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Performance Requirement</span></strong></li>
</ul>
<p style="margin: 0cm; margin-bottom: .0001pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">I-NGO Project aims to support at least 50 users&rsquo; usage simultaneously without any error occurred.&nbsp; </span></p>
<p style="margin-bottom: .0001pt; line-height: 150%; border: none;"><strong><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">&nbsp;</span></strong></p>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 36.0pt;"><strong><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Software System Attributes</span></strong>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Portability</span></strong></li>
</ul>
</li>
</ul>
<p style="margin-bottom: .0001pt; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">The system could be used both in Web, Android and iOS platforms. The minimum operating system requirements are Windows 7, Windows 8.1 or later, Windows 10 on Web; Android 9.0 Pie and later versions and iOS 12.0 and later versions</span></p>
<ul>
<li style="text-indent: -36.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 71.4pt;"><strong><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Usability</span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">The system is developed as user-friendly interface. Hence, every user at each category can use the system efficiently. Thus, thanks to the reminders; user could perform actions easily.</span></p>
<p style="margin-bottom: .0001pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">&nbsp;</span></p>
<ul>
<li style="text-indent: -18.0pt; line-height: 150%; border: none; margin: 0cm 0cm .0001pt 36.0pt;"><strong><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">Safety Requirement</span></strong></li>
</ul>
<p style="margin-bottom: .0001pt; line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">Since the system contains a payment system for scholarship/donation activities, the users should be careful about data security. </span></p>
<p style="margin-bottom: .0001pt; line-height: 150%; border: none;"><strong><span style="font-size: 14.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">&nbsp;</span></strong></p>
<ol style="margin-top: 0cm;">
<li style="color: black; margin-bottom: .0001pt; line-height: 150%; border: none;"><strong><span style="font-size: 16.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">REFERENCES</span></strong></li>
</ol>
<p style="margin-left: 36.0pt; text-indent: -36.0pt; line-height: 150%; border: none;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif; color: black;">&nbsp;</span></p>
<p style="margin-left: 36.0pt; text-indent: -36.0pt;">[1] Rouse, M. (2018, 11 19). <em>NGO (non-governmental organization)</em>. Retrieved from TechTarget: https://whatis.techtarget.com/definition/NGO-non-governmental-organization</p>
<p style="margin-left: 36.0pt; text-indent: -36.0pt;">&nbsp;</p>
<p style="margin-left: 36.0pt; text-indent: -36.0pt;">[2] University of Nevada. (2018, 11 20). <em>What Are Intelligent Systems?</em> Retrieved from University of Nevada, Reno: https://www.unr.edu/cse/prospective-students/what-are-intelligent-systems</p>
<p>&nbsp;</p>
<p style="line-height: 150%;"><span style="font-size: 12.0pt; line-height: 150%; font-family: 'Times New Roman',serif;">&nbsp;</span></p>