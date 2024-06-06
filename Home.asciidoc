= G07 SemiByte PubRAMS
:toc:
:toclevels: 1

== Project Title

*PubRAMS: A project document publishing system for Asia Pacific College*

== Project Members

=== Project Professor

[%header,cols=3*]
|===
|Name
|Position
|Email

|Jose Eugenio Quesada
|PROJMAN Professor
|jlquesada@apc.edu.ph
|===

=== Project Adviser

[%header,cols=3*]
|===
|Name
|Position
|Email

|Jose Flavio Castillo
|PROJMAN Adviser
|jojoc@apc.edu.ph
|===

=== Project Team

[%header,cols=2*]
|===
|Name
|Email

|Chase Villarroel
|cgvillarroel@student.apc.edu.ph

|Aliyah Kirstie Lopez
|aclopez@student.apc.edu.ph

|James Alfafara
|jsalfafara@student.apc.edu.ph

|Jethro Rae Garcia
|jbgarcia@student.apc.edu.ph

|Alexandra Noynay
|asnoynay@student.apc.edu.ph
|===

== Company Profile

== Business Case

=== Executive Summary

==== Issue

Asia Pacific College students complete several major projects over the course of their education. Once completed, the documents of these projects are published in the school's library. To do this, they must first undergo a series of processes to ensure their quality. Data about project topics are also collected and analyzed for insights. These processes are done manually, consuming time and resources and leaving room for potential mistakes. These are also carried out across multiple communication channels, namely Teams and Outlook, cluttering said channels and making it difficult to find communications related to publishing.

==== Anticipated Outcomes

The project should deliver a dedicated platform for facilitating all processes related to project document publishing. It will take advantage of services already being employed, such as authentication (via Microsoft Entra ID) and file hosting (via Microsoft SharePoint), to allow for smoother user experience.

If implemented, this project will improve the user experience of all those involved with the various processes of publishing project documents. These improvements include simpler and clearer processes, and consolidated notifications regarding publishing-related concerns. This should help declutter other communication channels, minimize the potential for errors, and allow users to focus on other work.

==== Recommendation

To address these issues, it is recommended to consolidate publishing-related processes into a single platform and automate where possible. A single platform will eliminate the need for extraneous communications in other channels, and automation will decrease the amount of work required to complete the processes and minimize the potential for error.

==== Justification

Implementing this project will improve the project publishing experience for all users, as well as provide tools for significantly reducing the amount of effort required to do certain tasks. Other solutions exist, however effort is required to modify them to fit the specific use cases of the client. For a more detailed comparison with alternative solutions, see Cost Benefit Analysis and Alternatives Analysis.

=== Business Case Analysis Team

[%header,cols=3*]
|===
|Name
|Role
|Description

|Jose Flavio Castillo
|Project Adviser
|Provides support and feedback.

|Manuel Sebastian Sanchez
|Project Sponsor
|Provides support and feedback.

|Chase Villarroel
|Team Leader
|Coordinates team members, supports and develops the project.

|Aliyah Kirstie Lopez
|Team Member
|Supports and develops project.

|James Alfafara
|Team Member
|Supports and develops project.

|Jethro Rae Garcia
|Team Member
|Supports and develops project.

|Alexandra Noynay
|Team Member
|Supports and develops project.
|===

=== Problem Definition

==== Problem Statement

Asia Pacific College is a school that prides itself on its project-based learning (PBL) programs. These programs require students to engage with clients to execute projects in a realistic context. Along with the project output, students are also required to create documents that detail the project plans, development, and output. These documents are then published in the school's library after a series of processes that ensure the quality of the output. These processes span across multiple staff and offices, from instructors and executive directors to the English office and library. Each of those involved plays different important roles in ensuring the quality of outputs, cataloging of documents, and gathering of insights regarding the outputs of students. The most tedious of these involve having to manually encode multiple fields, either to submit forms or to gather data.

These processes are all facilitated in Teams and Outlook. Both of these are good platforms for consolidating communications. However, this is also a source of issues. They are used for a variety of other purposes as well, such as facilitating classes, projects, and general communications. As such, users often find themselves swarmed with notifications. As the publishing process involves communicating with many people across different offices, further distributing communications across different platforms can make finding relevant communications difficult.

==== Organizational Impact

If implemented, the introduction of a new platform for these concerns will simplify the processes involved and declutter other communications channels. Users will be able to find all information needed related to these processes consolidated on a single platform. Some users will also gain access to tools that will automate a significant portion of their involvement in the process. However, this may introduce the need for a new role to manage some aspects of the platform that cannot be automated (e.g., user role management).

==== Technology Migration

To support this new platform, some technologies and services must be provisioned. This includes servers to host the platform and services for file management. There is no need for the migration of existing data, as this new platform will be interfacing with the currently used services (i.e., Koha) through the use of APIs. 

=== Project Overview

==== Project Description

The project involves the implementation of a new platform that will consolidate and simplify the processes involved in project document publishing. Each user will have all relevant projects compiled into a single view, and actionable items will be highlighted. The progress of every project will also be tracked and displayed, and once action is taken, the users of the following steps will be notified. Tools will also be provided to aid in the most tedious tasks, such as encoding data into Koha and gathering data.

==== Goals and Objectives

The project aims to deliver a platform that improves efficiency of the completion and archiving of student projects by simplifying all involved interactions within the platform. The interactions included in the simplification are:

* Student submission
* Course instruction approval
* Executive director approval
* English department proofreading
* Library cataloging
* Project information analytics

It also aims to enhance the school staff’s accessibility to gather data for more insights.

==== Project Performance

The main goal of the project is to improve the processes involved in publishing project documents. As such, indicators of improved processes could serve as measures for the project's performance. Namely:

User satisfaction.:: This could be measured through surveys, either manually conducted or integrated into the platform. 
Time saved.:: This could be measured through measuring the difference between a control group undergoing the current processes and a trial group taking advantage of the new platform.

==== Project Assumptions

Listed are the preliminary assumptions for the proposed project:

* The system will only be accessible by Asia Pacific College (APC) students and staff.
* APC has the necessary resources to support the development, deployment, and maintenance of the system.
* Where possible, the project will be able to take advantage of systems already currently being used by APC (namely Microsoft Entra ID for authentication, Microsoft SharePoint for file handling, and Koha for library publishing).

==== Project Constraints

Listed are the preliminary constraints for the proposed project:

* Available resources to support the development of the project.
* Available time of the developers of the project.

==== Major Project Milestones

[%header,cols=2*]
|===
|Project Milestone
|Target Date (mm/dd/yyyy)

Project Start
04/18/2023

|Project Analysis
|06/09/2023

|Project Planning
|06/18/2023

|Project Design
|08/14/2023-11/14/2023

|Project Implementation and Testing
|01/10/2024-03/05/2024

|Project Deployment
|05/31/2024

|*Project Complete*
|*06/27/2024*
|===


=== Strategic Alignment

The goals of PubRAMS are in line with Asia Pacific College’s (APC) objectives. Given APC’s emphasis on teaching students practical skills through real-world projects in project-based learning (PBL) courses, there’s a critical need for a dedicated system to manage these projects. Currently, the process relies on manual interactions from users within the workflow. 

With that in mind, PubRAMS seeks to simplify and automate this process through being a dedicated publishing system tailored for PBL projects submitted by APC students.

=== Cost Benefit Analysis

==== Benefits

Listed are the expected benefits to be associated with the completion of the project, should it be implemented:

* Improved user experience for all involved in the publishing of project documents and insight gathering.
* Partially decongested communications channels (i.e. MS Teams and MS Outlook).
* Improved efficiency in encoding information for publishing in the library system and gathering data for insights.

==== Costs

Listed are the expected costs for the implementation of the project:

* Maintenance costs of $98.36/month to host and maintain the servers running the system.
* License costs of $12.50/user per month to maintain access to Microsoft's services.

[%header,cols=2*]
|===
2+|Summary Budget - List component project costs (Prototype)

|*Project Component*
|*Monthly Cost*

|Microsoft 365 Business Standard
|$12.50/user per month

|Microsoft Azure Estimate
|$98.36/month

|*Total*
|*$110.86/month or P6349.28/month*
|===

=== Alternatives Analysis

==== Option 1: Do nothing (status quo)

In this option, APC would continue performing processes manually across different communications channels.

Pros.:: No need to provision new resources. Staff are already experienced with the current processes.

Cons.:: Process remains inconvenient, tedious, and potentially confusing.

==== Option 2: Microsoft Power Platform

In this option, APC would provision more services from Microsoft, leveraging their different integrations to automate processes.

Pros.:: Integrates well with some of the services the school is currently taking advantage of.

Cons.:: License costs scale with the number of users. Lacks functionality needed to serve the specific needs of the client; custom code would still be required. 

==== Option 3: NextCloud

In this option, APC would deploy NextCloud services. These services offer similar functionality to the Microsoft suite of applications, including automation.

Pros.:: Compared to MS Power Platform, has no licensing costs.

Cons.:: Does not integrate with services currently being used by APC as well as MS Power Platform. Lacks functionality needed to serve the specific needs of the client; custom code would still be required.

==== Option 4: DSpace

In this option, APC would deploy a DSpace repository. DSpace is open-source repository software that allows an institution to host open-access publications.

Pros.:: Provides a platform to showcase open-access publications.

Cons.:: Lacks functionality needed to serve the specific needs of the client; custom code would still be required.

== Project Charter Plan

=== Executive Summary

The process for publishing student project documents into the library of Asia Pacific College (APC) is tedious. It goes through multiple stages of approval across different departments and lacks tools for tracking progress. It also lacks systems for collecting insights regarding these projects. The PubRAMS project aims to create a system that will manage these processes and provide tools for better operational efficiency. The project will continue to integrate with current services to ensure smooth migration. 

=== Project Purpose/Justification

==== Business Need/Case

Students’ projects in APC go through a long process of submission through the school’s Microsoft platforms. Interactions through these different platforms create a fragmented process of submission, thus making the process tedious for everyone involved. As such, this project was created to develop a dedicated system that will handle student projects. It intends to simplify the process among involved personnels by integrating all project submission processes in one system. Other personnels such as the School of Computing and Information Techology’s (SoCIT) PBL Coordinator will be able to generate reports of all the submitted projects to evaluate what type of projects the students are inclined to do. The system can aid in promoting a diverse set of project topics to students in the future.

==== Business Objectives

The business objectives for this project are the following:

* Develop a dedicated system that consolidates the processes involved in project submission and publishing
* Simplify all interactions involved in the completing and archiving of projects by reducing the steps by at least 10%
* Gain deeper insights into the projects adopted by students

=== Project Description

The project involves the implementation of a new platform that will consolidate and simplify the processes involved in project document publishing. Each user will have all relevant projects compiled into a single view, and actionable items will be highlighted. The progress of every project will also be tracked and displayed, and once action is taken, the users of the following steps will be notified. Tools will also be provided to aid in the most tedious tasks, such as encoding data into Koha and gathering data.

==== Project Objectives and Success Criteria

To declare this project successful, the following objectives must be met within the designated time:

* Develop a dedicated system that consolidates the processes involved
* Simplify all interactions involved in the completing and archiving of projects by reducing the steps by at least 10%
* Gain deeper insights into the projects adopted by students


==== Requirements

This project must meet the following list of requirements in order to achieve success.  

* The project team must have a clear understanding of the processes done by the stakeholders prior to the development of this project.
* The project team must define the scope of the project including but not limited to its features to be implemented given the time period.
* The project team must obtain approval from stakeholders to ensure it is up to standard.
* The system developed must be tested by its developers and possible users to ensure its functionality and quality.

Additional requirements may be added as necessary, with project sponsor approval, as the project moves forward.

==== Constraints
The following constraints pertain to the PubRAMS project:

* This project must be developed within 14 weeks.
* Tools to be used for this project must have the ability to be integrated to current APC systems.
* Additional resources to be used in this project should be communicated to the school’s IT Resource Office

==== Assumptions

The following are a list of assumptions.  Upon agreement and signature of this document, all parties acknowledge that these assumptions are true and correct:

* This project has the full support of the project sponsor, stakeholders, and all departments
* The purpose of this project will be communicated throughout the company prior to deployment
* The IT Resource Office (ITRO) will provide additional resources if necessary

==== Preliminary Scope Statement

The PubRAMS project will develop the project following the software development life cycle (SDLC). This will include the following: analysis and planning, designing, implementing, testing, and deploying. All types of resources to be used for this project will be managed by the project manager. The system will focus solely on the School of Computing and Information Technology’s use only. General features of the system are identified to support the completion of the project. Additional features, such as nice-to-have features, are identified for future iteration of the project.

=== Risks

The following risks for the PubRAMS project have been identified.  The project manager will determine and employ the necessary risk mitigation/avoidance strategies as appropriate to minimize the likelihood of these risks:  

* Inability to integrate with current APC systems
* Lack of personnel resources may delay certain implementations of features
* Time constraints to the development of this project may render its quality below standards

=== Project Deliverables

The following deliverables must be met upon the successful completion of the PubRAMS project.  Any changes to these deliverables must be approved by the project sponsor.

* At least 90% working prototype of the publishing system
* Technical documentation for the publishing system
* Recommendation list for future/further development

=== Summary Milestone Schedule

The project Summary Milestone Schedule is presented below. As requirements are more clearly defined, this schedule may be modified. Any changes will be communicated through project status meetings by the project manager.

[%header,cols=2*]
|===
2+|Summary Milestone Schedule – List key project milestones relative to project start.

|*Project Milestone*
|*Target Date (mm/dd/yyyy)*

|Project Start
|04/18/2023

|Project Analysis
|06/09/2023

|Project Planning
|06/18/2023

|Project Design
|08/14/2023-11/14/2023

|Project Implementation and Testing
|01/10/2024-03/05/2024

|Project Deployment
|05/31/2024

|*Project Complete*
|*06/27/2024*
|===

=== Summary Budget

The following table contains a summary budget based on the planned cost components and estimated costs required for successful completion of the project.

[%header,cols=2*]
|===
2+|Summary Budget – List component project costs (Prototype)

|*Project Component*
|*Monthly Cost*

|Microsoft 365 Business Standard
|$12.50/user per month

|Microsoft Azure Estimate
|$98.36/month

|*Total*
|*$110.86/month or P6349.28/month*
|===

=== Project Approval Requirements

The PubRAMS project will be considered successful once the project team develops at least 90% of the working system that is tested and deemed acceptable by the client’s standards. Additionally, success can be gauged by evaluating if the project’s objectives were met. Success will be determined by a key stakeholder, who will authorize the completion of the project.

=== Project Manager

Chase Villarroel has been voted as the team’s Project Manager for the duration of the PubRAMS projects. Mr. Villarroel is responsible for managing project tasks, scheduling meetings with the stakeholders, and setting deliverables. He also coordinates with the school’s IT Resource Office to communicate all the project resource requirements. His team consists of four of his peers at the college. The team’s project adviser, who also happens to be the director of the school’s IT Resources, is authorized to approve all budget expenditures up to, and including, the allocated budget amounts. Lastly, Mr. Villarroel is required to provide weekly updates to the Project Sponsor.
