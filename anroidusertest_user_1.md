Device: Nexus 4
Version: 6.0

<h3>Test Case ID: TC\_RG\_1</h3>
<b>Test Priority:</b> High<br>
<b>Module Name:</b> Registration<br>
<b>Test Title:</b> Registration with Email and Password<br>
<b>Description:</b> A user shall be able to register the system via using his email and password<br>
<b>Test Designed By:</b> [[Fatih Doğan | FatihDogan]]<br>
<b>Test Design Date:</b> 06.01.2016<br>
<b>Test Executed By:</b> S. Dogan<br>
<b>Test Execution Date:</b>  06.01.2016 <br>
<b>Pre-condition:</b> N/A <br>
<b>Dependencies:</b> A valid email address<br>

<table>
	<thead>
		<th> <b>Steps</b></th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th>
	</thead>
	<tbody>
		<tr><td>	1	</td><td>	Open the application													</td><td>																	</td><td>	Home tab is loaded with trending stories					</td><td>			As expected					</td><td>				PASS			</td><td>								</td></tr>
		<tr><td>	2	</td><td>	Navigate yo third tab, Profile Tab										</td><td>																	</td><td>	LOGIN/REGISTRATION button is visible						</td><td>			As expected					</td><td>				PASS			</td><td>								</td></tr>
		<tr><td>	3	</td><td>	Click LOGIN/REGISTRATION button											</td><td>																	</td><td>	Login screen is loaded										</td><td>			As expected					</td><td>				PASS			</td><td>								</td></tr>
		<tr><td>	4	</td><td>	Click DON'T HAVE ACCOUNT? CLICK TO REGISTER button						</td><td>																	</td><td>	Register screen is loaded									</td><td>			As expected					</td><td>				PASS			</td><td>								</td></tr>
		<tr><td>	5	</td><td>	Fill the username field													</td><td>										username= your-name			</td><td>																</td><td>			As expected					</td><td>				PASS			</td><td>								</td></tr>
		<tr><td>	6	</td><td>	Fill the email address field											</td><td>										email= your-email address	</td><td>																</td><td>			As expected					</td><td>				PASS			</td><td>								</td></tr>
		<tr><td>	7	</td><td>	Fill the password field													</td><td>										password= your-password		</td><td>																</td><td>			As expected					</td><td>				PASS			</td><td>								</td></tr>
		<tr><td>	8	</td><td>	Fill the confirm password field with same password						</td><td>										password= your-password		</td><td>																</td><td>			As expected					</td><td>				PASS			</td><td>								</td></tr>
		<tr><td>	9	</td><td>	Click on REGISTER button												</td><td>																	</td><td>	Main screen is loaded. Story create button is visible.		</td><td>			As expected					</td><td>				PASS			</td><td>		I cannot move between username, email and passwords by clicking enter. After writing password confirmation, clickimg enter should click register button automatically						</td></tr>
		<tr><td>	10	</td><td>	Click on three dot on top												</td><td>																	</td><td>	A menu which contains Logout is opened						</td><td>			As expected					</td><td>				PASS			</td><td>								</td></tr>
		<tr><td>	11	</td><td>	Click Log out															</td><td>																	</td><td>	Main screen is loaded. Story create button is not visible.	</td><td>			As expected					</td><td>				PASS			</td><td>								</td></tr>
			</tbody>
</table>
				

<h3>Test Case ID: TC\_RG\_2</h3>
<b>Test Priority:</b> High<br>
<b>Module Name:</b> Registration<br>
<b>Test Title:</b> Logging in with Email and Password<br>
<b>Description:</b> A user shall be able to login the system via using his email and password<br>
<b>Test Designed By:</b> [[Fatih Doğan | FatihDogan]]<br>
<b>Test Design Date:</b> 06.01.2016<br>
<b>Test Executed By:</b> S. Dogan<br>
<b>Test Execution Date:</b>  06.01.2016 <br>
<b>Pre-condition:</b> N/A <br>
<b>Dependencies:</b> An account<br>

<table>
	<thead>
		<th> <b>Steps</b></th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th>
	</thead>
	<tbody>																		
		<tr><td>	1	</td><td>	Open the application																	</td><td>												</td><td>	Home tab is loaded with trending stories				</td><td>	As expected					</td><td>	PASS					</td><td>								</td></tr>
		<tr><td>	2	</td><td>	Open the third tab, Profile																</td><td>												</td><td>	LOGIN/REGISTRATION button is visible					</td><td>	As expected					</td><td>	PASS					</td><td>								</td></tr>
		<tr><td>	3	</td><td>	Click LOGIN/REGISTRATION button		 													</td><td>												</td><td>	Login screen is loaded									</td><td>	As expected					</td><td>	PASS					</td><td>								</td></tr>
		<tr><td>	4	</td><td>	Enter emai address																		</td><td>						your-email-adress		</td><td>															</td><td>	As expected					</td><td>	PASS					</td><td>								</td></tr>
		<tr><td>	5	</td><td>	Enter password																			</td><td>						your-password			</td><td>															</td><td>	As expected					</td><td>	PASS					</td><td>	Same problems with enter button on Registration							</td></tr>
		<tr><td>	6	</td><td>	Click LOGIN/BUTTON																		</td><td>												</td><td>	Main page												</td><td>	As expected					</td><td>	PASS					</td><td>								</td></tr>
			</tbody>
</table>
												
<h3>Test Case ID: TC\_SC\_1</h3>
<b>Test Priority:</b> High<br>
<b>Module Name:</b> Story Creation<br>
<b>Test Title:</b> Story Creation<br>
<b>Description:</b> A user shall be able to create stories<br>
<b>Test Designed By:</b> [[Fatih Doğan | FatihDogan]]<br>
<b>Test Design Date:</b> 06.01.2016<br>
<b>Test Executed By:</b> S. Dogan<br>
<b>Test Execution Date:</b>  06.01.2016 <br>
<b>Pre-condition:</b> N/A <br>
<b>Dependencies:</b> An account<br>

<table>
	<thead>
		<th> <b>Steps</b></th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th>
	</thead>
	<tbody>									
		<tr><td>	1	</td><td>	Navigate to main screen																								</td><td>				</td><td>		Main screen is loaded								</td><td>		As expected						</td><td>	PASS				</td><td>							</td></tr>
		<tr><td>	2	</td><td>	Click the button with pencil image.																					</td><td>				</td><td>		Story creation screen								</td><td>		As expected						</td><td>	PASS				</td><td>							</td></tr>
		<tr><td>	3	</td><td>	Enter desired title																									</td><td>				</td><td>															</td><td>		As expected						</td><td>	PASS				</td><td>							</td></tr>
		<tr><td>	4	</td><td>	Enter desired content																								</td><td>				</td><td>															</td><td>		As expected						</td><td>	PASS				</td><td>							</td></tr>
		<tr><td>	5	</td><td>	Enter desired tags. Click , after each tag																			</td><td>				</td><td>															</td><td>		As expected						</td><td>	PASS				</td><td>			I think we should not have to click , after last tag.				</td></tr>
		<tr><td>	6	</td><td>	Click ADD IMAGE button and add desired images																		</td><td>				</td><td>		Images are added									</td><td>		As expected						</td><td>	PASS				</td><td>							</td></tr>
		<tr><td>	7	</td><td>	Click SAVE Button																									</td><td>				</td><td>															</td><td>		As expected						</td><td>	PASS				</td><td>							</td></tr>
		<tr><td>	8	</td><td>	Navigate to Profile tab																								</td><td>				</td><td>															</td><td>		As expected						</td><td>	PASS				</td><td>							</td></tr>
		<tr><td>	9	</td><td>	If the story is not visible, wait until the story list is cleared.If list is cleared, try to scroll page			</td><td>				</td><td>															</td><td>		At first, the list was emtpy. When I tried to scroll, the story is listed.				</td><td>	PASS				</td><td>			This step is complex.				</td></tr>
		<tr><td>	10	</td><td>	Open the story																										</td><td>				</td><td>		The story content as it is entered					</td><td>		As expected						</td><td>	PASS				</td><td>							</td></tr>
		</tbody>
</table>

	
<h3>Test Case ID: TC\_SC\_2</h3>
<b>Test Priority:</b> High<br>
<b>Module Name:</b> Story Creation<br>
<b>Test Title:</b> Story Modification<br>
<b>Description:</b> A user shall be able to modify his/her stories<br>
<b>Test Designed By:</b> [[Fatih Doğan | FatihDogan]]<br>
<b>Test Design Date:</b> 06.01.2016<br>
<b>Test Executed By:</b> S. Dogan<br>
<b>Test Execution Date:</b>  06.01.2016 <br>
<b>Pre-condition:</b> N/A <br>
<b>Dependencies:</b> An account<br>

<table>
	<thead>
		<th> <b>Steps</b></th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th>
	</thead>
	<tbody>
		<tr><td>	1	</td><td>	Navigate to the Profile tab																						</td><td>						</td><td>	List of your stories are loaded							</td><td>	As expected					</td><td>	PASS					</td><td>							</td></tr>
		<tr><td>	2	</td><td>	Click one of your stories																						</td><td>						</td><td>	Story is opened											</td><td>	As expected					</td><td>	PASS					</td><td>							</td></tr>
		<tr><td>	3	</td><td>	Click three dots on the top of the screen																		</td><td>						</td><td>	Top down menu is opened									</td><td>	As expected					</td><td>	PASS					</td><td>							</td></tr>
		<tr><td>	4	</td><td>	Click edit button																								</td><td>						</td><td>	Story modification screen is loaded						</td><td>	As expected					</td><td>	PASS					</td><td>							</td></tr>
		<tr><td>	5	</td><td>	Modify content, add, remove images																				</td><td>						</td><td>															</td><td>	As expected					</td><td>	PASS					</td><td>							</td></tr>
		<tr><td>	6	</td><td>	Click SAVE																										</td><td>						</td><td>	Main screen is loaded									</td><td>	As expected					</td><td>	PASS					</td><td>							</td></tr>
		<tr><td>	7	</td><td>	Navigate to Profile tab																							</td><td>						</td><td>															</td><td>	As expected					</td><td>	PASS					</td><td>							</td></tr>
		<tr><td>	8	</td><td>	If the story is not visible, wait until the story list is cleared.If list is cleared, try to scroll page		</td><td>						</td><td>															</td><td>	As expected					</td><td>	PASS					</td><td>		Again, this step is complex					</td></tr>
		<tr><td>	9	</td><td>	Open the story																									</td><td>						</td><td>	New content is loaded									</td><td>	As expected					</td><td>	PASS					</td><td>							</td></tr>
	</tbody>
</table>

<h3>Test Case ID: TC\_SV\_1</h3>
<b>Test Priority:</b> High<br>
<b>Module Name:</b> Story Viewing<br>
<b>Test Title:</b> Story Viewing, Voting and Commenting<br>
<b>Description:</b> A user shall be able to read other stories, ote them and comment on them<br>
<b>Test Designed By:</b> [[Fatih Doğan | FatihDogan]]<br>
<b>Test Design Date:</b> 06.01.2016<br>
<b>Test Executed By:</b> S. Dogan<br>
<b>Test Execution Date:</b>  06.01.2016 <br>
<b>Pre-condition:</b> N/A <br>
<b>Dependencies:</b> An account<br>

<table>
	<thead>
		<th> <b>Steps</b></th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th>
	</thead>
	<tbody>
		<tr><td>	1	</td><td>	Navigate to Home tab																								</td><td>				</td><td>	Trending stories										</td><td>		As expected		</td><td>	PASS				</td><td>								</td></tr>
		<tr><td>	2	</td><td>	Open one of the stories which has image																				</td><td>				</td><td>	Story is loaded											</td><td>		As expected		</td><td>	PASS				</td><td>								</td></tr>
		<tr><td>	3	</td><td>	Click one of the images																								</td><td>				</td><td>	Image is open on full screen							</td><td>		As expected		</td><td>	PASS				</td><td>								</td></tr>
		<tr><td>	4	</td><td>	Click back button																									</td><td>				</td><td>	Returned to the story page								</td><td>		As expected		</td><td>	PASS				</td><td>								</td></tr>
		<tr><td>	5	</td><td>	Click Like or Dislike																								</td><td>				</td><td>	Clicked button is highlighted							</td><td>		As expected		</td><td>	PASS				</td><td>								</td></tr>
		<tr><td>	6	</td><td>	Write a comment on the field over COMMENT button																	</td><td>				</td><td>															</td><td>		As expected		</td><td>	PASS				</td><td>								</td></tr>
		<tr><td>	7	</td><td>	Click COMMENT button																								</td><td>				</td><td>	Comment is added on the top of the comments				</td><td>		As expected		</td><td>	PASS				</td><td>								</td></tr>
	</tbody>                                                                                                                                                                                                                 
</table>

<h3>Test Case ID: TC\_UF\_1</h3>
<b>Test Priority:</b> Medium<br>
<b>Module Name:</b> User Following<br>
<b>Test Title:</b> Following and Subscriptions<br>
<b>Description:</b> A user shall be able to follow other users<br>
<b>Test Designed By:</b> [[Fatih Doğan | FatihDogan]]<br>
<b>Test Design Date:</b> 06.01.2016<br>
<b>Test Executed By:</b> S. Dogan<br>
<b>Test Execution Date:</b>  06.01.2016 <br>
<b>Pre-condition:</b> N/A <br>
<b>Dependencies:</b> An account<br>

<table>
	<thead>
		<th> <b>Steps</b></th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th>
	</thead>
	<tbody>
		<tr><td>	1	</td><td>	Navigate to Home tab																							</td><td>					</td><td>	Trending stories										</td><td>	As expected						</td><td>	PASS				</td><td>								</td></tr>
		<tr><td>	2	</td><td>	Open one of the stories (not one of yours)																		</td><td>					</td><td>	Story is loaded											</td><td>	Some tags are overlaped by image.				</td><td>	PASS				</td><td>								</td></tr>
		<tr><td>	3	</td><td>	Click username on the right of the Title																		</td><td>					</td><td>	User profile page is loaded								</td><td>	As expected						</td><td>	PASS				</td><td>								</td></tr>
		<tr><td>	4	</td><td>	Click FOLLOW button																								</td><td>					</td><td>	Button becomes UNFOLLOW									</td><td>	As expected						</td><td>	PASS				</td><td>								</td></tr>
		<tr><td>	5	</td><td>	Press back button																								</td><td>					</td><td>	Story page												</td><td>	As expected						</td><td>	PASS				</td><td>								</td></tr>
		<tr><td>	6	</td><td>	Press back button																								</td><td>					</td><td>	Home tab												</td><td>	As expected						</td><td>	PASS				</td><td>								</td></tr>
		<tr><td>	7	</td><td>	Navigate to the second tab																						</td><td>					</td><td>	Stories of the followed user are listed					</td><td>	As expected						</td><td>	PASS				</td><td>								</td></tr>
	</tbody>
</table>

<h3>Test Case ID: TC\_SE\_1</h3>
<b>Test Priority:</b> High<br>
<b>Module Name:</b> Search<br>
<b>Test Title:</b> Search <br>
<b>Description:</b> A user shall be able to search stories<br>
<b>Test Designed By:</b> [[Fatih Doğan | FatihDogan]]<br>
<b>Test Design Date:</b> 06.01.2016<br>
<b>Test Executed By:</b> S. Dogan<br>
<b>Test Execution Date:</b>  06.01.2016 <br>
<b>Pre-condition:</b> N/A <br>
<b>Dependencies:</b> An account<br>

<table>
	<thead>
		<th> <b>Steps</b></th><th> <b>Test Steps</b> </th><th> <b>Test Data</b> </th><th> <b>Expected Result</b> </th><th> <b>Actual Result</b> </th><th> <b>Status (Pass/Fail)</b> </th><th> <b>Notes</b> </th>
	</thead>
	<tbody>
		<tr><td>	1	</td><td>	Navigate to main screen																						</td><td>						</td><td>																</td><td> As expected						</td><td>	PASS				</td><td>									</td></tr>
		<tr><td>	2	</td><td>	Click magnifier icon on the top																				</td><td>						</td><td>		Search screen is loaded									</td><td> As expected						</td><td>	PASS				</td><td>									</td></tr>
		<tr><td>	3	</td><td>	Write saerch term	coffee																					</td><td>						</td><td>																</td><td> As expected						</td><td>	PASS				</td><td>									</td></tr>
		<tr><td>	4	</td><td>	Click enter																									</td><td>						</td><td>		Search results which contain coffee and other drinks	</td><td> As expected						</td><td>	PASS				</td><td>			There is no indicator which tells the apps tries to download stories						</td></tr>
	</tbody>
</table>
