{{#css:
.toolbox {
	background: #e2edfe; 
	border: thin black solid;
	margin: 0 0 0 1em;
}

.toolbox h4 {color: white;
    background: #005a9c;
}

.box ul {
	list-style-type: square;
	margin: 0.5em 0 0 0;
	padding: 0;
	list-style-position: outside;
	font-size: smaller;
}

.box li {
		margin: 0 0 0.5em 1.5em;
		padding: 0;
}

.box {
	width: 15em;
	margin-top: 1em;
	float: right; 
	clear: right; 
	/*border: thin solid black; */
	padding: 0; 
}

.box h4 {
	font-weight: bold;
	padding: 0.2em 0.5em; 
	margin: 0;
}
}}

__NOTOC__
=== Software Requirements Specification ===

{| class="wikitable"
|-
|<b>Date</b> 
|<b>Author</b>
|<b>Verison</b>
|<b>Comment</b>
|-
|22 Feb 2016
|Eren Erdoğan
|v1.0
|Initial Draft
|}


== 1. Introduction ==

= 1.1 Objective =

The objective of this document is to providing requirement specification of the point-of-sale(POS) and communication tools for the food cooperative.

= 1.2 Scope =
This system will be used by cooperative members and will be available on the web.

The project includes three components:

- The project includes <b>point-of-sale</b> system that includes inventory management, billing and informative information about the items and producers.

- The project includes <b>communication</b> system that includes event announcements, profile information.

- The project includes reporting system in order to control inventory and obtain sales reports.

= 1.3 Definitions, Acronyms and Abbreviations =

FC: Food Cooperation
SW: Software
SRS: Software Requirement Specification
POS: Point of Sale
DB: Database
UI: User Interface


== 2.  Overall Description ==
= 2.1	Product Perspective =

The product will be a standalone web based system. 

Accessibility’i genişletelim.

2.2	Product Functions

There will be 3 main functions of the product.

-	Providing information for visitors and communication for members
-	POS and inventory management 
-	Reporting

Details will be provided in the further sections.

2.3	User Classes and Characteristics

System will be open for anyone. 

There are two main types of user:
 	
-	Visitors
-	Members
-	Volunteers
-	Admin

Only Bogazici University members can be member of the cooperative. Members are non-working volunteers of the cooperative, whereas working members attend purchasing, packaging and selling activities.  

2.4	Operating Environment

Linux OS with MySQL DB, completely web based and open source. Probably will deploy on Amazon S3 Web Server.

2.5	Design and Implementation Constraints

Design document is required before implementation. Implementation shall start after design documents.

No need for mobile web, only web, Safari, Firefox Chrome and Internet Explorer important. HTML5 and CSS3 but not very new features due to IE. Grid system.


Bothe design and implementation of the project must finish till 27 May 2016 23:59. 

3.	System Features

3.1 Info about Bukoop 

Homepage

products,
producers, 
announcements, - hp
events, -hp
showcase -hp


4.4 sign up

forms 
	email (bogazici uni mail)
name 
	password
	terms and conditions
4.3 login
	

4.3 create member profile


4.2 writing comment to the products 

4.3 forum


4.4 see member profile 

4.1 Adding New Prodcut

REQ-3:	Producer account in the system shall be created with following information. 
	Producer Name
	Producer Location
	Description (optional)
Photo (optional)

REQ-4: System shall register the producer information to the DB by assigning random Producer ID:

REQ-1:	System shall provide forms for registering product to the inventory. The fields of the form shall be:

Product Name
Producer Name
Producer ID
Origin of the product
Month of the harvest (Production Date)
Description

REQ-2: System shall register the product information to the DB by assigning random Product ID. 

REQ-5: Product registration must be completed before any product added to the inventory.

REQ-6:  System shall prompt a form that include following input areas.	
	Unit of Measurement (dropdown menu)
	Packaged (Yes or No)
	If yes:
Package size
	Number of package
REQ-7: System shall add the products to the inventory DB with information belongs to previous requirement.
		
REQ-8: System shall keep the inventory in the DB for 2 years. If a product  -NOOO

REQ-9: Volunteer and admin user roles shall be able to see, inventory with a table view. There shall be an inventory management interface on the web panel. 

4.2 Point-of-sale	

REQ-1: System shall decrease product unit or amount of product from inventory during sale process.

REQ-2: System shall provide GUI to volunteers that help entrance of product information during selling process.

REQ: Reporting, POS system and reporting system shall be available on the same web admin panel. 
 
REQ: Only volunteer and admin role shall be able to see this admin panel

REQ: POS system will be only for the volunteers.

REQ:

4.3 Sale reports

4.4 Inventory report 

4.5 Register for a slot to work

4.5 Create slots – admin

4.6 create anouncements

4.7 create events


4.1.1	Description and Priority
 <Provide a short description of the feature and indicate whether it is of High, Medium, or Low priority. You could also include specific priority component ratings, such as benefit, penalty, cost, and risk (each rated on a relative scale from a low of 1 to a high of 9).>
4.1.2	Stimulus/Response Sequences
 <List the sequences of user actions and system responses that stimulate the behavior defined for this feature. These will correspond to the dialog elements associated with use cases.>
4.1.3	Functional Requirements
 <Itemize the detailed functional requirements associated with this feature. These are the software capabilities that must be present in order for the user to carry out the services provided by the feature, or to execute the use case. Include how the product should respond to anticipated error conditions or invalid inputs. Requirements should be concise, complete, unambiguous, verifiable, and necessary. Use “TBD” as a placeholder to indicate when necessary information is not yet available.>
 
 <Each requirement should be uniquely identified with a sequence number or a meaningful tag of some kind.>
 
REQ-1:	
REQ-2:	
4.2	System Feature 2 (and so on)
5.	Other Nonfunctional Requirements
5.1	Performance Requirements
<If there are performance requirements for the product under various circumstances, state them here and explain their rationale, to help the developers understand the intent and make suitable design choices. Specify the timing relationships for real time systems. Make such requirements as specific as possible. You may need to state performance requirements for individual functional requirements or features.>
5.2	Safety Requirements
<Specify those requirements that are concerned with possible loss, damage, or harm that could result from the use of the product. Define any safeguards or actions that must be taken, as well as actions that must be prevented. Refer to any external policies or regulations that state safety issues that affect the product’s design or use. Define any safety certifications that must be satisfied.>
5.3	Security Requirements
<Specify any requirements regarding security or privacy issues surrounding use of the product or protection of the data used or created by the product. Define any user identity authentication requirements. Refer to any external policies or regulations containing security issues that affect the product. Define any security or privacy certifications that must be satisfied.>
5.4	Software Quality Attributes


