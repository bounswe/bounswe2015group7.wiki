### Test Case ID: TC\_RG\_1 ###
**Test Priority:** High<br>
<b>Module Name:</b> Registration<br>
<b>Test Title:</b> Registering with Email and Password<br>
<b>Description:</b> A user shall be able to register the system via using his email and password<br>
<b>Test Designed By:</b> <a href='FatihDogan.md'>Fatih Doğan</a><br>
<b>Test Design Date:</b> 29.03.2015<br>
<b>Test Executed By:</b> N/A<br>
<b>Test Execution Date:</b> N/A<br>
<b>Pre-condition:</b> N/A <br>
<b>Dependencies:</b> A valid email address<br>

<table><thead><th> <b>Steps</b> </th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th></thead><tbody>
<tr><td>1 </td><td>Navigate to the main page</td><td>URL="www.sculture.com"</td><td>Main page is loaded on browser</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>2 </td><td>Click on "Sign Up" button</td><td>  </td><td>Registration page is loaded</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>3 </td><td>Fill the username field</td><td>username="Fatih"</td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>4 </td><td>Fill the email address field</td><td>email="name@domain.com"</td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>5 </td><td>Fill the password field</td><td>password="asdf1234"</td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>6 </td><td>Fill the confirm password field with same password</td><td>password="asdf1234"</td><td>If passwords match OK sign, else warning</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>7 </td><td>Click on "Sign Up" button</td><td>  </td><td>If passwords match and email is valid and not in use, email verification page is loaded</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>8 </td><td>Open the verification link on the arrived email</td><td>  </td><td>User profile page is loaded.</td><td>N/A</td><td>N/A</td><td>N/A</td></tr></tbody></table>

<h3>Test Case ID: TC_RG_2</h3>
<b>Test Priority:</b> Medium<br>
<b>Module Name:</b> Registration<br>
<b>Test Title:</b> Registering with Google Account<br>
<b>Description:</b> A user shall be able to register the system via using his Google Account<br>
<b>Test Designed By:</b> <a href='FatihDogan.md'>Fatih Doğan</a><br>
<b>Test Design Date:</b> 29.03.2015<br>
<b>Test Executed By:</b> N/A<br>
<b>Test Execution Date:</b> N/A<br>
<b>Pre-condition:</b>  The user has been navigated to registration page <br>
<b>Dependencies:</b>  A Google account which is logged in.<br>

<table><thead><th> <b>Steps</b> </th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th></thead><tbody>
<tr><td>1 </td><td>Click "sign in using Google Account"</td><td>  </td><td>Google Authentication page is loaded</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>2 </td><td>Click the "Approve" button</td><td>  </td><td>User profile page is loaded.</td><td>N/A</td><td>N/A</td><td>N/A</td></tr></tbody></table>


<h3>Test Case ID: TC_RG_3</h3>
<b>Test Priority:</b> Medium<br>
<b>Module Name:</b> Registration<br>
<b>Test Title:</b> Forgotten Password saving<br>
<b>Description:</b> A user shall be able to reset his/her password with his/her password<br>
<b>Test Designed By:</b> <a href='FatihDogan.md'>Fatih Doğan</a><br>
<b>Test Design Date:</b> 29.03.2015<br>
<b>Test Executed By:</b> N/A<br>
<b>Test Execution Date:</b> N/A<br>
<b>Pre-condition:</b> User has navigated on log in page. <br>
<b>Dependencies:</b>  A registered account on the site<br>

<table><thead><th> <b>Steps</b> </th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th></thead><tbody>
<tr><td>1 </td><td>Click "Forgot Password" button</td><td>  </td><td>Password rescue page is loaded</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>2 </td><td>Enter the email address which the account registered with</td><td>email:"name@domain.com"</td><td>Password rescue mail is sent</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>3 </td><td>Nvigate to the link on the received emial</td><td>  </td><td>New password setting page is loaded</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>4 </td><td>Fill the password field</td><td>password="asdf1234"</td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>5 </td><td>Fill the confirm password field with same password</td><td>password="asdf1234"</td><td>If passwords match OK sign, else warning</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>7 </td><td>Click on "OK" button</td><td>  </td><td>If passwords match, prfile page is loaded</td><td>N/A</td><td>N/A</td><td>N/A</td></tr></tbody></table>

<h3>Test Case ID: TC_ST_1</h3>
<b>Test Priority:</b> High<br>
<b>Module Name:</b> Adding Story<br>
<b>Test Title:</b> Adding a Story<br>
<b>Description:</b> A logged in user shall be able to add a story into the system.<br>
<b>Test Designed By:</b> <a href='BulentHacioglu.md'>Bülent Hacıoğlu</a><br>
<b>Test Design Date:</b> 29.03.2015<br>
<b>Test Executed By:</b> N/A<br>
<b>Test Execution Date:</b> N/A<br>
<b>Pre-condition:</b> Registered user must be logged into the system <br>
<b>Dependencies:</b> N/A<br>

<table><thead><th> <b>Steps</b> </th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th></thead><tbody>
<tr><td>1 </td><td>Click “Add Story” button</td><td>  </td><td>Story adding page is loaded on browser</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>2 </td><td>Add the story desired </td><td> text = “I was in India once...”</td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>3 </td><td>Add the title associated with the story</td><td>title="Diwali Memories"</td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>4 </td><td>Add the tags associated with the story</td><td>tags="Diwali , India , Festival"</td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>5 </td><td>Click “submit” button</td><td>  </td><td> Home screen appears with the added story</td><td>N/A</td><td>N/A</td><td>N/A</td></tr></tbody></table>


<h3>Test Case ID: TC_ST_2</h3>
<b>Test Priority:</b> High<br>
<b>Module Name:</b> Reporting a Story<br>
<b>Test Title:</b> Verify a registered user shall be able to report a story<br>
<b>Description:</b> A registered user shall be able to report an inappropriate content.<br>
<b>Test Designed By:</b> <a href='CenkTemeloglu.md'>Cenk Temeloğlu</a><br>
<b>Test Design Date:</b> 29.03.2015<br>
<b>Test Executed By:</b> N/A<br>
<b>Test Execution Date:</b> N/A<br>
<b>Pre-condition:</b> User must be logged into the system. <br>
<b>Dependencies:</b> N/A<br>

<table><thead><th> <b>Steps</b> </th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th></thead><tbody>
<tr><td>1 </td><td>Click the search bar</td><td>  </td><td>Search bar shall be chosen.</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>2 </td><td>Write the story name</td><td> text = “Çemberlitaş”</td><td>"Çemberlitaş" shall be written in search field. </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>3 </td><td>Click search button</td><td>  </td><td>Stories related to "Çemberlitaş" shall be loaded. </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>4 </td><td>Click one of the stories shown</td><td>  </td><td>A story shall be loaded. </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>5 </td><td>Click “report” button</td><td>  </td><td>Page to enter the reason of report shall be loaded.</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>6 </td><td>Enter a reason</td><td> text = "repost" </td><td>"Repost" shall be written to reason box.</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>7 </td><td>Click “submit” button</td><td>  </td><td>"Report has been successfully submitted." message shall be shown.</td><td>N/A</td><td>N/A</td><td>N/A</td></tr></tbody></table>

<b>Post-condition:</b>
<ul><li>The owner of the reported story shall be notified via e-mail.<br>
</li><li>Stories reported certain times shall be deleted from the system.</li></ul>

<h3>Test Case ID: TC_CM_1</h3>
<b>Test Priority:</b> High<br>
<b>Module Name:</b> Commenting<br>
<b>Test Title:</b> Commenting on a story<br>
<b>Description:</b> A logged in user shall be able to comment on an existing story in the system.<br>
<b>Test Designed By:</b> <a href='AtakanArikan.md'>Atakan Arıkan</a><br>
<b>Test Design Date:</b> 29.03.2015<br>
<b>Test Executed By:</b> N/A<br>
<b>Test Execution Date:</b> N/A<br>
<b>Pre-condition 1:</b> Registered user must be logged into the system <br>
<b>Pre-condition 2:</b> There must be an existing story in the system <br>
<b>Dependencies:</b> N/A<br>

<table><thead><th> <b>Steps</b> </th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th></thead><tbody>
<tr><td>1 </td><td>Navigate to the story page </td><td>  </td><td>Story page is loaded on browser</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>2 </td><td>Click on the comment button </td><td>  </td><td>Comment section appears on the bottom of the page  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>3 </td><td>Add the comment desired</td><td>text = "I strongly agree with the OP on this one.."</td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>4 </td><td>Click on "Submit Comment" button</td><td>  </td><td> Updated version of the story page loads on the browser with the comment user added.</td><td>N/A</td><td>N/A</td><td>N/A</td></tr></tbody></table>


<h3>Test Case ID: TC_MD_1</h3>
<b>Test Priority:</b> Medium<br>
<b>Module Name:</b> Modification<br>
<b>Test Title:</b> Modifying a story<br>
<b>Description:</b> A logged in user shall be able to modify a story that he/she previously created.<br>
<b>Test Designed By:</b> <a href='NarinMahmuti.md'>Narin Mahmuti</a><br>
<b>Test Design Date:</b> 29.03.2015<br>
<b>Test Executed By:</b> N/A<br>
<b>Test Execution Date:</b> N/A<br>
<b>Pre-condition 1:</b> Registered user must be logged in to the system <br>
<b>Pre-condition 2:</b> There must be an existing story created by the user <br>
<b>Dependencies:</b> N/A<br>

<table><thead><th> <b>Steps</b> </th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th></thead><tbody>
<tr><td>1 </td><td>Select a story to be edited from the list of created stories </td><td>  </td><td>Page of the selected story with the story's comments and rating is loaded</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>2 </td><td>Click on the "Modify" button </td><td>  </td><td>Story adding page is loaded on browser  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>3 </td><td>Add the desired changes to text </td><td>text = "I also wanted to mention how fascinated I was by.."</td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>4 </td><td>Click on the "Save" button</td><td>  </td><td> Updated version of the story page loads on the browser.</td><td>N/A</td><td>N/A</td><td>N/A</td></tr></tbody></table>


<h3>Test Case ID: TC_TG_1</h3>
<b>Test Priority:</b> Medium<br>
<b>Module Name:</b> Tagging<br>
<b>Test Title:</b> Tagging an existing story<br>
<b>Description:</b> A logged in user shall be able to add a tag for his owned stories.<br>
<b>Test Designed By:</b> <a href='MehmetBilalYasar.md'>Mehmet Bilal Yasar</a><br>
<b>Test Design Date:</b> 29.03.2015<br>
<b>Test Executed By:</b> N/A<br>
<b>Test Execution Date:</b> N/A<br>
<b>Pre-condition 1:</b> Registered user must be logged in to the system <br>
<b>Pre-condition 2:</b> There must be an existing story created by the user <br>
<b>Dependencies:</b> N/A<br>

<table><thead><th> <b>Steps</b> </th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th></thead><tbody>
<tr><td>1 </td><td>Select a story to be tagged from the list of created stories </td><td>  </td><td>Page of the selected story with the story's comments and rating is loaded</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>2 </td><td>Click on the "Modify" button </td><td>  </td><td>Editing page is loaded on browser  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>3 </td><td>Add new tags to story </td><td>tag="istanbul flower spring"</td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>4 </td><td>Click on the "Save" button</td><td>  </td><td> Updated version of the story page loads on the browser.</td><td>N/A</td><td>N/A</td><td>N/A</td></tr></tbody></table>


<h3>Test Case ID: TC_TG_2</h3>
<b>Test Priority:</b> Medium<br>
<b>Module Name:</b> Tagging<br>
<b>Test Title:</b> Tagging while creating story<br>
<b>Description:</b> A logged in user shall be able to add a tag for his owned stories.<br>
<b>Test Designed By:</b> <a href='MehmetBilalYasar.md'>Mehmet Bilal Yasar</a><br>
<b>Test Design Date:</b> 29.03.2015<br>
<b>Test Executed By:</b> N/A<br>
<b>Test Execution Date:</b> N/A<br>
<b>Pre-condition 1:</b> Registered user must be logged in to the system <br>
<b>Pre-condition 2:</b> There must be a story that ready to tagging before the publishing <br>
<b>Dependencies:</b> N/A<br>

<table><thead><th> <b>Steps</b> </th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th></thead><tbody>
<tr><td>1 </td><td>Click the add tags button </td><td>  </td><td>Tagging frame will be loaded to screen  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>2 </td><td>User will add a tag </td><td>tag="bogazici"</td><td>  </td><td>tag will be added, some related tags will be displayed</td><td>N/A</td><td>N/A</td></tr></tbody></table>




<h3>Test Case ID: TC_SE_1</h3>
<b>Test Priority:</b> Medium<br>
<b>Module Name:</b> Simple Searching<br>
<b>Test Title:</b> Searching for a keyword without using advanced search options<br>
<b>Description:</b> A user shall be able to search for stories including or tagged by desired keyword(s).<br>
<b>Test Designed By:</b> <a href='AbdulkadirCelikkanat.md'>Abdulkadir Çelikkanat</a><br>
<b>Test Design Date:</b> 29.03.2015<br>
<b>Test Executed By:</b> N/A<br>
<b>Test Execution Date:</b> N/A<br>
<b>Pre-condition:</b> At least one story including or tagged by desired keyword(s).<br>
<b>Dependencies:</b> N/A<br>

<table><thead><th> <b>Steps</b> </th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th></thead><tbody>
<tr><td>1 </td><td>Navigate to the search page or find the search box in the home page.</td><td>URL="www.sculture.com/search/"</td><td>Search page is loaded </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>2 </td><td>Type the keyword(s) into the search box.</td><td>keyword=”Diwali”</td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>3 </td><td>Click on the “Search” button</td><td>  </td><td>All stories containing the “Diwali” or tagged by “Diwali” shows up</td><td>N/A</td><td>N/A</td><td>N/A</td></tr></tbody></table>



<h3>Test Case ID: TC_SE_2</h3>
<b>Test Priority:</b> Medium<br>
<b>Module Name:</b> Advanced Searching<br>
<b>Test Title:</b> Searching for a keyword with using advanced search options<br>
<b>Description:</b> A user shall be able to search for stories including or tagged by desired keyword(s), written by a specific user, in certain time interval and containing images or videos. <br>
<b>Test Designed By:</b> <a href='AbdulkadirCelikkanat.md'>Abdulkadir Çelikkanat</a><br>
<b>Test Design Date:</b> 29.03.2015<br>
<b>Test Executed By:</b> N/A<br>
<b>Test Execution Date:</b> N/A<br>
<b>Pre-condition:</b> At least one story including or tagged by desired keyword(s), written by a user "Fatih", containing an image, and added between 2014.01.04 and 2014.03.17, <br>
<b>Dependencies:</b> N/A<br>

<table><thead><th> <b>Steps</b> </th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th></thead><tbody>
<tr><td>1 </td><td>Navigate to the search page or find the search box in the home page.</td><td>URL="www.sculture.com/search/"</td><td>Search page is loaded </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>2 </td><td>Click on the “Advanced search” button</td><td>  </td><td>Advanced search options appear</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>3 </td><td>Type the keyword(s) into the search box.</td><td>keyword=”Diwali”</td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>4 </td><td>Type the username to  search for stories written by a certain user</td><td>writtenBy="Fatih" </td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>5 </td><td>Determine the time interval to find stories added in certain time interval</td><td>startTime=”2014.01.04” , endTime=”2014.03.17”</td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>6 </td><td>Select the location to find stories about a certain location</td><td>location="India"</td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>7 </td><td>Select time date to find stories about a certain year</td><td> year="1960" </td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>8 </td><td>Mark the checkbox “stories containing images”</td><td>containImage=”True”</td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>9 </td><td>Do not mark the checkbox “stories containing videos”</td><td>containVideo=”False”</td><td>  </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>10</td><td>Click on the “Search” button</td><td>  </td><td>All stories including the “Diwali” or tagged by “Diwali”, written between 2014.01.04 and 2014.03.17, by the user “Fatih” and containing an image.</td><td>N/A</td><td>N/A</td><td>N/A</td></tr></tbody></table>

<h3>Test Case ID: TC_FU_1</h3>
<b>Test Priority:</b> Medium<br>
<b>Module Name:</b> Follow a User<br>
<b>Test Title:</b> Following a user<br>
<b>Description:</b> A user shall be able to follow another user<br>
<b>Test Designed By:</b> <a href='GamzeIremKas.md'>Gamze İrem Kaş</a><br>
<b>Test Design Date:</b> 29.03.2015<br>
<b>Test Executed By:</b> N/A<br>
<b>Test Execution Date:</b> N/A<br>
<b>Pre-condition:</b> User must be logged into the system<br>
<b>Dependencies:</b> N/A<br>

<table><thead><th> <b>Steps</b> </th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th></thead><tbody>
<tr><td>1 </td><td>Navigate to profile page of the target user</td><td>URL="www.sculture.com/profile/targetusername"</td><td>Public parts of profile page is loaded on browser</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>2 </td><td>Click on "Follow" button</td><td>  </td><td>System sends follow request to the target user.</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>3 </td><td>Target user accepts the request</td><td>confirmRequest="true"</td><td>System updates following and follower lists of users </td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>4 </td><td>Navigate to profile page of target user</td><td> URL="www.sculture.com/profile/targetusername"</td><td> Public and private parts of profile page is loaded on browser</td><td>N/A</td><td>N/A</td><td>N/A</td></tr></tbody></table>

<h3>Test Case ID: TC_VS_1</h3>
<b>Test Priority:</b> Medium<br>
<b>Module Name:</b> Voting<br>
<b>Test Title:</b> Voting a Story<br>
<b>Description:</b> A user shall be able to vote a story<br>
<b>Test Designed By:</b> <a href='OguzhanMuratCakmak.md'>Oguzhan Murat Cakmak</a><br>
<b>Test Design Date:</b> 29.03.2015<br>
<b>Test Executed By:</b> N/A<br>
<b>Test Execution Date:</b> N/A<br>
<b>Pre-condition:</b> User has logged in the system. <br>
<b>Dependencies:</b>  A registered account on the site<br>

<table><thead><th> <b>Steps</b> </th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th></thead><tbody>
<tr><td>1 </td><td>Click/Touch a story in order to read</td><td>  </td><td>A story page is loaded</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>2 </td><td>Read story from top to bottom </td><td>story: “Golden Gate in Istanbul”</td><td>Upvote and downvote buttons shall be at the end of the story</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>
<tr><td>3 </td><td>Click/Touch the button</td><td>  </td><td>A vote shall be stored in the system</td><td>N/A</td><td>N/A</td><td>N/A</td></tr>