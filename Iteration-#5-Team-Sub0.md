[Planning and Estimating](#planning) <br>
[Initial Goals](#goals) <br>
[Predicted Complications](#complications) <br>
[Pair Programming](#teamwork) <br>
[Testing](#testing) <br>
[Progress Reports](#progressReports)



##Sub-Group
#####Sub0
- Jacob
- Joe
- Mitch
- Peter
- Savannah

#####Schedule
- See the white board.

#####Communication
- Currently, we are using the wikis to communicate as well as talking in person in lab and during class. Helpful commit messages are also used for communication.
  * We also use texts to inform absent members of when we will be working so that no one is left out of "the loop."
  * Communication between groups seems to be starting of strong again. Hopefully we can maintain this momentum.



<a name="planning" />
##Planning & Estimating

- __We are shooting for ~10 units.__

- __Potential Stories__:
- New page for commenting.
  * Estimate:  4.5 units
- Comment on anything.
  * Estimate:  1.5 unit
  * Dependency - The 1 unit is dependent upon having the new page done.
  * Edit 12/02: After talking with Elena, she felt the existing functionality is plenty. (Highlight in abstract or highlight nothing for a general view.)
- Make permission system for comments (ie - users set what type of role can see a given comment.)
  * Estimate:  2.5 units
  * Ask is they always want Admin/Co-Chair to see comments.
- Make the names of commenters hidden to presenters/co-presenters/advisers.
  * Estimate:  1 unit
- Ability to declare comments as completed/handled.
  * Estimate:  3 units
- Restrict ability to resubmit based on the status of a submission.
  * Estimate:  3 units
- Ability to edit an unapproved resubmission.
  * Estimate:  3.5 units
- Hover over comments to display information for it.
  * Estimate:  5 units
  * Dependent upon new page and showing comments in place.

- __"Going to do Stories"__:
- Make the names of commenters hidden to presenters/co-presenters/advisers.
  * Estimate:  1 unit
- Make the page refresh after a resubmission is approved.
  * Estimate:  1 unit
- Fix bug with patching DB and losing comments.
  * Estimate: 2.5 units

- __Ask Customers__:
- Both questions are part of stories we did not consider to be prioritized. If the customer changes her mind and wants anything involving these questions done, they will be asked.
- How they want comments all to be viewable.
  * Options:  Comments on side, Embed all the comments simultaneously, one at a time ok?
- Can't resubmit based on status,  switch to turn off flag ability, open or closed for resubmission?

- __Above this point was planning out and estimating potential stories based on feedback. Left in so the planning could be seen and referenced.__



<a name="goals" />
##Initial Goals / Stories / Work Done

### Stories for this Iteration (only Team Sub 0)

- __Process for Estimating/Confirmation with the Customer__:  We talked with Elena on 12/02 to confirm the stories for this iteration. At that time, she also agreed with the idea of making the code readable and ready for anyone who inherits it as being a "Story." We do not weight or put estimates on the clean-up process and refactoring. The way we factor that into our story estimates is by lowering the number of units we take on as to have appropriate time for the clean-up itself. We also did the same for considering some time for writing more automated tests, helping other groups with issues, handling issues that appeared in the previous iteration, and styling. We can reasonably assume that at least a few of those tasks will be done throughout the iteration. The idea is to not take on too many stories so that clean-up can be done effectively, and as always, if we have the time, then we get more done.

- __Story__:  New Page for Commenting.
  * Estimate:  4.5 units
  * At the time of this story's inception, we are not sure if this means a new, nicer view in the details page, a new view altogether in the submission list page, or a new route altogether. We will like be doing something with a new view in the submission list page.
  * On 12/03, we planned out the new view. We decided to keep the comments on the details page since it already shows any information that would need to be commented on. The new view is going to involve having the commenting system on the side of the page so that it is more in-line with Google Docs Comments as the customer originally desired.
  * We will want to update one submission in the seed to have a bunch of comments for the demo. Also, have resubmissions with comments on the old versions.
  * The bulk of it has been completed as of 12-04.
    * Need to update context button to details.
    * Style it more and test it. (Re-word the existing manual tests).
  * Context button updated and styled. 12/05.
    * Just needs manual tests and work from the other stories.
  * We have an issue with keeping track of indices even if they aren't highlighting abstracts.
    * Fixed 12-07. THe story is now fully complete (unless we choose to modalize).
  * Manual comments added for the last issue. Rest is tested through old (updated) manual tests. 12/08.

- __Story__:  Comments that are carried over to resubmission still show in context on submission they were made on.
  * Estimate:  2 units
  * Customer said they thought this is the best way to handle comments that are carried over since location in an abstract may no longer make sense and comment may no longer be relevant to the new abstract.
  * Finished on 12/02. Did some testing, but needs to be done more. Tests should be written up for it.
    * There can be an issue if the browser blocks pop-ups.
      * Doing some work with modals to prevent this issue from occurring.
  * Manual test written for the story. 12/08

- __Story__:  Hide who made a comment from presenters, co-presenters and advisers.
  * Estimate:  1 unit
  * Might want to wait on doing this until advisers have been updated by the other group (Numero Uno).
  * In a position where we can do this now. 12/05.
  * Completed as of 12/06.
    * Tested on localhost, no issues. Should be tested more thoroughly on Heroku.
    * Needs manual tests.
  * Manual test written. 12/08
  * Modals implemented for details and delete. Not doing them for input due to being more complex. 12/08

- __Story__:  Refresh the page automatically after a resubmission is approved so the user doesn't have to manually.
  * Estimate:  1 unit
  * Completed as of 12/02.
    * Tested after completion. Will want to test again on Heroku.
  * Tested on Heroku on 12/05. Works well.
  * Still works on Heroku. 12/08.

- __Story__:  Fix bug where comments must be replaced "manually" in a submission whenever the submission is patched.
  * Estimate:  2.5 units
  * Seems to be complete as of 12/02.
    * Needs to be THOROUGHLY tested.
    * Also, need to finish removing manual replacing of comments from patches in various locations.
  * Finished removing manual replacing of comments from the rest of the patch locations. 12/02. Comments are no longer being erased as desired.
  * This is automatically manually checked through other stories.
    * We have also explicitly done testing for this.

- __Total Weight of Stories Shooting for__:  10 units
- __Total Weights of Stories for Sub0__:  11 units
  * Due to the inherent necessity of some of the stories, we are okay with going over our desired limit of 10 units. Initial luck with automated testing also helps us to be optimistic since we opened the door for everyone to test.

### Other Work to be Done

- __Test__:  We (our subgroup specifically) need to get some sort of automated testing done. Either testing with the database or filters are our most reasonable options.
  * Joe has been looking into the big issue with SocktIO so we can make progress here. 11/20.
    * We got it fixed at the start of iteration 5. 12/01.
  * Some tests were written for the filter functions.
  * Wrote automated test for converting sponsors array during resubmission in the subform controller.
  * Travis-CI is working again. 12/01
  * See Testing for other automated tests and manual tests. Our group has written _several_.

- __Handle Wiki Issues__: There are some issues on the wiki from the end of last ireation that we would also like to resolve this iteration.
  * One of these issues turned into a story that the customer would like done (Handling comments during resubmission).
  * Main issue is how to handle advisers if change on resubmission.
    * This is taken care of on 12/06.
      * Want to give a warning if they are not in the default status, but they don't have adviser approval.
        * Done. 12/07
    * Manual test written since this bug led to new functionality. Part of resubmission's tests.

- __Clean-Up__:  This involves a variety of tasks revolving around making sure the project is ready to be taken out of our hands.
  * Writing clean code, commenting code, commenting out incomplete code and commenting on it.
    * _Elena stressed this as being as important as a story!!!_
    * Commented and organized code on subform. 12/03.
    * We have commented on code and organized it in several other places. 12/10.
  * Getting rid of our picture on the site!
    * Removed on 12/04.
  * Make the website look good throughout. Lots of stylizing here. Fixing little issues.
    * May want to have an "outsider" test for this.
      * Feedback from Jeremy: Thought it looked nice and intuitive. 12/05.
    * We are experimenting with how it looks on various mobile platforms since that is a possibility for what students may use. 12/02
      * As of 12/05, it should be looking good for all views that aren't limited to admins.
      * As of 12/10, it is functional for all views on mobile (maybe not the prettiest though).
    * Working with Team 10 on replacing confirmation pop-ups with modals. Helps avoid issues with pop-up blockers. -12/04

- __Additional Work Done__: 
  * At the start of the iteration, we got Socket-IO working for automated testing purposes.
  * Wrote some automated tests as a proof of concept.
    * See testing above.
  * Experimenting with mobile for styling.
  * Wrote test framwork/example for team 10.
  * Fixed bugs from pushes from both other teams.
  * Answered other team's questions for most of a class.
  * Worked on Modals with Team 10 to replace confirmation windows.
  * Random submission generator for testing.
  * Fixed issue with T-Shirt pushing to database.
  * Fixing other groups' broken styling.
  * Seriously, we are fixing A LOT of other people's broken stuff.
  * Modals for comments where applicable.
  * Make buttons more flexible for resubmission.
  * We likely did more than I can remember to put on here.



### Out of Scope
- Finishing the notification system.
- Several of the new features the customers talked about at the end of iteration 4 for the comment and resubmission system.
  * Elena was made aware that clean-up means we don't have a lot of time for new features and functionality.



<a name="complications" />
##Predicted Complications
- Obviously, there is potential for version control issues.
  * If there are issues, it is better to share them and work them out than try to figure it out yourself to avoid upsetting people.
- Time for testing:
  * We should be able to write automated tests with Sock-IO fixed, but we are so behind it would take large amounts of time anyways.
  * We'll try to get tests implemented on some of the more "complex" systems.
- Scope:
  * The number of stories we got from feedback from the customers is far more than we can accomplish this iteration. Even if we don't focus on clean-up at all, there is likely more than we can do (without giving up on our other classes). We also need time for clean-up too.
  * After talking with Elena, she seemed understanding about wanting to make the code ready for others to work with.



#### Notes from Previous Iterations:
- See notes from anyone who took them, talk to KK, see various wikis or look in shared class folder.



<a name="teamwork" />
##Pair Programming
- Here are a few of the various examples of pair programming:
  * Joe and Jacob on refresh after resubmission approval.
  * Jacob and Joe on prototyping a new view for comments.
  * Mitch and Jacob on patch comments bug.
  * Mitch, Jacob and Joe on bug with pop-ups as well as finishing up patch bug story.
  * Jacob and Joe on cleaning up code for subform.
  * Joe and Mitch on the new commenting view.
  * Peter and Joe on fixing other groups bugs that were pushed.
  * Jacob and Peter on writing tests.
  * Jacob and Mags on Heroku and merge conflicts.
  * Joe and Nic on Modal stuff.
  * Mitch, Jacob, and Joe on anonymity with comments.
  * Mitch and Jacob on writing, running, and debugging manual tests.
  * Joe and Jacob on cleaning up various files.
- Currently, we are probably sitting at right around 80% pair programming.

- Here are a few of the various examples of collaboration (Separate category now as to not blur the line between collaboration and pair programming so much:
  * Jacob, Peter, Mitch, Joe on planning out and estimating stories.
  * Jacob and Joe meeting with Elena to confirm stories.
  * Everyone planning out the new commenting view!
  * Jacob and Emma on the adding of co-advisers.
  * Savannah, Joe and Jacob of modifying and cleaning code.
  * Peter and Jacob on styling.
  * Peter and both other groups on styling.
  * Joe and team 10 on testing.
    * Also on issues with buttons.
  * Jacob, Joe and Numero Unos on dropdowns for filtering.
  * Jacob, Peter, and Joe on styling.
  * Jacob, Joe, Peter, Mitch on debugging from testing.
  * Members of each team on presentation set up.




<a name="testing" />
##Testing / Manual Tests to Run
- Maggie has the Travis-CI account set up.
  * We have been consistently monitoring the tests from here throughout the iteration and working to fix issues with them as they appear.
    * Our group (Sub0) specifically has been dealing with them frequently. Other groups may have as well.
- Joseph fixed the issue with Socket-IO!!!!!!!! (12/01)

- __Automated Tests Written__:
- _Note_: We will likely forget to update this with all the automatic tests we write.
- Tests for filter functions in sublist controller.
- Test for sponsor array modifier function used during resubmission in the subfrom controller.
- Wrote a test template for team 10.
  * Status editor stuff.
- Wrote mock authentication service so you can simulate being a user in tests.
- Wrote tests for SEVERAL more functions in the sublist controller.
- Wrote tests for resubmission functions in sublist.
- Wrote tests for the check email functions in subform.
- As of 12/07, all the tests (except Emma's old 2) have been written by us. There are 42 tests at the time of writing this.
- As of 12/10, more than 80% of the automated tests written are our teams.


- __Manual Tests__:
- Manual tests are written so that testers can perform them in a step-wise manner. They are given a procedure to follow and expected results. If the expected results are not the actual results, a test has then failed and should be marked as such on a wiki. Ideally, all manual tests will be run whenever significant changes are made. At the very least, tests should be run if anything the test "touches" has been changed. When possible, should be tested on Heroku for full thoroughness. Additionally, previous results should not ever be erased from the wiki. This helps to show when tests were ran and what prior issues may have existed.

- Main wiki has tests from previous iteration (iteration 2, not sure if the Mongo team for iteration 3 wrote any manual tests) that can (and should!) be run by anyone. We will list manual tests relevant to our stories here.

- __Tests for Resubmission Process__:
  * These tests shouldn't change much for last iteration, but new ones may be needed.
  * Tests were added for iteration 5.

- _Admin Privilege Accounts can Flag/Unflag for Resubmission_:  Log into an account with admin privileges. Go to the admin page. Look at System Information and note the number of submissions flagged for resubmit and the number of unapproved resubmissions. Go to submission list. Go to the details view for a submission. Click the "Flag for Resubmission" button; the button should change to a "Remove Resubmit Flag" button. GO back to System Information. There should now be one more submission flagged for resubmit. Return to the deatils for the submission you flagged and click "Remove Resubmit Flag." Return to System Info once more and verify the number of flagged submissions is back to what it started at.
Find another submission that you can log into with the appropriate presenter. Flag the submission for resubmission. Then, log into that presenter's account. View the submission that was flagged in the details view, there should not be a button for resubmitting the submission. Go to the make a new submission page; you should see a message at the top informing you that you have a submission flagged for resubmission. Return to the admin account and unflag the submission. Go back to the presenter and look at the submission in the details view. There should now be a button saying something like "Resubmit this submission."
  * This test is for thoroughly checking that the flags for resubmission are working everywhere.
  * The button turning into an unflag button was lost in a commit somewhere. We are planning on reimplementing as time permits. 12/08.
  * Tested on Heroku on 12/08. Good other than the note above.
    * Note above has been fixed since then.

- _A Presenter can Resubmit the Submission_:  Sign in as any user role that does NOT have admin privileges. If there is no current submission that the account is a presenter of, make a new submission. Once done, go to the details view of that submission. If one already existed, go to its details view. There should be a button towards the top right that say "Resubmit this Submission." Click it. Upon clicking, your submission will automatically be flagged for resubmission and you should be redirected to the submission form page. At the top, there will now be a message indicating that you have a submission flagged for resubmitting and it will be listed. Click it, and the information for it should all show up on the submission form. Additionally, there will be a new required field at the bottom for a comment on why you are resubmitting. Make some changes and add the comment. It will submit like a normal submission. Verify in the submissions DB that it shows up as a new submission with its comment, the id of the submission that it is a resubmission of, the boolean isPrimary is false, and resubmitFlag is false; make sure the original submission's resubmissionFlag is also false now. In the submission list, the submission will now have an indicator by the title signalling that it has a pending resubmission. GO into the details view; scroll down to see the resubmission that you just submitted. It will need to be approved by an admin before it becomes the new displayed submission. Go back to the submission list view, make sure only the original submission shows up. 
  * It's a good idea to follow up this test with the one directly below it.
  * Tested on Heroku on 12/08. Good.

- _An Admin can Approve a Resubmission_:  Have a non-admin user account create a submission, and make a resubmission for it; see previous test for how to do this. Go to the submission list on an admin account. Find the submission that had a resubmission done in the list, make sure the indicator by the title is present showing that the original submission has a resubmission. (The symbol looks like a triangle with an exclamation mark in it.) Go into details. Under the original submission you can see a resubmission with the comment of why it was resubmitted. Go to the details view for the presenter; the user should not be able to make another resubmission while there is a pending resubmission. Click on the trash can to delete it; hit cnacel; verify the resubmission is there. Repeat but actually delete the resubmission; make sure it is deleted in the database and the indicator in the submission list goes away. Have the user do another resubmission. Go into its details page and hit approve; cancel it; the submission is not made the new primary submission. Actually approve it this time; verify that the resubmitted submission is now the submission showing in the submission list and the original submission doesn't show up; verify there is no indicator saying that the submission has a pending resubmission in the submission list; verify the submission can be flagged for resubmission again. Now, go into the database for the submissions and make sure the the original submission has isPrimary set to false in the resubmissionData and the new submission has isPrimary set to true.
  * Tested on Heroku on 12/08. Good.

- _Test that only primary submissions show in sublist_: Make sure there is at least one non=primary submission; this can be done by making a resubmission and approving it. Go to System information for the admin; make sure the total number of submissions and number of non-primary submissions are correct. Go to the submission list; the number of submissions in there should be equal to the total number of submissions minus the number of non-primary submissions.
  * Tested on Heroku on 12/08. Good.

- _Test that advisers are handled appropriately on resubmission_: If a presenter does not have approval for a submission, no resubmit button should appear. The admin should still have the ability to flag for resubmission. Flag a submission for resubmission that has adviser approval. Proceed to resubmit the submission and change the primary adviser. upon resubmission, you should get a warning that you need to email the adviser or they will not know. Approve the resubmission. Check that the presentation no longer has adviser approval in the details view. Beside adviser approval in the details view once the resubmission is approved, there should be an indicator stating that the status is not the initial status, but the submission does not have adviser approval. 
  * Tested on Heroku on 12/08. Good.


- __Tests for Commenting System__:
  * These will need to be modified as functionality is added and the page is changed.
  * Tests updated and added for iteration 5.

- _Comment Section Appears_:  Go to the details view for any submission. Once there, to the right of the abstract, there should be a button that says "New Comment", and mousing over it gives instructions.
  * For the time being, this should show up for all users and there is no filtering for comments.
    * Filtering comments is still out of scope for iteration 5. However, we do make who made a comment anonymous as needed.
  * Tested on Heroku on 12-08. Good.

- _Create a Comment with selected text_:  Highlight text in the abstract area. Select the new comment button; a prompt should appear asking you to enter a comment. First, hit cancel and ensure no new comment appears in the Comments section. Then, without highlighting any text, select the comment button, and hit comment without entering any text; no new comment should appear. Again, select the comment button, enter text this time, and hit OK; a new comment should appear showing with the comment's text and who it was made by. There will be a way to see comments on the comment (a dropdown), a respond button, and a list attached to it with extra features. Now, highlight text in the abstract, hit comment, enter text, and hit OK. The same style of comment should appear under the previous. Now, go into the database for the submission; check that the comments array is populated with the comments made.
  * Tested on Heroku on 12-08. Good.

- _Deleting a comment_:  First, log into an account without admin privileges. If there are no submissions for the account viewable, make a new one. View a submission and make a comment on it (process is outlined above if you need a tutorial). For the new comment, ensure that no "Delete Comment" button has appeared in the extra features drop-down. Then, log into an account with admin privileges. View a submission and make a comment if there isn't one yet. On that comment, there should be a button to "Delete Comment" in the drop down. Click delete comment, hit cancel, make sure it's still there. Click it again, hit OK, make sure the comment disappears. Then, check the database to also ensure it's fully gone.
  * Tested on Heroku on 12-08. Good.

- _View details of comment_:  Any type of user will work. Go into a submission, and make a comment with a selected quote from the abstract. For the new comment, a "details" button will appear in the drop-down. Click the button, a new window will pop-up; in the new window, you can see who made the comment (unless your role is not a reviewer, admin, or cochair), the comment itself, the timestamp for when the comment was made, and the abstract with the quoted text bolded; make sure the correct quoted text is bolded. If no text was highlighted in the abstract, there will be no bolded text in the absract. Exit the new window; you should still see the same details view in the submission details without anything different from before hitting it.
  * Tested on Heroku on 12-08. Good.

- _Responding to Comments_:  Any type of user will work for this. Go into a submission without comments, make a comment. For the new comment, a respond to comment button should appear. Click the button, then click cancel. Open the drop down that says show comments, there should not be any comments for the comment. Now, click respond to comment, don't add any text, and click OK; again, no new comment should appear for the comment. Click respond to comment, add text this time, hit OK; a new response to the comment should now appear. If you hit hide responses again, you shouldn't be able to see the comment. The response will have the comment, a delete button if you have admin privileges and who it was made by and when it was made; make sure to check privileges on the delete response button. As an admin, hit delete and then cancel, make sure it stays. Then, hit delete and OK, make sure it disappears. Add a new response for the comment with text. Go into the database. By now, there should only be the newly created response. Make sure that response is in the database and the deleted response isn't.
  * Tested on Heroku on 12-08. Good.

- _Highlighting text other than abstract_:  Go to any submission for this. Highlight any text information about the submission other than the abstract. Make a new comment with the text highlighted. Go to the details view for the comment. At this time, the abstract's text should still be there, but nothing in it should be bolded. After modals are added, the abstract shouldn't appear at all (if that doesn't go out of scope). Additionally, may want to retest that showing the comment in context still works as expected within the abstract.
  * Tested on localhost on 12-08. Good.

- _Comments on resubmission point to original submission_: Find a submission that you can comment on and resubmit. Select text in the abstract and comment on it. Resubmit the submission, make sure when doing so you modify the abstract. Approve the resubmission. Make a comment on the abstract of the now resubmitted submission. Verify both comments show up on the side. View the original comment's details, you should see the abstract from before you modified it with the comment bolding the text it originally quoted. View the new comment's details, you should see the current (new) abstract from after you modified it with the comment in the correct location. If testing on localhost, go into mongo explorer and verify the comments have the ids of the submissions they were made on.
  * Tested on localhost on 12-08. Good.

- _Anonymity of Commentators_: Find a submission that has a review group and you are a presenter of. Make a comment on it as anyone. Log in as the admin. Verify that below the comment you can see who made it. Also, go into details and verify that you can see who made it. Next, log into the presenter of the submission (make sure the presenter is not a reviewer, chair, or admin). GO to the submission with the comment; make sure you can no longer see who made it below it. Also, go into details and verify you do not see who made it. Log in as a chair role and verify the same results occur as an admin would see. Log in as a reviewer who has the submission in their review group, verify they can see who made the comment in both places. Log into a reviewer not for the group the submission is in. Verify you cannot see the comment in either place.
  * Tested on localhost on 12-08. Good.

- ALL TESTS WERE RUN AFTER DEPLOYING TO HEROKU FOR THE LAST TIME ON 11/24. NO ISSUES.
  * This message is from iteration 4.
- All manual tests were run on 12-08. Want to rerun before the iteration ends on Heroku.
- All manual tests were run on 12-10 on Heroku before the presentation. Good!



<a name="progressReports" />
## Progress Reports for Sub0
####12-2
- Created stories based on customer feedback from iteration 4.
- Gave estimates to the stories.
- Planned the work load that our group could handle.
- Chose stories we thought should be prioritized.
- Fixed issue with SocketIO finally!
  * Wrote some automated tests for the submission list component.
- Carried over the wiki.
- Confirmed stories with our customer, Elena. Did not consult Stephanie since she is still gone.
- Wrote automated test for sponsor array conversion function used during resubmission.
- Completed story of refreshing page when a resubmission is approved.
- Fixed the issue with patching always getting rid of a submission's comments.
  * Still need to remove manually updating comments from the patches.
- Prototyped new view for comments.
  * No luck on a good idea yet.
- Started experimenting with seeing how our website works on mobile.
  * Part of styling.
- Did the story where old comments display on their original submissions when shown in context.
- Finished up patch bug story by removing manual adding of comments from patch's.

####12-4
- Plan for displaying comments.
  * Comments "bubbles" beside abstract.
  * Main buttons.
    * When comment bubble is selected, then can choose which action to use.
  * More like Google Comments.
- Wrote template test for team 10.
  * Status editor stuff.
- Wrote mock authentication service so you can simulate being a user in tests.
- Wrote tests for SEVERAL more functions in the sublist controller.
- Wrote tests for resubmission functions in sublist.
- Commented and organized code on subform controller.
- Fixed pushed bugs from other groups.
- Added glyphicons to various buttons so they are more intuitive.
- Started implementing the new comment view.
  * Bulk of it is implemented. Need to change the details/show in context view.
  * Need to make it look nicer.
- Styled some stuff on status editor.
- Cleaned code in role change.
- Wrote tests for the check email functions in subform.
- Deal with Numero Unos issue with T-shirt and database.
- Wrote a bunch more tests. See tests for details.
- Worked with team 10 on implementing modals for confirmations instead of confirmation windows.
- Heroku was deployed to today.

####12-7
- Re-working the resubmission buttons and how they appear.
- Continuing on the view for comments.
- Fixed ordering in subformeditor and added a missing notes field to the subform.
- Styled to look good for standard user in mobile.
- Styled comment system.
- Fixed T-Shirt 'put'ting in the DB issue.
- Made a button to randomly generate submissions for testing purposes.
- Adding a loading gif to the sublist for lots of submissions.
- Had a random user test the site on Heroku.
  * Found a bug that had already been fixed but not deployed.
- General cleaning of code.
- Did the story for hiding who made comments from users involved on a submission.
- Fixed issue on how adviser approval is handled upon resubmission.
- Fixed other group's issues with styling.
- Added a warning indicator if a submission is not approved but has moved forward with the submission process.
- Fixed layout of filters on sublist.

####12-10
- Improved subform controller.
- Updated old manual tests for commenting to fit with the new view.
  * Ran them all on Heroku while doing so. ALl passed.
  * Still need to write new manual tests.
- Fixed issue where a user could still see who made a comment by looking the details view.
- Wrote more tests.
- Styled more stuff.
- Wrote up the necessary new manual tests for stuff we worked on.
  * Ran on Heroku where possible.
- Reimplemented the unflag button for admins.
- Made a button for presenters to be brought to the place where they resubmit if submission is flagged.
- Started implementing modals in comments where appropriate.
  * Implemented for details and delete.
- Started setting up seed and preparing for the presentation.
- Cleaned up subform controller even more.
- Cleaned up subformeditor controller and HTML.
- Cleaned more and fixed bugs.
- Practiced presentation.

####Heroku deployment.
- Deployed to for testing every day since 12-04. 
  * Mags has done most of this with some assistance from Jacob.
