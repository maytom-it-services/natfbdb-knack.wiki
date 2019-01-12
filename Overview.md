## Business Requirement guidance checklist
1. Clearly explain the operational business need/problem and the benefit gained from it
2. Make sure you state your Business Requirement not a functional requirement. That is state what you want - not how you want your problem solved (E.g. Turn on module X, add related list, add commitments to Y etc.).
3. Do not use vague statements like 'more user friendly', 'more flexible' etc.
4. Minimise jargon or technical terminology
5. Use a separate requirement/user story to express a separate concept. You may require multiple user stories to explain the full requirement and/or different operational scenarios 
6. The user story may be a system or a process step.

## Prioritisation
*MoSCoW* as a prioritisation method is used to decide which requirements to complete first, which must come later and which to exclude.
Unlike a numbering system for setting priorities, the words mean something and make it easier to discuss what's important. The **must requirements** need to provide a coherent solution, and alone lead to project success.
The must requirements are non-negotiable. Failure to deliver even one of them will likely mean the project has failed.
The project team should aim to deliver as many of the **should requirements** as possible. Could and would requirements should be considered nice to have and do not affect the overall success of the project. Could requirements must be deemed the first to go if the project timeline or budget comes under pressure.<br><br>
**M** - Must have this requirement to meet the business needs<br>
**S** - Should have this requirement if possible, but project success does not rely on it<br>
**C** - Could have this requirement if it does not affect anything else on the project<br>
**W** - Would like to have this requirement later, but delivery won't be this time<br>

## Release Plan

Release|Description|Target Date
-------|-----------|-----------
**MVP**|Minimum viable product release defines the minimum requirements to build and deploy a working system with a base set of functionalities|July 2019
**R-1**|This release focuses on fixing any major and significant bugs from the MVP release then enhancing the system with additional stories|October 2019
**R-2**|Feature release focusing on lower priority stories that were not addressed in earlier releases.<br>Lower priority bug fixes that were not addressed in release 1 along with any new higher priority bugs discovered since release 1|December 2019
**R-2020**|Product enhancements with extremely low priority and/or customer requests that deliver little benefit.|July 2020

## User Story Structure

Role/Function|Needs|Outcome
-------------|-----|-------
As a profile/role...|I want/need...|So that...

In addition to the information above, including a unique reference number, the priority (using the prioritisation above) and example outcomes will be useful in painting a complete picture of the requirement.

## User Profiles
The user profiles assist the application developer to understand the audience of users of the application. Additionally, a user profile helps to define user stories by identifying the target audience for an application feature or function.

User Profile|Description
------------|-----------
Wildlife rescuer/carer|Wildlife rescuers and carers are the members who rescue and care for the fauna. All fauna must be recorded to the database. This is a condition of the licence provided by NPWS to NATF to provide their ongoing wildlife care service.<br>Wildlife rescuers/carers will be required to enter and edit their fauna data and edit any fauna data transferred to their care.
NATF Hotline Phone Operator|The phone operators cover all calls regarding wildlife rescue and general inquiries coming to the NATF. They provide advice to the public and where wildlife rescue is required, they provide the caller with the closest suitable NATF member/s details to arrange the rescue.<br>The phone operators are required to record all call details and the relevant name the caller may have been referred to. There are instances phone operators need to record call that are not directly related to a particular animal – for example membership or donation inquiries.
Species Coordinator|Species Coordinators are experienced wildlife carers who coordinate or manage a group of wildlife carers. For example, a Macropod Species Coordinator for Lake Macquarie would coordinate the macropod carers within the Lake Macquarie area.<br>In addition to wildlife rescuer/carer access above, these members will also require having *view only* access for the fauna entries of the wildlife carers they coordinate/manage.
Fauna Database Officer|The Fauna Database Officer is responsible for the management of the NATF fauna database. This includes all data submitted by wildlife rescuer/carers. In addition, this position compiles the yearly reports required for submission for the licence renewal provided by NPWS to NATF to function as a wildlife rescue and rehabilitation group.<br>The Fauna Database Officer requires full administration access to the fauna database.
President/Vice President|The President and Vice President are responsible for the strategic and operational management of NATF. Portfolio positions, such as the Fauna Database Officer, report to the President.<br>To eliminate the risk of having only one person/position with full administration access to the fauna database, it would be advisable that the President (and perhaps Vice President) has full administrative access to the fauna database.
Executive Committee Member|An Executive Committee Member, in addition to President and Vice President, include Secretary, Treasurer plus General Committee Member/s.<br>**NATF – please advise if these Executive Committee Members will require any access to the database such as view only access of the full database**
Membership Officer|The Membership Officer is responsible to manage membership details.<br>This position will need to be able to manage the membership section of the database.

## High Level Business Requirements

Requirement|Details
-----------|-------
What is the cause of the business or operational problem you are trying to solve?|The existing Microsoft Excel fauna database requires a significant amount of manual effort, double entry of data submitted from carers requiring transfer to the NATF database and corrections to submitted data to ensure database consistency.<br>The current database requires manual production of all reports and consolidation of data from various sources.
What is the impact of the business or operational problem you are trying to solve?|The impact will be widespread providing benefits to all types of members of the organisation from the wildlife rescuer/carers who will be the primary data-entry users, the database officer will be able to focus on ensuring rapid administrative activities and the executive committee by providing information on-demand.<br>Summarise the business case or benefit for the requirement|The fauna database web application will significantly reduce the time required for administration of the current system. It will improve functionality, data consistency and ease of access.<br>It will provide methods to easily extract information and compile required and desired reports.<br>As the application will be web based, this will provide global availability of data that is current and always up-to-date.
What is the consequence of delay or rejection of this requirement?|The current Microsoft Excel system will prevail, including the identified issues above.
