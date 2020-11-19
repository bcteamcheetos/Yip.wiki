## This is the Team Cheeto Wiki Page!

## Navigation to the Project is in the sidebar.

![](https://github.com/bcteamcheetos/testRepo/blob/main/images/Chester_Cheetah.png)

| 1 | Neil   | McCracken |
|---|--------|-----------|
| 2 | Nicole | Inman     |

|Project Name:|	Test | Case Yip Review|	Author: Nicole Inman|
|-------------|-----------------------|-----------------------|								
|Version:     |	1     | Date: 10/19/2020								
		Version:1.0								
		Tester: Nicole								
		"Date of Test: 10/18,
10/19"								
Assumptions:	I am connected to a secure network.									
ID	Unit Tested	Preconditions	Environment	Test Data	Steps	Expected Results	Actual Results	Pass/Fail	Priority	Comments
TESTING FRONT END OF THE APP										
1	Running app through VS	File is unzipped in file manager		Uid/Password	"1. Open solution of app in VS for Yip.
2. Run app through VS
3. Browser opens app"	"1. File opens successfully
2. App is successful and opens in browser in localhost."	All steps are successful	Pass	$$$$$	
2	View Yip Review page	App is running in the browser		Uid/Password	1. Click on Link	View Yip Review page opens without any errors.	Page opened without any errors	Pass 	$$$$$	
3	Add New Review Page	on the view review page		Uid/Password	1. Click on Link	Add New Review Page Opens without any errors	Page opened without any errors	Pass	$$$$$	
3.1	Add Restaurant	on the create review page		Uid/Password	1. Type in a restaurant	There will not be any errors and has meet the requirments of the constraints	Didn't get a error when moving to the next text box	Pass	$$$$	
3.2	Add Date	"User is on the 
the create 
review page."		"Uid/Pass
word"	 Select Date and Time	There will not be any errors and has meet the requirments of the constraints	Didn't get an error when moving to the next text box	Pass	$$$$$	
3.3	Add rating	"on the 
create review
Page"		"Uid/Pass
word"	Type in the number 1 - 5 or they can use the button that has a range of one through five. 	There will not be any errors and has meet the requirments of the constraints	Didn't get an error when moving to the next text box	Pass	$$$$$	
3.4	Add Comments	"on the 
create review
Page"		"Uid/Pass
word"	"1. Click on textbox
2. Type comment in text box
3.3. User can click the submit button."	There will not be any errors and has meet the requirments of the constraints	There weren't any errors and it navigated user to View Yip Review Page.	Pass	$$$$$	
3.5	Constraints on ratings	"1.User is on the create
review page
2. All textboxes are filled out"		"Uid/Pass
word"	"1. type in more than one number
2. The buttons stay in a range of 1 - 5. "	meet the requirments of the constraints without any errors	There weren't any errors and I was able to submit my review  without any errors	Pass	$$	
4	 Edit Page	"on List 
Review page"		"Uid/Pass 
word"	Click on the Edit link on a review	navigates to the edit page	There were not any errors when navigating to the next page.	Pass	$$$$$	
4.1	Edit restaurant textbox	"on the edit 
page"		"Uid/Pass
word"	Edit restaurant text box	edit date without an error	there was not errors when navigating to the next text box	Pass	$$$$$	
4.2	Edit date textbox	" on the edit 
page"		"Uid/Pass
word"	Edit date	edit date without an error	There was not errors when navigating to the next text box	Pass	$$$$$	
4.3	Edit rating	"on the edit 
page "		Uid/Pass	 Type in the number 1 - 5 or they can use the button that has a range of one through five.	Doesn't have any errors and has meet the requirments of the constraints	Didn't get an error when moving to the next text box	Pass	$$$$$	
4.4	Edit Comment	" on the edit
page"		"Uid/Pass
word"	"1. Click on textbox
2. Type comment in text box
3.3. User can click the save button."	There will not be any errors and has meet the requirments of the constraints	Didn't get any errors after moving out of the comment box	Pass	$$$$$	
5	Save button	 on the edit page		"Uid/Pass
word"	1. click save	There will not be any errors and it navigates to list review page	Successfully navigates to the list review page	Pass	$$$$$	
6	Delete Link	"on list review
page"		"Uid/Pass
word"	1. click delete link	navigates to the delete page	Successfully navigates to the list delete	Pass	$$$$$	
6.1	Delete Button	on delete page		"Uid/Pass
word"	"1. click delete button 
"	navigate to the list review page	Successful navigate to the list review page	Pass	$$$$$	
6.1.1	Delete review from DB	"Completed steps 
6.1"		"Uid/Pass
word"	"1. Go to MongoDB 
compass app.
2. refresh database"	"The deleted review will
not be present in the DB"	Successful deleted review from the DB	Pass	$$$	
7	Details page	"on list review
page"		"Uid/Pass
word"	"1. Click detail link on a 
review."	Navigates to the details page	Successful navigate to the detail review page	Pass	$$$	
7.1	Back to list Link	on details page		"Uid/Pass
word"	"1. Click on Back to List 
link"	"Navigates to the List of 
reviews page"	Successfully navigate to the List Review page	Pass	$$$$	
7.2	Edit Link Page	on details page		"Uid/Pass
word"	1. click on Edit List link	navigates to the edit page	Successfully navigates to the Edit Page	Pass 	$$$$	
8	Home page button in the nav bar	Any page		"Uid/Pass
word"	"1. Click on Home Page 
in the nav bar"	navigates to the homepage	Successfully navigated to the home page	Pass	$$$$	
9	Privacy page button in the nav bar	Any page		"Uid/Pass
word"	"1. Click on Privacy Page 
in the nav bar"	"navigates to the privacy 
page"	Successfully navigated to the privacy page	Pass	$$$$	"This page will be 
the log in page 
eventually."
10	Privacy page button in the footer	Any page		"Uid/Pass
word"	"1. Click on Privacy Page 
in the footer"	"navigates to the privacy 
page"	Successfully navigated to the privacy page	Pass	$$$$	"This page will be 
the log in page 
eventually."
TESTING HTTP METHODS										
11	Test POST	In Postman		"Uid/Pass
word"	"1. Copy and past url 
from create page in app
2. Create a new request
3. Select POST from the 
drop down menu."	"There will not be any 
errors in Postman"	I got a 400 bad request	fail	$$	"Trouble shoot on 
google"
12	Test GET	In Postman		"Uid/Pass
word"	"1.Copy and paste url from the create page in app
2. Create new Request
3. Select the GET method in the drop down menu."	"There will not be any 
errors in Postman"	"There weren't any
error"	pass	$$$	
13	Test PUT	In Postman		"Uid/Pass
word"	"1.Copy and paste url from the create page in app
2. Create new Request
3. Select the PUT method in the drop down menu."	"There will not be any 
errors in Postman"	"There weren't any
error"	pass	$$$	
14	Test DELETE	In Postman		"Uid/Pass
word"	"1.Copy and paste url from the create page in app
2. Create new Request
3. Select the PUT method in the drop down menu."	"There will not be any 
errors in Postman"	"There weren't any
error"	pass	$$$	
	re-Test POST	In Postman		"Uid/Pass
word"	"1.Copy and paste url from the review page from the create page in app
2. Create new Request
3. Select the PUT method in the drop down menu."	"There will not be any 
errors in Postman"	"There weren't any
error"	pass	$$$	"Instead of copying the
URL from the Create
I copied the URL from
the review page"
