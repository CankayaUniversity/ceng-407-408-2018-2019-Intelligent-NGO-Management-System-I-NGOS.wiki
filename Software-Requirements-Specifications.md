
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 4.0 Transitional//EN">
<HTML>
<HEAD>
	<META HTTP-EQUIV="CONTENT-TYPE" CONTENT="text/html; charset=utf-8">
	<TITLE></TITLE>
	<META NAME="GENERATOR" CONTENT="LibreOffice 4.1.6.2 (Linux)">
	<META NAME="AUTHOR" CONTENT="Gizem ULUĞ">
	<META NAME="CREATED" CONTENT="20181123;171500000000000">
	<META NAME="CHANGEDBY" CONTENT="OzgePC">
	<META NAME="CHANGED" CONTENT="20181229;92800000000000">
	<META NAME="AppVersion" CONTENT="16.0000">
	<META NAME="Company" CONTENT="MITAS">
	<META NAME="DocSecurity" CONTENT="0">
	<META NAME="HyperlinksChanged" CONTENT="false">
	<META NAME="LinksUpToDate" CONTENT="false">
	<META NAME="ScaleCrop" CONTENT="false">
	<META NAME="ShareDoc" CONTENT="false">
	<STYLE TYPE="text/css">
	<!--
		@page { margin: 0.98in }
		P { margin-bottom: 0.08in; direction: ltr; widows: 2; orphans: 2 }
		H1 { margin-bottom: 0in; direction: ltr; color: #2e75b5; page-break-inside: avoid; widows: 2; orphans: 2 }
		H1.western { font-family: "Calibri", serif; font-size: 16pt; font-weight: normal }
		H1.cjk { font-size: 16pt; font-weight: normal }
		H1.ctl { font-size: 16pt; font-weight: normal }
	-->
	</STYLE>
</HEAD>
<BODY LANG="en-US" DIR="LTR">
<H1 CLASS="western" ALIGN=CENTER STYLE="line-height: 150%"><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=5 STYLE="font-size: 20pt"><B>ÇANKAYA
UNIVERSITY</B></FONT></FONT></FONT></H1>
<P ALIGN=CENTER STYLE="margin-bottom: 0.11in"><FONT FACE="Times New Roman, serif"><FONT SIZE=5><B>COMPUTER
ENGINEERING DEPARTMENT</B></FONT></FONT></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.11in"><BR><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.11in"><FONT FACE="Times New Roman, serif"><FONT SIZE=4 STYLE="font-size: 16pt"><B>CENG
– 407 / SENIOR PROJECT</B></FONT></FONT></P>
<H1 CLASS="western" ALIGN=CENTER STYLE="line-height: 150%"><BR>
</H1>
<H1 CLASS="western" ALIGN=CENTER STYLE="line-height: 150%"><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=7 STYLE="font-size: 32pt"><B>SOFTWARE
REQUIREMENTS SPECIFICATIONS</B></FONT></FONT></FONT></H1>
<P ALIGN=CENTER STYLE="margin-bottom: 0.11in"><BR><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.11in">__________________________________________________________________________________</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.11in"><FONT SIZE=4><B>INTELLIGENT
NON – GOVERNMENTAL ORGANIZATION MANAGEMENT SYSTEM / (I-NGOS)</B></FONT></P>
<P ALIGN=CENTER STYLE="margin-left: 2.5in; text-indent: 0.5in; margin-bottom: 0.11in">
<BR><BR>
</P>
<P ALIGN=CENTER STYLE="margin-left: 2.5in; text-indent: 0.5in; margin-bottom: 0.11in">
<BR><BR>
</P>
<P ALIGN=CENTER STYLE="margin-left: 2.5in; text-indent: 0.5in; margin-bottom: 0.11in">
<BR><BR>
</P>
<P ALIGN=CENTER STYLE="margin-left: 2.5in; text-indent: 0.5in; margin-bottom: 0.11in">
<BR><BR>
</P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.11in"><B>by</B></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.11in"><FONT SIZE=4 STYLE="font-size: 16pt"><B>Gizem
ULUĞ / 201312066</B></FONT></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.11in"><FONT SIZE=4 STYLE="font-size: 16pt"><B>Özge
KÖKTÜRK	/ 201312046</B></FONT></P>
<P STYLE="margin-bottom: 0.11in"><BR><BR>
</P>
<P STYLE="margin-bottom: 0.11in"><BR><BR>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0.11in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=4 STYLE="font-size: 16pt"><B>INTRODUCTION</B></FONT></FONT></FONT></P>
</OL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.11in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Non-Governmental
Organizations (NGOs) are complex organizations to manage. This
project aims to ease NGOs’ management process via Intelligent
Non-Governmental Organization Management Systems, which will be
called as I-NGOs management system hereupon.  </FONT></FONT>
</P>
<OL>
	<OL>
		<LI><P STYLE="margin-bottom: 0.11in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=4><B>Purpose</B></FONT></FONT></P>
	</OL>
</OL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.11in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>This
document’s purpose is to describe the software requirements
specifications of I-NGOs management system. First of all, the scope
of project is explained. In this part, some terms, commonly used
during the project, are explained and attached to the glossary. 
Overall description part aims to give the perspective of the product
and the system. In the following section, development methodology,
which is applied during the project is explained.  Moreover, user
characteristics are explained. In the requirements specification
section, external interface requirements, functional requirements and
performance requirements are given in detail. This section includes
technical details and use cases briefly for software developers.</FONT></FONT></P>
<OL>
	<OL START=2>
		<LI><P STYLE="margin-bottom: 0.11in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=4><B>Scope
		of Project</B></FONT></FONT></P>
	</OL>
</OL>
<P LANG="tr-TR" ALIGN=JUSTIFY STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN LANG="en-US">NGO
can be defined as non-profit and voluntariness-based group, which is
organized in the fields of social development, human rights and the
environment at different levels such local, national or
international. In spite of the fact that they share a few attributes
with state and private sector organizations, NGOs have particular
organizational features. They manage relationships with various
actors, run different projects and face special challenges. At this
point, NGO management differs from business management and
public-sector administration.  Management of NGOs is complex in terms
of design and implementation of such systems. This project aims to
</SPAN><SPAN LANG="en-US"><SPAN STYLE="background: #ffffff">a&nbsp;</SPAN></SPAN><EM><SPAN LANG="en-US"><B><SPAN STYLE="background: #ffffff">non-profitable
NGO (Non-Governmental Organization) management system</SPAN></B></SPAN></EM><SPAN LANG="en-US">
by developing client interfaces and efficient-multi serve
implementations. </SPAN><SPAN LANG="en-US"><SPAN STYLE="background: #ffffff">The
vision is to design a generic system to adapt other NGOs according to
their nature. On the other hand, the mission is to develop
Intelligent NGOs management system for ILKYAR. It is an NGO serves an
education era in Turkey. The purpose of ILKYAR is to provide
motivation to keep students, who have relatively limited
opportunities, excited about their education and contribute their
academic lives without carrying any political concern, and to realize
the activities by knowing that people are equal. The system
implementation is expected to be in the form of a server-client model
in the form of a cloud service. The system controls volunteer
membership (join/leave), participation request for a particular
project, approval of participation, project details and schedule,
etc. There are several client roles and each needs a different
interface. The system is expected to learn from every project to
become more intelligent in providing feedback in organizing future
projects and controlling the participation for both volunteers and
target organization (school or others). Client could be mobile (IOS,
Android) as well immobile (desktop or laptop). </SPAN></SPAN></FONT></FONT>
</P>
<OL>
	<OL START=3>
		<LI><P STYLE="margin-bottom: 0.11in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=4><B>Glossary</B></FONT></FONT></P>
	</OL>
</OL>
<TABLE WIDTH=620 CELLPADDING=5 CELLSPACING=0>
	<COL WIDTH=264>
	<COL WIDTH=334>
	<TR>
		<TD WIDTH=264 HEIGHT=11 STYLE="border: 1.00pt solid #000001; padding: 0in 0.05in">
			<P><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Term</B></FONT></FONT></FONT></P>
		</TD>
		<TD WIDTH=334 STYLE="border-top: 1.00pt solid #000001; border-bottom: 1.00pt solid #000001; border-left: none; border-right: 1.00pt solid #000001; padding-top: 0in; padding-bottom: 0in; padding-left: 0in; padding-right: 0.05in">
			<P><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Definiton</B></FONT></FONT></FONT></P>
		</TD>
	</TR>
	<TR>
		<TD WIDTH=264 HEIGHT=12 BGCOLOR="#d9d9d9" STYLE="border-top: none; border-bottom: 1.00pt solid #000001; border-left: 1.00pt solid #000001; border-right: 1.00pt solid #000001; padding: 0in 0.05in">
			<P><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>NGO</B></FONT></FONT></FONT></P>
		</TD>
		<TD WIDTH=334 BGCOLOR="#d9d9d9" STYLE="border-top: none; border-bottom: 1.00pt solid #000001; border-left: none; border-right: 1.00pt solid #000001; padding-top: 0in; padding-bottom: 0in; padding-left: 0in; padding-right: 0.05in">
			<P><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Non-Governmental
			Organization (NGO) is a citizen-based association that works
			independently of the government and is often used to provide
			resources or to serve certain social or political purposes [1].</FONT></FONT></FONT></P>
		</TD>
	</TR>
	<TR>
		<TD WIDTH=264 HEIGHT=12 STYLE="border-top: none; border-bottom: 1.00pt solid #000001; border-left: 1.00pt solid #000001; border-right: 1.00pt solid #000001; padding: 0in 0.05in">
			<P><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>I-NGO
			Management Sytem </B></FONT></FONT></FONT>
			</P>
		</TD>
		<TD WIDTH=334 STYLE="border-top: none; border-bottom: 1.00pt solid #000001; border-left: none; border-right: 1.00pt solid #000001; padding-top: 0in; padding-bottom: 0in; padding-left: 0in; padding-right: 0.05in">
			<P><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>It
			is a server-client model system in the form of a cloud service,
			controlling participant activities such as volunteer membership
			(join/leave), participation request for a particular project,
			approval of participation, project details and schedule, etc. </FONT></FONT></FONT>
			</P>
		</TD>
	</TR>
	<TR>
		<TD WIDTH=264 HEIGHT=12 BGCOLOR="#d9d9d9" STYLE="border-top: none; border-bottom: 1.00pt solid #000001; border-left: 1.00pt solid #000001; border-right: 1.00pt solid #000001; padding: 0in 0.05in">
			<P><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Intellligent
			System</B></FONT></FONT></FONT></P>
		</TD>
		<TD WIDTH=334 BGCOLOR="#d9d9d9" STYLE="border-top: none; border-bottom: 1.00pt solid #000001; border-left: none; border-right: 1.00pt solid #000001; padding-top: 0in; padding-bottom: 0in; padding-left: 0in; padding-right: 0.05in">
			<P><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Technologically
			advanced machines that can perceive their environement, interract
			with users via interfaces and react to the world around them [2].</FONT></FONT></FONT></P>
		</TD>
	</TR>
	<TR>
		<TD WIDTH=264 HEIGHT=12 STYLE="border-top: none; border-bottom: 1px solid #00000a; border-left: 1.00pt solid #000001; border-right: 1.00pt solid #000001; padding: 0in 0.05in">
			<P><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>ILKYAR</B></FONT></FONT></FONT></P>
		</TD>
		<TD WIDTH=334 STYLE="border-top: none; border-bottom: 1px solid #00000a; border-left: none; border-right: 1.00pt solid #000001; padding-top: 0in; padding-bottom: 0in; padding-left: 0in; padding-right: 0.05in">
			<P><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>It
			is an NGO serves an education era in Turkey.</FONT></FONT></FONT></P>
		</TD>
	</TR>
	<TR>
		<TD WIDTH=264 HEIGHT=11 BGCOLOR="#d9d9d9" STYLE="border-top: 1px solid #00000a; border-bottom: 1px solid #00000a; border-left: 1px solid #00000a; border-right: 1.00pt solid #000001; padding: 0in 0.05in">
			<P><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Participant
			</B></FONT></FONT></FONT>
			</P>
		</TD>
		<TD WIDTH=334 BGCOLOR="#d9d9d9" STYLE="border-top: 1px solid #00000a; border-bottom: 1px solid #00000a; border-left: none; border-right: 1px solid #00000a; padding-top: 0in; padding-bottom: 0in; padding-left: 0in; padding-right: 0.05in">
			<P><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>A
			user interacts with the interfaces.</FONT></FONT></FONT></P>
		</TD>
	</TR>
</TABLE>
<P STYLE="margin-left: 0.5in; margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<BR>
</P>
<OL START=2>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=4 STYLE="font-size: 16pt"><B>OVERALL</B></FONT></FONT></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=4><B>
	</B></FONT></FONT></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=4 STYLE="font-size: 16pt"><B>DESCRIPTION</B></FONT></FONT></FONT></P>
	<OL>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=4><B>Product
		Perspective</B></FONT></FONT></FONT></P>
	</OL>
</OL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>I-NGO
management system is a </FONT></FONT></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>server-client
model system in the form of a cloud service. Its purpose to ease NGOs
management system and make them run their all processes via this
software. Functions specified according to participants. Each
participant needs different functions so different interfaces. </FONT></FONT></FONT>
</P>
<OL>
	<OL START=2>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=4><B>Participants</B></FONT></FONT></FONT></P>
	</OL>
</OL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>There
are ten types of participant, who are supposed to interact with I-NGO
management system. Functional requirements identified according to
these participants. All participants are supposed to read and
understand Turkish language, because I-NGOs management system
language is Turkish. </FONT></FONT></FONT>
</P>
<OL>
	<OL>
		<OL>
			<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>NGO
			Head</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
Head is the head of NGO responsible for administration. One of main
responsibility is to manage users by adding new users, listing
existing ones and authenticate them according to their roles in the
NGO. Furthermore, s/he creates, edits, displays projects and project
schedule, manages logistics and materials sent to schools within the
scope of projects. </FONT></FONT></FONT>
</P>
<OL>
	<OL>
		<OL START=2>
			<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Project
			Manager</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
Head adds Project Manager to the system. System allows creating more
than one project manager. Project managers are responsible for
editing the projects assigned to them and their schedules. They
decide tasks needed in the projects, designates volunteers to
projects, communicates with the related schoolmaster and manages
logistic functions. </FONT></FONT></FONT>
</P>
<OL>
	<OL>
		<OL START=3>
			<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Scholarship
			Committee </B></FONT></FONT></FONT>
			</P>
		</OL>
	</OL>
</OL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
Committee must be added by NGO Head. There might be more than one
Scholarship Committee user. They appoint scholarship holders and
Yön-Der and manage relations between scholarship holders.</FONT></FONT></FONT></P>
<OL>
	<OL>
		<OL START=4>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Yön-Der</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Yön-Der
is a person who is responsible from scholarship holders’ education
background. Scholarship Committee appoints scholarship holders to
Yön-Der. Yön-Der monitors scholarship holders, communicates with
them and creates report about them via I-NGOs management system.    </FONT></FONT></FONT>
</P>
<OL>
	<OL>
		<OL START=5>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Donator</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Donator
contributes to NGO and provide fund for scholarships. Donator differs
from other participants at the point of registration. Donator must
register to system by her/himself. I-NGOs management system keep the
records of donations. Donator is able to choose type of donation and
scholarship holder to donate. </FONT></FONT></FONT>
</P>
<OL>
	<OL>
		<OL START=6>
			<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Scholarship
			Holder</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
Holders receives financial aid from the NGO. Scholarship Holders are
registered by NGO Head to the system. They must fulfill their
personal information and upload their transcripts or needed
documents. Yön-Der might be appointed them through the system, and
then they become able to communicate with her/him. </FONT></FONT></FONT>
</P>
<OL>
	<OL>
		<OL START=7>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Volunteer</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Volunteer
freely offers to take part in NGO and its projects. S/he needs to
apply for volunteering. If their application is approved, they become
able to participate projects.  </FONT></FONT></FONT>
</P>
<OL>
	<OL>
		<OL START=8>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Schoolmaster</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster
is the head of school that the NGO visits during its projects. NGO
Head registers schoolmaster to the system. Schoolmaster is able to
communicate with the NGO, reply its invitations, invite the NGO and
suggest successful students for scholarships through the I-NGO
management system. </FONT></FONT></FONT>
</P>
<OL>
	<OL>
		<OL START=9>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Host
			School Teacher</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Host
school teacher is the teacher where the NGO carries out its projects.
Host school teachers can follow project details and suggest
successful students for scholarships via the system. </FONT></FONT></FONT>
</P>
<OL>
	<OL>
		<OL START=10>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Student</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Student
is the user who participates projects when NGO visits their school.
S/he is able to provide feedback and apply for scholarships. </FONT></FONT></FONT>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<BR>
</P>
<OL>
	<OL START=3>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=4><B>Development
		Methodology</B></FONT></FONT></FONT></P>
	</OL>
</OL>
<P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3>I-NGOS Project is
developed using Scrum methodology; since, it provides better
scheduling and controlling of the project. To apply an agile
methodology, it is enough to understand the proper perspective of the
system design. Then, details should be divided into aspects.
Incremental design reduces the cost of changes. This method
emphasizes real-time communication and face-to-face discussion with
NGO. Besides, as the NGO is on site, team gets feedback instantly so,
identifies the areas for improvement and can revise their practices,
so continuous integration and tests are provided. Scrum process helps
the NGO to enlarge the quality of software, expect and manage better
with changes, render better predictions while spending less time to
form software, control the project schedule and state easily. High
value features are evolved and delivered to NGO quickly with short
cycles. Team members enjoy work, since the nonproductive work
reduced, and see their work valued and used which increases their
motivation. Scrum makes alignment of development work and NGO’s
needs easier by re-prioritizing work frequently, to ensure maximum
valued delivery. Besides, it helps to monitor the project easily,
catch and address the issues quickly. Project tasks are divided into
sprints. Feedbacks are given at the end of each sprint by the project
advisors. The meetings are scheduled weekly with the project
advisors. Team members communicate with each other daily (around 15
mins) to figure out the information flow. Therefore, to manage
project better; a desktop Scrum application MeisterTask is used.
Hence, the stories, to do lists, in progress tasks, done tasks and
verified tasks are determined obviously thanks to the application. </FONT></FONT>
</P>
<OL START=3>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=4 STYLE="font-size: 16pt"><B>REQUIREMENTS
	SPECIFICATION</B></FONT></FONT></FONT></P>
	<OL>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=4><B>External
		Interface Requirements</B></FONT></FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>User
			Interfaces</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3>The user interface
is decided as it will be performed on both Web, Android and iOS
platforms</FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=4>.</FONT></FONT></P>
<OL>
	<OL>
		<OL START=2>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Hardware
			Interfaces</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3>The system might
require a barcode reader to scan the barcodes of the materials in
depot. In addition to this, to use the system on Android or iOS, any
smartphone or tablet which uses Android or iOS is needed.   </FONT></FONT>
</P>
<OL>
	<OL>
		<OL START=3>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Software
			Interfaces</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3>To use barcode
reader, some barcode reader software may be required. </FONT></FONT>
</P>
<OL>
	<OL>
		<OL START=4>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Communications
			Interfaces</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3>No external
communications interfaces are required.</FONT></FONT></P>
<P STYLE="margin-left: 0.75in; margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<BR>
</P>
<OL>
	<OL START=2>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=4><B>Functional
		Requirements</B></FONT></FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>NGO
			Head</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P STYLE="text-indent: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Use Case:</B></U></FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Login</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	List
Project Operations</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Create
Project</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Create
Project Schedule</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	List
Completed Projects</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	List
Ongoing Projects</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Edit
Projects</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	View
Project Schedule</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Edit
Project Schedule</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Manage
Logistic Functions</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Manage
Materials Sent</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	List
Project Managers</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	View
Details of Project Manager</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Add
Project Manager</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Appoint
Project Manager to Project</FONT></FONT></P>
<P STYLE="margin-left: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	List
Scholarship Committee</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	View
Details of Scholarship Committee Member</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Add
Scholarship Committee</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	List
Yön-Ders</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	View
Details of Yön-Der</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Add
Yön-Der</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	View
Yön-Der Reports</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	List
Schoolmasters</FONT></FONT></P>
<P STYLE="margin-left: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	View
Details of Schoolmaster</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Add
Schoolmaster</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	List
Host School Teachers</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	View
Details of Host School Teachers</FONT></FONT></P>
<P STYLE="margin-left: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	List
Students</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	View
Details of Student</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	List
Volunteers</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	List
Volunteering Applications</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Approve
Volunteering </FONT></FONT>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Reject
Volunteering</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	View
Details of Volunteer</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	List
Donators</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	View
Details of Donators</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	List
Scholarship Holders</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	View
Details of Scholarship Holders</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Add
Scholarship Holders</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Authenticate
Users</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-
	List Invitation Requests</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-
	Approve Invitation Requests</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-
	Reject Invitation Request</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Perform
E-Mail Operations</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Perform
Message Operations</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>-	Edit
Profile</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="margin-bottom: 0.11in; line-height: 150%"><BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Diagram:</B></U></FONT></FONT></P>
<P ALIGN=CENTER STYLE="margin-left: 0.49in; margin-bottom: 0.11in; line-height: 150%; page-break-after: avoid">
<IMG SRC="SRS_29_12-12_30_html_db033bd6.png" NAME="Resim 11" ALIGN=BOTTOM WIDTH=476 HEIGHT=832 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.14in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#44546a"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><I>Figure
1: Use case diagram of NGO Head.</I></FONT></FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="text-indent: 0.5in; margin-bottom: 0.11in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Brief
Description: </B></U></FONT></FONT></FONT>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.11in; line-height: 150%"><FONT COLOR="#222222"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="background: #ffffff">NGO
Head is able to perform main operations, which is explained in Figure
4, NGO Head use case diagram when s/he logins to the system. These
main functions are to </SPAN></FONT></FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="background: #ffffff">list
project operations, create project, create project schedule, list
completed projects, list ongoing projects, edit projects, view
project schedule, edit project schedule, manage logistic functions,
manage materials sent, list Project Managers, view details of Project
Manager, add Project Manager, appoint Project Manager to project,
list Scholarship Committee, view details of Scholarship Committee
member, add Scholarship Committee, list Yön-Ders, view details of
Yön-Der, add Yön-Der, view Yön-Der reports, list Schoolmasters,
view details of Schoolmaster, add Schoolmaster, list Host School
Teachers, view details of Host School Teachers, list Students, view
details of Student, list Volunteers, list volunteering applications,
approve volunteering, reject volunteering, view details of Volunteer,
list Donators, view details of Donators, list Scholarship Holders,
view details of Scholarship Holders, add Scholarship Holders,
authenticate users, perform e-mail operations, perform message
operations, and edit his/her profile.</SPAN></FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="text-indent: 0.5in; margin-bottom: 0.11in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Initial
Step by Step Description:</B></U></FONT></FONT></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>
</FONT></FONT></FONT>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
	Head should login by the Login Interface.</FONT></FONT></P>
	<OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>If
		the password is invalid for the user name, NGO Head must re-login.&nbsp;</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
		Head can list project operations.</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can create project.</FONT></FONT></P>
			<OL>
				<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
				Head can create project schedule</FONT></FONT></P>
			</OL>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can list completed projects.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can list ongoing projects.</FONT></FONT></P>
			<OL>
				<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
				Head can edit projects.</FONT></FONT></P>
				<OL>
					<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
					Head can view project schedule.</FONT></FONT></P>
					<OL>
						<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
						Head can edit project schedule.</FONT></FONT></P>
					</OL>
					<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
					Head can manage logistic functions.</FONT></FONT></P>
					<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
					Head can manage materials sent.</FONT></FONT></P>
				</OL>
			</OL>
		</OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
		Head can list Project Managers.</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can view details of Project Manager.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can add Project Manager.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can appoint Project Manager to project.</FONT></FONT></P>
		</OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
		Head can list Scholarship Committee.</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can view details of Scholarship Committee Member.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can add Scholarship Committee.</FONT></FONT></P>
		</OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
		Head can list Yön-Ders.</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can view details of Yön-Der.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can add Yön-Der.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can view Yön-Der reports.</FONT></FONT></P>
		</OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
		Head can list Schoolmasters.</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can view details of Schoolmaster.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can add Schoolmaster.</FONT></FONT></P>
		</OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
		Head can list Host School Teachers.</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can view details of Host School Teachers.</FONT></FONT></P>
		</OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>.NGO
		Head can list Students.</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can view details of Student.</FONT></FONT></P>
		</OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
		Head can list Volunteers.</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can list volunteering applications.</FONT></FONT></P>
			<OL>
				<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
				Head can approve volunteering. </FONT></FONT>
				</P>
				<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
				Head can reject volunteering.</FONT></FONT></P>
			</OL>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can view details of Volunteer.</FONT></FONT></P>
		</OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
		Head can list Donators.</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can view details of Donators.</FONT></FONT></P>
		</OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
		Head can list Scholarship Holders.</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can view details of Scholarship Holders.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
			Head can add Scholarship Holders.</FONT></FONT></P>
		</OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
		Head can authenticate users.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
		Head can perform E-Mail operations.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
		Head can perform message operations.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>NGO
		Head can edit profile.</FONT></FONT></P>
	</OL>
</OL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.11in; border: none; padding: 0in; line-height: 150%">
<BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.11in; border: none; padding: 0in; line-height: 150%">
<BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.11in; border: none; padding: 0in; line-height: 150%">
<BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.11in; border: none; padding: 0in; line-height: 150%">
<BR><BR>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.11in; border: none; padding: 0in; line-height: 150%">
<BR><BR>
</P>
<OL>
	<OL>
		<OL START=2>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Project
			Manager</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P STYLE="margin-left: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Use Case:</B></U></FONT></FONT></P>
<UL>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Login</FONT></FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>List
	Project Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>List
	Completed Projects</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>List
	Ongoing Projects</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Edit
	Projects</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Specify
	Project Requirements</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>View
	Project Schedule</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Edit
	Project Schedule</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Manage
	Logistic Functions</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Manage
	Materials Sent</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>List
	Schoolmasters</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>View
	Details of Schoolmaster</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>List
	Host School Teachers</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>View
	Details of Host School Teachers</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>List
	Students</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>View
	Details of Student</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>List
	Volunteers</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>View
	Details of Volunteer</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Assign
	Volunteers</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Define
	Tasks</FONT></FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Manage
	Accommodation Functions</FONT></FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scores
	Volunteers</FONT></FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	E-Mail Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	Message Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Edit
	Profile</FONT></FONT></P>
</UL>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Diagram:</B></U></FONT></FONT></P>
<P ALIGN=CENTER STYLE="margin-left: 0.49in; margin-bottom: 0.11in; line-height: 150%; page-break-after: avoid">
<IMG SRC="SRS_29_12-12_30_html_7288b2eb.png" NAME="Resim 12" ALIGN=BOTTOM WIDTH=521 HEIGHT=535 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.14in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#44546a"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><I><B>Figure
2: Use case diagram of Project Manager.</B></I></FONT></FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Brief
Description:</B></U></FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.11in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>As
it could be seen on Figure 5 Use case diagram of Project Manager,
s/he is able to login to the system. After the login operation, s/he
might list project operations, list completed projects, list ongoing
projects, edit projects, specify project requirements, view project
schedule, edit project schedule, manage logistic functions, manage
materials sent, list Schoolmasters, view details of Schoolmaster,
list Host School Teachers, view details of Host School Teachers, list
Students, view details of Student, list Volunteers, view details of
Volunteer, assign Volunteers, define tasks, perform e-mail
operations, perform message operations, and edit his/her profile.</FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Initial Step
by Step Description:</B></U></FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3><U>
</U></FONT></FONT>
</P>
<OL>
	<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
	Manager should login the system.</SPAN></FONT></FONT></FONT></P>
	<OL>
		<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">If
		the password is invalid for the user name, Project Manager must
		re-login.</SPAN></FONT></FONT></FONT></P>
		<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
		Manager can list project operations.</SPAN></FONT></FONT></FONT></P>
		<OL>
			<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
			Manager can list completed projects.</SPAN></FONT></FONT></FONT></P>
			<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
			Manager can list ongoing projects.</SPAN></FONT></FONT></FONT></P>
			<OL>
				<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
				<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
				Manager can edit projects.</SPAN></FONT></FONT></FONT></P>
				<OL>
					<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
					<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
					Manager can specify project requirements.</SPAN></FONT></FONT></FONT></P>
					<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
					<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
					Manager can view project schedule.</SPAN></FONT></FONT></FONT></P>
					<OL>
						<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
						<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
						Manager can edit project schedule.</SPAN></FONT></FONT></FONT></P>
					</OL>
					<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
					<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
					Manager can manage logistic functions.</SPAN></FONT></FONT></FONT></P>
					<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
					<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
					Manager can manage materials sent.</SPAN></FONT></FONT></FONT></P>
				</OL>
			</OL>
		</OL>
		<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
		Manager can list Schoolmasters.</SPAN></FONT></FONT></FONT></P>
		<OL>
			<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
			Manager can view details of Schoolmaster.</SPAN></FONT></FONT></FONT></P>
		</OL>
		<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
		Manager can list Host School Teachers.</SPAN></FONT></FONT></FONT></P>
		<OL>
			<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
			Manager can view details of Host School Teachers.</SPAN></FONT></FONT></FONT></P>
		</OL>
		<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
		Manager can list Students.</SPAN></FONT></FONT></FONT></P>
		<OL>
			<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
			Manager can view details of Student.</SPAN></FONT></FONT></FONT></P>
		</OL>
		<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
		Manager can list Volunteers.</SPAN></FONT></FONT></FONT></P>
		<OL>
			<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
			Manager can view details of Volunteer.</SPAN></FONT></FONT></FONT></P>
			<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
			Manager can assign Volunteers to projects.</SPAN></FONT></FONT></FONT></P>
		</OL>
		<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
		Manager can define tasks.</SPAN></FONT></FONT></FONT></P>
		<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
		Manager can perform E-Mail operations.</SPAN></FONT></FONT></FONT></P>
		<LI><P LANG="tr-TR" STYLE="margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">Project
		Manager can perform message operations.</SPAN></FONT></FONT></FONT></P>
	</OL>
</OL>
<P LANG="tr-TR" STYLE="margin-left: 0.2in; margin-top: 0.19in; margin-bottom: 0.19in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><FONT COLOR="#000000"><SPAN LANG="en-US">1.10.
Project Manager can edit profile.</SPAN></FONT></FONT></FONT></P>
<P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<BR>
</P>
<OL>
	<OL>
		<OL START=3>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Scholarship
			Committee</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P STYLE="margin-left: 1in; text-indent: -0.5in; margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Use
Case:</B></U></FONT></FONT></FONT></P>
<UL>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Login</FONT></FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>List Scholarship
	Holders</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>View Details of
	Scholarship Holder</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Approve Scholarship
	Holder</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>List
	Yön-Ders</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>View
	Details of Yön-Der</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Appoint
	Yön-Der </FONT></FONT>
	</P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Add
	Yön-Der </FONT></FONT>
	</P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>List
	Yön-Der Reports</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>View
	Yön-Der Reports</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	E-Mail Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	Message Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Edit
	Profile</FONT></FONT></P>
</UL>
<P STYLE="margin-left: 0.99in; text-indent: -0.49in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Diagram:</B></U></FONT></FONT></P>
<P ALIGN=CENTER STYLE="margin-left: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<IMG SRC="SRS_29_12-12_30_html_93362bbc.png" NAME="Resim 13" ALIGN=BOTTOM WIDTH=515 HEIGHT=627 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.14in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#44546a"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><I>Figure
3: Use case diagram of Scholarship Committee.</I></FONT></FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Brief
Description: </B></U></FONT></FONT>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.11in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
Committee can perform some functions such as login, list Scholarship
Holders, view details of Scholarship Holder, appoint Scholarship
Holder, communicate w/ Scholarship Holder, list Yön-Ders, view
details of Yön-Der, appoint Yön-Der, add Yön-Der, communicate w/
Yön-Der, list Yön-Der reports, view Yön-Der reports, perform
e-mail operations, perform message operations, and edit his/her
profile.</FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Initial Step
by Step Description:</B></U></FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3><U>
</U></FONT></FONT>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
	Committee should enter the system with login.</FONT></FONT></P>
	<OL>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>If the password is
		invalid for the user name, Scholarship Committee must re-login.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
		Committee can list Scholarship Holders.</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
			Committee can view details of Scholarship Holders.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
			Committee can appoint Scholarship Holder.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
			Committee can communicate w/ Scholarship Holder.</FONT></FONT></P>
		</OL>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
		Committee can list Yön-Ders.</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
			Committee can view details of Yön-Der.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
			Committee can appoint Yön-Der.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
			Committee can add Yön-Der.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
			Committee can communicate w/ Yön-Der.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
			Committee can list Yön-Der reports to figure out the Scholarship
			Holder’s situation.</FONT></FONT></P>
			<OL>
				<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
				<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
				Committee can view Yön-Der report details.</FONT></FONT></P>
			</OL>
		</OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
		Committee can perform E-Mail operations.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
		Committee can perform message operations.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
		Committee can edit profile.</FONT></FONT></P>
	</OL>
</OL>
<P STYLE="margin-left: 1.09in; margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<BR>
</P>
<OL>
	<OL>
		<OL START=4>
			<LI><P STYLE="margin-bottom: 0.11in; border: none; padding: 0in; line-height: 150%"><A NAME="_1fob9te"></A>
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Yön-Der</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P STYLE="margin-left: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Use Case:</B></U></FONT></FONT></P>
<UL>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Login</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>List
	Scholarship Holders</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>View
	Details of Scholar Holder</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>List
	Reports</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>View
	Details of Reports</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Write
	Report about the Scholarship Holder</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	E-Mail Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	Message Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Edit
	Profile</FONT></FONT></P>
</UL>
<P STYLE="margin-left: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Diagram</B></U></FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>:</B></FONT></FONT></P>
<P ALIGN=CENTER STYLE="margin-left: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<IMG SRC="SRS_29_12-12_30_html_d9c23196.png" NAME="Resim 14" ALIGN=BOTTOM WIDTH=588 HEIGHT=462 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-left: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<FONT COLOR="#44546a"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><I>Figure
4: Use case diagram of Yön-Der.</I></FONT></FONT></FONT></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.14in; border: none; padding: 0in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Brief
Description: </B></U></FONT></FONT>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.11in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Yön-Der
use case diagram (Figure 10) explains main operations that a Yön-Der
can perform when s/he logins to the system. Yön-Der can perform
functions such that, list Scholarship Holders, view details of
Scholar Holder, check own Scholarship Holders’ academic standings,
list reports, view details of reports, write report about the
Scholarship Holder, communicate with Scholarship Holder, communicate
with Scholarship Committee, perform e-mail operations, perform
message operations, edit his/her profile.</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Initial Step
by Step Description:</B></U></FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3><U>
</U></FONT></FONT>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><A NAME="_3znysh7"></A>
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Yön-Der should
	enter the system with login.</FONT></FONT></P>
	<OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>If
		the password is invalid for the user name, Yön-Der must re-login.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Yön-Der
		can list Scholarship Holders.</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Yön-Der
			can view details of Scholarship Holder.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Yön-Der
			can check Scholarship Holders’ academic standings.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Yön-Der
			can list reports.</FONT></FONT></P>
			<OL>
				<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Yön-Der
				can view details of reports</FONT></FONT></P>
				<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Yön-Der
				can also write report about Scholarship Holders to inform their
				donators in detail.</FONT></FONT></P>
			</OL>
		</OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Yön-Der
		can communicate with Scholarship Holders assigned to him.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Yön-Der
		can communicate with Donators to inform them about Scholarship
		Holders that they give scholarship.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Yön-Der
		can perform E-Mail operations.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Yön-Der
		can perform message operations.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Yön-Der
		can edit profile.</FONT></FONT></P>
	</OL>
</OL>
<P STYLE="margin-left: 0.45in; margin-bottom: 0in; line-height: 150%">
<BR>
</P>
<OL>
	<OL>
		<OL START=5>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Donator</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P STYLE="margin-left: 0.5in; margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Use
Case:</B></U></FONT></FONT></FONT></P>
<UL>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Register</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Login</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>List
	Donation Types</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Make
	Donations </FONT></FONT>
	</P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Select
	Type of Donations </FONT></FONT>
	</P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>List
	Scholarship Holders</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>View
	the Detail of Scholarship Holder</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	E-Mail Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	Message Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Edit
	Profile</FONT></FONT></P>
</UL>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Diagram:</B></U></FONT></FONT></P>
<P ALIGN=CENTER STYLE="text-indent: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<IMG SRC="SRS_29_12-12_30_html_247271c3.png" NAME="Resim 15" ALIGN=BOTTOM WIDTH=412 HEIGHT=337 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.14in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#44546a"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><I>Figure
5: Use case diagram of Donator.</I></FONT></FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Brief
Description:</B></U></FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.11in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>As
it can be seen in Figure 9, donator can perform register, login, list
donation types, make donations, select type of donations, list
Scholarship Holders, view the detail of Scholarship Holder, perform
e-mail operations, perform message operations, and edit his/her
profile.</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Initial Step
by Step Description:</B></U></FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3><U>
</U></FONT></FONT>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Donator
	needs to register to the system. </FONT></FONT>
	</P>
	<OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>If
		NGO Head approves her/his volunteering then, s/he can use following
		functions.</FONT></FONT></P>
	</OL>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Donator
	should login by the Login Interface.</FONT></FONT></P>
	<OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>If
		the password is invalid for the user name, Donator must re-login.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Donator
		can list all type of donations.</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Donator
			is able to make donations.</FONT></FONT></P>
			<OL>
				<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Donator
				must select the donation type to make donation.</FONT></FONT></P>
			</OL>
		</OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Donator
		can list the list of Scholarship Holders.</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Donator
			can view the details of Scholarship Holder.</FONT></FONT></P>
		</OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Donator
		can perform E-Mail operations.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Donator
		can perform message operations.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Donator
		can edit profile.</FONT></FONT></P>
	</OL>
</OL>
<P STYLE="margin-bottom: 0in; line-height: 150%"><BR>
</P>
<OL>
	<OL>
		<OL START=6>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Scholarship
			Holder </B></FONT></FONT></FONT>
			</P>
		</OL>
	</OL>
</OL>
<P STYLE="margin-left: 0.99in; text-indent: -0.49in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Use Case:</B></U></FONT></FONT></P>
<UL>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Login</FONT></FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>View Details of
	Yön-Der</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	E-Mail Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	Message Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Edit
	Profile</FONT></FONT></P>
</UL>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Diagram:</B></U></FONT></FONT></P>
<P ALIGN=CENTER STYLE="text-indent: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<IMG SRC="SRS_29_12-12_30_html_628e5770.png" NAME="Resim 16" ALIGN=BOTTOM WIDTH=514 HEIGHT=300 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.14in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#44546a"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><I>Figure
6: Use case diagram of Scholarship Holder.</I></FONT></FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Brief
Description: </B></U></FONT></FONT>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.11in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>The
Scholarship Holder is capable of doing some functions as it is shown
In Figure 7 - Use case diagram of Scholarship Holder. These functions
are login, view details of Yön-Der, communicate with Yön-Der,
perform e-mail operations, perform message operations, and edit
his/her profile.</FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Initial Step
by Step Description:</B></U></FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3><U>
</U></FONT></FONT>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship Holder
	should enter the system with login.</FONT></FONT></P>
	<OL>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>If the password is
		invalid for the user name, Scholarship Holder must re-login.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship Holder
		could view the details of his/her Yön-Der.</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
			Holder could communicate with his/her Yön-Der.</FONT></FONT></P>
		</OL>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
		Committee can perform E-Mail operations.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
		Committee can perform message operations.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Scholarship
		Committee can edit profile.</FONT></FONT></P>
	</OL>
</OL>
<P STYLE="margin-bottom: 0.11in; line-height: 150%"><BR><BR>
</P>
<OL>
	<OL>
		<OL START=7>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Volunteer</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P STYLE="margin-left: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Use Case:</B></U></FONT></FONT></P>
<UL>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Login</FONT></FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Register
	</FONT></FONT></FONT>
	</P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>List Project
	Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>List Attending
	Projects</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>List New Coming
	Projects</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Choose
	Projects to Participate</FONT></FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Select
	Project Activities</FONT></FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>List Attended
	Projects</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Provide
	Feedback</FONT></FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	E-Mail Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	Message Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Edit
	Profile</FONT></FONT></P>
</UL>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Diagram:</B></U></FONT></FONT></P>
<P ALIGN=CENTER STYLE="margin-left: 0.5in; margin-bottom: 0.11in; line-height: 150%; page-break-after: avoid">
<IMG SRC="SRS_29_12-12_30_html_1f282b38.png" NAME="Resim 17" ALIGN=BOTTOM WIDTH=512 HEIGHT=417 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.14in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#44546a"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><I>Figure
7: Use case diagram of Volunteer.</I></FONT></FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Brief
Description:</B></U></FONT></FONT></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>
</B></FONT></FONT></FONT>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#222222"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><SPAN STYLE="background: #ffffff">Volunteer
is able to perform main operations, which explained in Figure 8
volunteer use case diagram when s/he logins or registers to the
system. These main functions are to </SPAN></FONT></FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3>list
project operations, list attending projects, list new coming
projects, choose projects to participate, select project activities,
list attended projects, provide feedback</FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>,
</B></FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3>perform
e-mail operations, perform message operations, and edit his/her
profile</FONT></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>.</FONT></FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Initial
Step by Step Description:</B></U></FONT></FONT></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><U>
</U></FONT></FONT></FONT>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Volunteer needs to
	register to the system. </FONT></FONT>
	</P>
	<OL>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>If NGO Head
		approves her/his volunteering then, s/he can use following
		functions.</FONT></FONT></P>
	</OL>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Volunteer should
	login by the Login Interface.</FONT></FONT></P>
	<OL>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>If the password is
		invalid for the user name, volunteer must re-login.&nbsp;</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Volunteer can list
		all project operations.&nbsp;</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Volunteer can
			list her/his attending projects.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Volunteer can
			list upcoming projects.</FONT></FONT></P>
			<OL>
				<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
				<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Volunteer can
				choose the project that s/he wants to participate.</FONT></FONT></P>
				<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
				<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Volunteer can
				select project activities that s/he would like to perform.</FONT></FONT></P>
			</OL>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Volunteer can
			list attended projects.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Volunteer can
			provide feedback about the projects s/he took place. </FONT></FONT>
			</P>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Volunteer
			can perform E-Mail operations.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Volunteer
			can perform message operations.</FONT></FONT></P>
			<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Volunteer
			can edit profile.</FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<BR>
</P>
<OL>
	<OL>
		<OL START=8>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Schoolmaster</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P STYLE="margin-left: 0.99in; text-indent: -0.49in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Use Case:</B></U></FONT></FONT></P>
<UL>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Login</FONT></FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>List Invitations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>View the Details of
	Invitation</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Reply
	Invitations</FONT></FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>View
	Project Schedule </FONT></FONT>
	</P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Specify
	Requirements</FONT></FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Give
	Approvals to Students </FONT></FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Selected
	by HST</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Add
	Student to Project</FONT></FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Add
	</FONT></FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Host
	School T</FONT></FONT><FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>each</FONT></FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3>er
	to Project</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Provide
	Feedback</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Invite
	İLKYAR for Project</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Suggest
	Successful Students for Scholarship </FONT></FONT>
	</P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Suggest
	Successful Students for Projects</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	E-Mail Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	Message Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Edit
	Profile</FONT></FONT></P>
</UL>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Diagram:</B></U></FONT></FONT></P>
<P ALIGN=CENTER STYLE="margin-left: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<IMG SRC="SRS_29_12-12_30_html_f9e2573f.png" NAME="Resim 18" ALIGN=BOTTOM WIDTH=510 HEIGHT=636 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.14in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#44546a"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><I>Figure
8: Use case diagram of Schoolmaster.</I></FONT></FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Brief
Description:</B></U></FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>
</B></FONT></FONT>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.11in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster
use case diagram (Figure 3) explains the main operations that a
Schoolmaster can perform when s/he logins to the system. Schoolmaster
can perform functions such that list invitations, list unanswered
invitations, list approved invitations, list rejected invitations,
view the details of invitation, reply invitations, view activity list
and schedule, specify requirements, give approvals to students
selected by HST, add student to project, add Host School Teacher to
project, provide feedback, invite İLKYAR for project, suggest
successful students for scholarship, perform e-mail operations,
perform message operations and edit his/her profile.</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Initial Step
by Step Description:</B></U></FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3><U>
</U></FONT></FONT>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster should
	login the system.</FONT></FONT></P>
	<OL>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>If the password is
		invalid for the user name, Schoolmaster must re-login.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
		list all project invitations that are sent from İLKYAR.</FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
			list the unanswered project invitations.</FONT></FONT></P>
			<OL>
				<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
				<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
				reply project invitations.</FONT></FONT></P>
				<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
				<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
				view the details of project invitation.</FONT></FONT></P>
			</OL>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
			list the rejected project invitations.</FONT></FONT></P>
			<OL>
				<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
				<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
				view the details of rejected project invitation.</FONT></FONT></P>
			</OL>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
			list the approved project invitations.</FONT></FONT></P>
			<OL>
				<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
				<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
				view the details of approved project invitation.</FONT></FONT></P>
				<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
				<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
				view activity list and schedule of the related project.</FONT></FONT></P>
				<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
				<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
				specify requirements of the related project.</FONT></FONT></P>
				<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
				<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
				give approvals to Students selected by HST for related project to
				guarantee that selected Student is allowed to participate to
				project by his family.</FONT></FONT></P>
				<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
				<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
				add Student to the related project.</FONT></FONT></P>
				<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
				<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
				add HST to related project.</FONT></FONT></P>
			</OL>
		</OL>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
		provide feedback for the project s/he participates.	</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
		invite İLKYAR for project.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
		suggest successful Students for scholarship.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
		suggest successful Students for projects.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
		perform e-mail operations.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster can
		perform message operations using message service in system.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Schoolmaster
		can edit his/her profile as s/he wishes.</FONT></FONT></P>
	</OL>
</OL>
<P STYLE="margin-bottom: 0in; line-height: 150%"><BR>
</P>
<OL>
	<OL>
		<OL START=9>
			<LI><P STYLE="margin-bottom: 0.11in; border: none; padding: 0in; line-height: 150%">
			<FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Host School
			Teacher</B></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Use Case:</B></U></FONT></FONT></P>
<UL>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Login</FONT></FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>View
	Project Schedule </FONT></FONT>
	</P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Suggest
	Successful Students for Scholarship </FONT></FONT></FONT>
	</P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Suggest Successful
	Students for Projects</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Provide
	Feedback</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Add
	Student</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	E-Mail Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	Message Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Edit
	Profile</FONT></FONT></P>
</UL>
<P STYLE="text-indent: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Diagram:</B></U></FONT></FONT></P>
<P ALIGN=CENTER STYLE="text-indent: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<IMG SRC="SRS_29_12-12_30_html_5d490225.png" NAME="Resim 19" ALIGN=BOTTOM WIDTH=565 HEIGHT=442 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.14in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#44546a"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><I>Figure
9: Use case diagram of Host School Teacher.</I></FONT></FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Brief
Description:</B></U></FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>
</B></FONT></FONT>
</P>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0.11in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Host
School Teacher use case diagram (Figure 2) explains the main
operations that a Host School Teacher can perform when s/he logins to
the system. Host School Teacher can perform functions such that view
activity list and schedule, suggest successful students for
scholarship, suggest successful students for projects, provide
feedback, perform e-mail operations, perform message operations and
edit his/her profile.</FONT></FONT></P>
<P ALIGN=JUSTIFY STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Initial Step
by Step Description:</B></U></FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3>
</FONT></FONT>
</P>
<OL>
	<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Host School Teacher
	should enter the system with login.</FONT></FONT></P>
	<OL>
		<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>If the password is
		invalid for the user name, Host School Teacher must re-login.</FONT></FONT></P>
		<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Host
		School Teacher can view activity list and schedule that belongs to
		his/her school.</FONT></FONT></P>
		<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Host
		School Teacher can suggest successful students for scholarship.</FONT></FONT></P>
		<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Host
		School Teacher can suggest successful students for projects.</FONT></FONT></P>
		<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Host School
		Teacher can provide feedback for projects that took part in.</FONT></FONT></P>
		<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Student
		can perform e-mail operations.</FONT></FONT></P>
		<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Student
		can perform message operations using message service in system.</FONT></FONT></P>
		<LI><P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Student
		could edit his/her profile as s/he wishes.</FONT></FONT></P>
	</OL>
</OL>
<P ALIGN=JUSTIFY STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<BR>
</P>
<OL>
	<OL>
		<OL START=10>
			<LI><P STYLE="margin-bottom: 0.11in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Student</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P STYLE="margin-left: 0.5in; margin-bottom: 0.11in; border: none; padding: 0in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Use Case:</B></U></FONT></FONT></P>
<UL>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Login</FONT></FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>List Scholarship
	Options</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Apply
	for Scholarship(extend)</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Provide
	Feedback</FONT></FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	E-Mail Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Perform
	Message Operations</FONT></FONT></P>
	<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Edit
	Profile</FONT></FONT></P>
</UL>
<P STYLE="text-indent: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="text-indent: 0.49in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Diagram:</B></U></FONT></FONT></P>
<P ALIGN=CENTER STYLE="text-indent: 0.49in; margin-bottom: 0.11in; line-height: 150%"><A NAME="_GoBack"></A>
<IMG SRC="SRS_29_12-12_30_html_568bab69.png" NAME="Resim 20" ALIGN=BOTTOM WIDTH=463 HEIGHT=371 BORDER=0></P>
<P ALIGN=CENTER STYLE="margin-bottom: 0.14in; border: none; padding: 0in; line-height: 150%">
<FONT COLOR="#44546a"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><I>Figure
10: Use case diagram of Student.</I></FONT></FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Brief
Description: </B></U></FONT></FONT>
</P>
<P STYLE="margin-bottom: 0.11in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Student
use case diagram (Figure 1) explains the main operations that a
student can perform when s/he logins to the system. Student can
perform functions such that list scholarship options, apply for
scholarship, provide feedback, perform e-mail operations, perform
message operations and edit his/her profile.</FONT></FONT></P>
<P STYLE="text-indent: 0.5in; margin-bottom: 0.11in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3><U><B>Initial Step
by Step Description:</B></U></FONT></FONT><FONT FACE="Times New Roman, serif"><FONT SIZE=3><U>
</U></FONT></FONT>
</P>
<OL>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Student should
	enter the system with login.</FONT></FONT></P>
	<OL>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>If the password is
		invalid for the user name, student must re-login.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Student
		can list the scholarship options that s/he desires to apply. </FONT></FONT>
		</P>
		<LI><P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Student
		can apply for any scholarship option.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Student can
		provide feedback for projects that took part in.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Student can
		perform e-mail operations.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Student can
		perform message operations using message service in system.</FONT></FONT></P>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT FACE="Times New Roman, serif"><FONT SIZE=3>Student could edit
		his/her profile as s/he wishes.</FONT></FONT></P>
	</OL>
</OL>
<P STYLE="margin-bottom: 0.11in; line-height: 150%"><BR><BR>
</P>
<OL>
	<OL START=3>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=4><B>Performance
		Requirement</B></FONT></FONT></FONT></P>
	</OL>
</OL>
<P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>I-NGO
Project aims to support at least 50 users’ usage simultaneously
without any error occurred.  </FONT></FONT>
</P>
<P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<BR>
</P>
<OL>
	<OL START=4>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=4><B>Software
		System Attributes</B></FONT></FONT></FONT></P>
		<OL>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Portability</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<FONT FACE="Times New Roman, serif"><FONT SIZE=3>The system could be
used both in Web, Android and iOS platforms. The minimum operating
system requirements are Windows 7, Windows 8.1 or later, Windows 10
on Web; Android 9.0 Pie and later versions and iOS 12.0 and later
versions</FONT></FONT></P>
<OL>
	<OL>
		<OL START=2>
			<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
			<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=3><B>Usability</B></FONT></FONT></FONT></P>
		</OL>
	</OL>
</OL>
<P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>The
system is developed as user-friendly interface. Hence, every user at
each category can use the system efficiently. Thus, thanks to the
reminders; user could perform actions easily.</FONT></FONT></P>
<P STYLE="margin-bottom: 0in; line-height: 150%"><BR>
</P>
<OL>
	<OL START=5>
		<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
		<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=4><B>Safety
		Requirement</B></FONT></FONT></FONT></P>
	</OL>
</OL>
<P STYLE="margin-bottom: 0in; line-height: 150%"><FONT FACE="Times New Roman, serif"><FONT SIZE=3>Since
the system contains a payment system for scholarship/donation
activities, the users should be careful about data security. </FONT></FONT>
</P>
<P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
<BR>
</P>
<OL START=4>
	<LI><P STYLE="margin-bottom: 0in; border: none; padding: 0in; line-height: 150%">
	<FONT COLOR="#000000"><FONT FACE="Times New Roman, serif"><FONT SIZE=4 STYLE="font-size: 16pt"><B>REFERENCES</B></FONT></FONT></FONT></P>
</OL>
<P STYLE="margin-left: 0.5in; text-indent: -0.5in; margin-bottom: 0.11in; border: none; padding: 0in; line-height: 150%">
<BR><BR>
</P>
<P STYLE="margin-left: 0.5in; text-indent: -0.5in; margin-bottom: 0.11in">
[1] Rouse, M. (2018, 11 19). <I>NGO (non-governmental organization)</I>.
Retrieved from TechTarget:
https://whatis.techtarget.com/definition/NGO-non-governmental-organization</P>
<P STYLE="margin-left: 0.5in; text-indent: -0.5in; margin-bottom: 0.11in">
<BR><BR>
</P>
<P STYLE="margin-left: 0.5in; text-indent: -0.5in; margin-bottom: 0.11in">
[2] University of Nevada. (2018, 11 20). <I>What Are Intelligent
Systems?</I> Retrieved from University of Nevada, Reno:
https://www.unr.edu/cse/prospective-students/what-are-intelligent-systems</P>
<P STYLE="margin-bottom: 0.11in"><BR><BR>
</P>
<P STYLE="margin-bottom: 0.11in; line-height: 150%"><BR><BR>
</P>
</BODY>
</HTML>