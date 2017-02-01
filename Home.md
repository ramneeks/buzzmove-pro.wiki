
Removal Company Regression	
	
Functionality	Expected Output
	
Register as  new removal company	The company must get a feedback message “Registration Submitted” at the end of the process
	
NOT LIVE button	Once the NOT LIVE button is clicked by the RC, a pop up window must appear “Before you can go live, you need to add payment information” 
	
Card Details	Correct card details entered must get saved upon clicking save button, Stripe card details can be used to test, Dummy Card details:- Card No. 4242424242424242, CVC 100, Expiry 02, 2018
	
NOT LIVE to Pending	"Confirm

Are you sure you've entered all your information correctly?

Once you click 'Yes', within one working day, a member of our team will review your details and contact you if anything is missing.
Otherwise you will be confirmed as Live, and receive a confirmation email.
Click 'No' if you would like to go back and make any changes.

"
	
PENDING TO LIVE	Log in as admin, search for the removal company, click Approve and a pop up message will appear “Company Published” and is now LIVE, In the admin exports, check the Company Pause log to check the date and time on which the RC’s  account status becomes approved and LIVE
	
LIVE TO NOT LIVE	"
Click Live button and another pop up window must appear “Don’t turn off yet” with the promotional offers. There will be two buttons OK and “Yes I want to stay Live”. On pressing OK, The company must become NOT LIVE. 


"
	
Lead Filters	postcodes, types of leads, international leads, dates ( Once any of the  filters are set, any moves created must work exactly according to the filters) 
	
Trial Five Free Leads	Create five moves matching the filters of the new company, check in the verification that the RC must not get charged for the first five free leads
	
Leads after the Free Lead	Create a lead after the free trial leads finish, check the verification billing section that the RC is charged for this lead
	
Contesting leads 	"If an RC contests a lead , which is approved by the admin  RC is automatically credited in monetary value, (RC cannot contest a lead from the initial batch of free leads), 
"
	
RC availability 	Once the dates are selected in the availability, the RC must not get the leads for the dates selected when he is unavailable
	
Pause Button	"In the verification setting, once the pause button is clicked, a pop up window must pop up “ are you sure you would like to pause your account”, Once Ok is done, another pop up window Alert is displayed “Pause successfully saved”, Status on the Account will 
Display “Your account is currently paused and there are 14 days left before the account is made ""Not Live""”, with an Unpause Button, In the admin exports, check the Company Pause log to check the date and time on which the RC paused their account "
	
	
Unpause Button	"Once the Unpause button is pressed, a pop up window must appear “Un-Pause successfully saved”, Once ok is pressed, The Status on the account must be Your account is currently live with a button PAUSE ACCOUNT, In the admin, check the Company 
Pause log to check the date and time on which the RC Un-paused their account.  In the admin exports, check the Company Pause log to check the date and time on which the RC paused their account
"
	
Quote Settings	Add Vehicle: a new vehicle must be able to get saved. Manpower and Pricing Assumptions must be able to get saved and the saved information must be reflected while calculating the cost in the Quotes.
	
Postcode Lookup 	"a) RC Registration:must be Crafty clicks 
b) Pricing: Warehouse Address: must be Crafty Clicks
c) Pricing Calculator: must be Crafty Clicks
d) Edit lead, Survey and Job
"
	
 Dashboard  	"Search bar, Date filtering, Add a new lead,  The tasks on the Dashboard will display according to the move creation date on the current calendar. The calendar will display the dates from the current date to the end of the month.
"
	
Leads 	"Two tabs must be displayed : Customer details and Quote.  Customer details would have these details:- Map display with end points, Customer Information, Lead information, Notes functionality. Action Panel functionalities (Accept, edit, archive, contest leads, message customer, request, schedule, perform survey), 


Lead information: In addition to the move details,  must have Customer inventory- must display the inventory added by the customer upon creation of the move

Accept Lead: Once this is clicked, the Job Page must be displayed, because the lead must become a job

Edit Lead:- Once this is clicked, a pop up window must open, and the RC must be able to edit all the info except for the personal info of the customer. Upon clicking save, the edited info must get saved.

Archive Lead: Once this is clicked, a pop up window must get displayed asking “ are you sure that you want to decline this job” with two button “NO” and “Decline this Job” the lead must go to the Archive leads list 

Contest Lead: Once this is clicked, a pop up window must appear to write the reason for contesting the lead with a contest lead button, Once the lead is opened again, it must display the contest lead pending. 

Message Customer: Once this is clicked, a pop up window with message customer must appear, where the RC can write a message to the customer, with the send message button

Request Survey: Once this is clicked, a pop up window must appear with two buttons cancel and send request. 

Schedule Survey: Once this is clicked, this must open a calendar to select a date for the survey, with two buttons, cancel and save schedule. Once a date is selected on the calendar, this must display five fields: date, time, surveyor name, survey type, message field, with two buttons: cancel and confirm, The lead becomes a survey, and must go under surveys tab, and must go away from the leads tab.  

Perform Survey: Once this is clicked, the survey window must open, which displays the inventory items, rooms type, add room button, inventory list. Room type must have a drop down with the type of rooms. Once a room is selected from the room type drop down, add room button is clicked, then the inventory is clicked, this must display on the inventory list. This must display the inventory volume in the Quote. And, this must display the inventories in the Survey inventory link of Customer details.
"
Surveys	"Three tabs must be displayed Customer details, Inventory and Quote. The customer details must have the map display with end points, Customer information, Job information, Survey appointment information, notes, 
action panel functionalities (Accept lead, Re-schedule survey, perform survey, edit lead,archive lead, print survey and message customer)


Customer details Tab: Job information: In addition to the move details,  must have Customer inventory- must display the inventory added by the customer upon creation of the move and the survey inventory link.

Inventory tab: Once the inventory is added, this must reflect in the inventory list on the inventory tab page and the survey  inventory on the customer details. The inventory added must reflect the addition in the Volume in Basic Calculations. 


The expected output will be the same as the leads for the following action panel functionalities:- 
Accept Lead, Edit lead, Archive lead, message customer, perform survey, reschedule survey.

The print Survey:- Once this is clicked, it must point to the default print page.  

Survey Appointment information:- This must display the status as pending in case, the customer requested a survey after creating the move. Otherwise, if a RC scheduled a survey, from the lead, the status must display as confirmed.




"
	
Jobs	"Three tabs must be displayed Customer details, Inventory and Quote. The customer details must have the map display with end points, Customer information, Job information, notes, 
action panel functionalities (Complete Job, Schedule Job, Edit lead, Contest Lead, Archive Job and message customer)


The expected output will be the same as the leads for the following action panel functionalities:- 
Schedule Job, Edit lead, Contest Lead, Archive Job, Message Customer.

The Complete Job : Once this is clicked, this job must not display the action panel, and move to archive jobs.

"
	
 QUOTES in Surveys/Jobs	"The formulas used for calculations in the Quotes are as follows:-

Total travel time= the time taken from the warehouse to the pickup point + pick point to the drop off point + Drop off point to the warehouse

Total distance = the distance taken from the warehouse to the pickup point + pick point to the drop off point + Drop off point to the warehouse

Total Employee cost= Employee Cost (Driver+Porter)*Total Travel time
Total Vehicle Cost=Vehicle Cost*Total travel time
Total Fuel Cost= Fuel cost*Total travel distance

Loading Time= ( one hour * Total Volume to be loaded) / Volume one porter can load in an hour

Unloading Time= (one hour * Total Volume to be loaded) / Volume one porter can unload in an hour

Restriction Time= Number of floors*time taken per floor+ (time taken to do extra 100 yards * yards home is away from parking) / 100

Static Time= Loading Time+Unloading time+Restriction Time

Basic Move Cost = (Employee Cost) * (Static Time) + (Vehicle Cost) * (Static Time)

Travel Cost = Total Employee Cost + Total Vehicle Cost + Total Fuel Cost

"
	
Notes in Leads/Surveys/Jobs	Must have an add button, when this is clicked, it must open a pop up window where text can be written and two buttons Save and Cancel. Once, the text is written and saved, the add button must change to Edit button
	
	
Conversion Rate Graphs for the funnel	https://mixpanel.com
	
Recordings of customers using the website/ios	luckyorange.com; edwin@buzzmove.com, buzzmove123
	
Bulk Leads	"The bulk leads can be contested; and a free bulk lead is added, pricing will show 0.00 as credit.
The numerical text box available bulk leads should be editable
Once the bulk leads finish, the normal lead price applies
Every lead received  by an RC must get deducted from the bulk leads, the bulk leads are used before free trial leads
If the bulk leads become 10, an email is send to the admin
The billing for the bulk leads would be set to 0, as the RC’s would have paid upfront.
In the edit function of an RC, pricing tab, a new field “ Available Bulk Leads” must be present
A numerical text box with a prefixed Pound icon must be present
If there is no price for bulk leads, must not let us save until there is a value greater than 0
The bulk leads export will only have the RC’s who have bulk leads, company ID, company name, number of bulk leads left, price per lead


"
Anyvan Integration	"Test Environment: Test on the RC called Super moves.
Create a one bedroom and a several items move with any destination on any date.
Each move made for one bed and several items must be charged to the Super Moves 
Go to the verification in the settings
Check the billing history, pending charges section, for a £3 charge for each move. 

Staging Environment:- Test the above on the RC called Anyvan integration. "
