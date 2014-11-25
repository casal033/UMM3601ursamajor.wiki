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
  * It is worth noting that the communication both within groups and between different groups has been strong. There have been few version control issues, and people have been good about staying off of each other's toes.



<a name="goals" />
##Initial Goals / Plans / Stories

### Stories for this Iteration (only Team Sub 0)

- __Story__: Implement the commenting system for submissions.
  * Estimate:  N/A
  * Team Sub0 is working on it.
  * Experimenting and investigating up till 11/17.
  * Attempting to embed comments into the details view. 11/18
    * No luck. Too many variables. Going to try not embedding.
  * Implemented a non-embedded commenting system. Works nicely. 11/19.
    * Want to: delete, comment on comments, and see a separate embedded view.
  * Separate embedded view is complete. 11/20
  * Delete and comment on comments are both done. 11/22
  * Issue with not being able to store comments in the database is resolved. 11/23
  * Story is entirely complete. 11/23
    * Need to write manual tests and test it.
  * Manual tests written and run on localhost. Bugs were found but squashed. -11/24

- __Story__:  Create a system so users can resubmit submissions, resubmissions have to be approved, and keep track of old submissions ("Linked List of submissions").
  * Estimate:  N/A
  * (Some) Sub-Stories:
    * Add new JSON object to model for submissions. 3 fields: parent id, comment, isFlagged.
      * Done. 11-15.
    * Make a button for presenter to resubmit.
      * Done. 11-17.
    * Make a button for admin to flag for resubmission.
      * Done. 11-17.
    * Make submission form pull old information so it can be edited and resubmitted.
      * Need to figured out something for the sponsors. All others are working. 11-16.
    * Show only original submission in submission list.
      * This is done. 11-16. Want to show resubmission after approved.
        * Now show resubmission after it's approved. 11/18.
    * Allow admin to be able to approve resubmission.
      * This is done. 11-18.
  * Team Sub0 is working on it.
  * Planned out implementation on 11/15. See board for details if not erased.
  * Bulk of it is done as of 11/16. Still need to "work out the details."
  * All of it is done as of 11/20 except for a bug with data-binding for sponsors.
    * Bug is being looked into and is almost taken care of.
      * Bug should be squashed. 11/20.
  * Wrote manual tests. 11/22
    * Led to finding several bugs. 11/22
      * Squashed the bugs. It is now tested. 11/23
  * While implementing carrying over comments to resubmissions and review groups, ran into issues with patching the database. Trying to fix before we need to deploy to Heroku. 11/24
    * Fixed before deploying to Heroku. 11/24

- __Story__:  Transfer submission list and other pieces from the Google Group's code.
  * Estimate:  2 units
  * Jacob and Joe (Team Sub0)
  * Completed as of 11/14.
    * Brought over search for submission list and dropdown for review groups. Don't believe anything else is directly transferable.
      * Search was updated based on feedback from Elena at the end of iteration 3.

- __Test__:  We (our subgroup specifically) need to get some sort of automated testing done. Either testing with the database or filters are our most reasonable options.
  * Joe has been looking into the big issue with SocktIO so we can make progress here. 11/20.
    * No luck. Would take WAY too much time to figure out while taking on all the stories we are. KK is looking into now.
  * We also need to get manual tests written for any new functionality we add.
    * Tests written for resubmission, not yet for comments. 11/23
    * Tests now also written for comments. 11/24

- __Total Weights of Stories for Sub0__: Not relevant for this iteration.

- __Additional Work Done__: 
  * Our group has done a lot of heavy modifying to the application to make it look less like "Software Desgin made it."
    * Peter specifically did a lot of that.
  * We have simplified the submission list back to how it was originally envisioned; it is now just to show that there are submissions and who is important to a submission. Must see details to get additional information.
    * Made it show what Elena mentioned in her response email.
  * Made the Admin page look more like a "hub" for the application.
    * Added a page to put various pieces of information for the administrator.
  * Made the home page look less... well.. less boring.
  * We have put significant amounts of time into debugging issues for all teams that do not particularly belong to any group. 
    * A lot of the times when Travis-CI goes wrong, we have been the ones to look into it.
    * This also includes looking into the infamous "SocketIO" bug.
      * Unfortunately, this has been looked into to no avail. 
  * Jacob and Mags have been working on a lot of the Heroku stuff together.
    * When Mags left the weekend before the iteration ended, Jacob and Nic took over managing this.
  * Solved the "Account Info" bug.
  * Allowed to assign submissions to review group.
  * Made warning messages for reviewing a submission with the review groups member.
  * Prototyped a notification system.
    * It has bugs. Since it was not a main story, we are going to comment it out for the demo and leave it to work on for later.
  * It's getting to be more than I can remember...



###Additional Goals / Baby Stories:
- _See main page for iteration 4 for details._
- _See above for some examples of additional work done outside out our main stories._

- Warning when reviewers are assigned  their advisee's submissions
- Notifications
- Real logout (link available)
  * Numeros Unos?
- Can have up to 4 reviewer groups
- Heroku stuff
  * seed file not going to heroku properly
  * button to save to another collection?
- Usability
- Ask Maggie or Jacob if more baby stories are needed!

### Out of Scope
- Finishing the notification system.
- The story for having the ability to filter who sees a comment.
- Making an individual page for commenting.
  * This is more waiting on hearing what the customer wants for this.



<a name="complications" />
##Predicted Complications
- Obviously, there is potential for version control issues.
  * If there are issues, it is better to share them and work them out than try to figure it out yourself to avoid upsetting people.
- Testing things other than filters.
  * Additionally, it turns out that Emma didn't know how to test Filters as well as she made it sound.
  * There is an issue with SocketIO for testing. See raised issue.
- Various issues with patching the database.



#### Notes from Previous Iterations:
- See notes from anyone who took them, talk to KK, see various wikis or look in shared class folder.



<a name="teamwork" />
##Pair Programming
- Here are a few of the various examples of pair programming:
  * Jacob and Joe on transferring stuff from the Google codebase.
  * Peter and Joe on styling the web page.
  * Jacob and Joe on Tests.
  * Mitch, Joe, and Jacob on the commenting system.
  * Jacob and Joe on the resubmission tools.
  * Peter and Jacob on Styling.
  * Joe and Savannah working on Sponsors field with regards to resubmitting a submission.
  * Jacob and Mitch working on the commenting system and figuring out a way to work with changing indices.
  * Mitch and Joe on the revised commenting system without embedded comments.
  * Joe and Jacob on looking into "Account Info" bug.
  * Jacob and Mags  working on Heroku. (I'm aware Mags isn't on our team.
  * Joe and Savannah on a prototype notification system.
  * Joe and Jacob on fixing up the details view with regards to comments.
  * Joe and Jacob on debugging the resubmission system.
  * Mitch and his brother on the comment system.
  * Jacob, Peter, and Joe on debugging the login.
  * Mitch and Jacob on writing manual tests for comments.
  * Jacob and Peter on writing manual tests for resubmission.
  * Savannah and Joe on making resubmissions carry over comments and review group.
  * Mitch, Joe, Jacob on resubmitting keeping comments.
- It seems we have spent around 80-90% of the time pair programming.



<a name="testing" />
##Testing / Manual Tests to Run
- Maggie has the Travis-CI account set up.
  * We have been consistently monitoring the tests from here throughout the iteration and working to fix issues with them as they appear.
    * Our group (Sub0) specifically has been dealing with them frequently. Other groups may have as well.
- Emma has figured out how to make automated tests for filters.
  * May not actually have them fully figured out. She more tests some simple functions on the page as opposed to the filters. Also, doesn't do much for dependency injection with testing, which is essential for larger tests.
- It would be nice to figure out other automated tests to run.
  * Testing the DBs shouldn't be too difficult. See previous Yeo lab for an example.
    * Saying it shouldn't be too difficult is based on very limited knowledge.
  * Automated testing progress halted severely by SocketIO issues.

- __Manual Tests__:
- Manual tests are written so that testers can perform them in a step-wise manner. They are given a procedure to follow and expected results. If the expected results are not the actual results, a test has then failed and should be marked as such on a wiki. Ideally, all manual tests will be run whenever significant changes are made. At the very least, tests should be run if anything the test "touches" has been changed. When possible, should be tested on Heroku for full thoroughness. Additionally, previous results should not ever be erased from the wiki. This helps to show when tests were ran and what prior issues may have existed.

- Main wiki has tests from previous iteration (iteration 2, not sure if the Mongo team for iteration 3 wrote any manual tests) that can (and should!) be run by anyone. We will list manual tests relevant to our stories here.

- __Tests for Resubmission Process__:
  * The next three tests thoroughly test all new aspects introduced by the resubmission process. If any gaps are found in the testing, document what they are and make more tests to cover them.

- _Admin Privilege Accounts can Flag/Unflag for Resubmission_:  Log into an account with admin privileges. Go to the admin page. Look at System Information and note the number of submissions flagged for resubmit and the number of unapproved resubmissions. Go to submission list. Go to the details view for a submission. Click the "Flag for Resubmission" button; the button should change to a "Remove Resubmit Flag" button. GO back to System Information. There should now be one more submission flagged for resubmit. Return to the deatils for the submission you flagged and click "Remove Resubmit Flag." Return to System Info once more and verify the number of flagged submissions is back to what it started at.
Find another submission that you can log into with the appropriate presenter. Flag the submission for resubmission. Then, log into that presenter's account. View the submission that was flagged in the details view, there should not be a button for resubmitting the submission. Go to the make a new submission page; you should see a message at the top informing you that you have a submission flagged for resubmission. Return to the admin account and unflag the submission. Go back to the presenter and look at the submission in the details view. There should now be a button saying something like "Resubmit this submission."
  * This test is for thoroughly checking that the flags for resubmission are working everywhere.
  * Tested on Heroku on 11/21. No Issues.
  * Passes after debugging. 11/23

- _A Presenter can Resubmit the Submission_:  Sign in as any user role that does NOT have admin privileges. If there is no current submission that the account is a presenter of, make a new submission. Once done, go to the details view of that submission. If one already existed, go to its details view. There should be a button towards the top right that say "Resubmit this Submission." Click it. Upon clicking, your submission will automatically be flagged for resubmission and you should be redirected to the submission form page. At the top, there will now be a message indicating that you have a submission flagged for resubmitting and it will be listed. Click it, and the information for it should all show up on the submission form. Additionally, there will be a new required field at the bottom for a comment on why you are resubmitting. Make some changes and add the comment. It will submit like a normal submission. Verify in the submissions DB that it shows up as a new submission with its comment, the id of the submission that it is a resubmission of, the boolean isPrimary is false, and resubmitFlag is false; make sure the original submission's resubmissionFlag is also false now. In the submission list, the submission will now have an indicator by the title signalling that it has a pending resubmission. GO into the details view; scroll down to see the resubmission that you just submitted. It will need to be approved by an admin before it becomes the new displayed submission. Go back to the submission list view, make sure only the original submission shows up. 
  * It's a good idea to follow up this test with the one directly below it.
  * Tested on localhost on 11/22. No issues. Need to test on Heroku.
  * Passes after debugging. 11/23

- _An Admin can Approve a Resubmission_:  Have a non-admin user account create a submission, and make a resubmission for it; see previous test for how to do this. Go to the submission list on an admin account. Find the submission that had a resubmission done in the list, make sure the indicator by the title is present showing that the original submission has a resubmission. (The symbol looks like a triangle with an exclamation mark in it.) Go into details. Under the original submission you can see a resubmission with the comment of why it was resubmitted. Go to the details view for the presenter; the user should not be able to make another resubmission while there is a pending resubmission. Click on the trash can to delete it; hit cnacel; verify the resubmission is there. Repeat but actually delete the resubmission; make sure it is deleted in the database and the indicator in the submission list goes away. Have the user do another resubmission. Go into its details page and hit approve; cancel it; the submission is not made the new primary submission. Actually approve it this time; verify that the resubmitted submission is now the submission showing in the submission list and the original submission doesn't show up; verify there is no indicator saying that the submission has a pending resubmission in the submission list; verify the submission can be flagged for resubmission again. Now, go into the database for the submissions and make sure the the original submission has isPrimary set to false in the resubmissionData and the new submission has isPrimary set to true.
  * Tested on localhost on 11/22. Would not allow me to submit the resubmission after the first resubmission has been deleted.
  * Fixed issue and tested again on 11/23 on localhost. No issues.

- _Test that only primary submissions show in sublist_: Make sure there is at least one non=primary submission; this can be done by making a resubmission and approving it. Go to System information for the admin; make sure the total number of submissions and number of non-primary submissions are correct. Go to the submission list; the number of submissions in there should be equal to the total number of submissions minus the number of non-primary submissions.
  * Tested on localhost on 11/23, no issues.

- __Tests for Commenting System__:
  * For now, all tests for the commenting system require going to the details view of an abstract, so I will not keep specifying that in individual tests.

- _Comment Section Appears_:  Go to the details view for any submission. Once there, underneath the abstract, there should be a section that says "Comments", gives instructions on how to comment, and a way to add comments.
  * For the time being, this should show up for all users and there is no filtering for comments.
  * Tested 11/24 on localhost, worked fine.

- _Create a Comment with selected text_:  Highlight text in the abstract area. Select the add comment button; a promt should appear asking you to enter a comment. First, hit cancel and ensure no new comment appears in the Comments section. Then, without highlighting any text, select the comment button, and hit comment without entering any text; no new comment should appear. Again, select the comment button, enter text this time, and hit OK; a new comment shouild appear showing "No Associated Quotation", the comment, who it was made by and the timestamp, a way to see comments on the comment, and buttons with extra features. Now, highlight text in the abstract, hit comment, enter text, and hit OK. The same style of comment should appear under the previous, but this time, it has the quoted. Now, go into the database for the submission; check that the comments array is populated with the comments made.
  * Tested on 11/24. Cancel button was broken.
    * Fixed immediately and tested again. No issues.

- _Deleting a comment_:  First, log into an account without admin privileges. If there are no submissions for the account viewable, make a new one. View a submission and make a comment on it (process is outlined above if you need a tutorial). For the new comment, ensure that no "Delete Comment" button has appeared. THen, log into an account with admin privileges. View a submission and make a comment if there isn't one yet. On that comment, there should be a button to "Delete Comment." Click delete comment, hit cancel, make sure it's still there. Click it again, hit OK, make sure the comment disappears. THen, check the database to also ensure it's fully gone.
  * Tested on 11/24 on localhost, no issues.

- _View comment in context_:  Any type of user will work. Go into a submission, and make a comment with a selected quote. For the new comment, a "Show Comment in Context" button will appear. Click the button, a new window will pop-up; in the new window, you can see who made the comment, the comment itself, and the abstract with the quoted text bolded; make sure the correct quoted text is bolded. Exit the new window; you should still see the same details view without anything different from before hitting it. This will also work if no text was highlighted for the comment, it just will not have any bolded text.
  * Tested on 11/24 on localhost, no issues.

- _Responding to Comments_:  Any type of user will work for this. Go into a submission without and comments, make a comment. For the new comment, a respond to comment button should appear. Click the button, then click cancel. Open the drop down that says show comments, there should not be any comments for the comment. Now, click respond to comment, don't add any text, and click OK; again, no new comment should appear for the comment. Click respond to comment, add text this time, hit OK; a new response to the comment should now appear. If you hit hide responses again, you shouldn't be able to see the comment. The response will have the comment, a delete button if you have admin privileges and who it was made by and when it was made; make sure to check privileges on the delete response button. As an admin, hit delete and then cancel, make sure it stays. Then, hit delete and OK, make sure it disappears. Add a new response for the comment with text. Go into the database. By now, there should only be the newly created response. Make sure that response is in the database and the deleted response isn't.
  * Tested on 11/24 on localhost, no issues.

- ALL TESTS WERE RUN AFTER DEPLOYING TO HEROKU FOR THE LAST TIME ON 11/24. NO ISSUES.



<a name="progressReports" />
## Progress Reports for Sub0
####11-15
- Figured out teams and stories. 
- Brought over useful code from Google project.
  * This includes search bar and reviewer drop down.
- Heavily modified the web page's style.
- Edited the view for the submission list.
- Made the front page and admin page look more like real web pages!
- Planned out the resubmission tool.
  * Began implementing as well.
- Debugged a failing test caught by Travis-CI.
- Changed seed for submission to all have classmates real umn e-mails and names.

####11-17
- Got Heroku up and working minus the seed data. 
  * Everything else seems to be working fine from what we can see without the seed data.
- Implemented the bulk of the resubmission system.
  * Bug with parent submission of resubmission not storing all correct resubmission data.
    * Doesn't break anything, so pushed it.
    * Fixed the same day.
  * Still need to work out other details.
- Continued tweaking the submission list.
- Continued improving the look of the page.
- Made it so resubmissions appear in the details view for a submission in the submission list.
- Made it so only appropriate people can flag submissions for resubmission or resubmit submissions.
- Worked on commenting and testing CSS that has been implemented throughout all iterations.
- Fixed various issues. Both with our own code and others.

####11-20
- Redeployed to Heroku with Maggie.
  * Helps with making sure our manual tests work in "real" deployment.
  * Need to manually add seed data.
    * Manually added the seed data. Started doing testing. Seems to work well.
- Tried making progress on a function for keeping track of indices for a comment system.
- Began working on making the Sponsors field data bind properly when resubmitting a submission.
  * This is complete.
- Story for resubmission should be entirely complete for this iteration.
  * Needs to be thoroughly tested and have manual tests written.
- Commenting system without embedded comments is working. 
  * Still adding extra features.
  * Currently in details view. Can be easily moved to wherever the customer wants.
- Creative testing and fixing of various CSS elements.
- Redeploying to Heroku again.
- Fixed "Account Info" bug.
- Made comments look nicer in the details.
- Implemented a prototype notification system.
- Working on making the entire status change button clickable.

####11-22
- Extra features of the commenting system should be working.
  * Need to figure out why the patch to the database isn't working.
- Added manual tests.
- Added confirmation for deleting users, made it so you can't delete yourself or make yourself not an admin.
- Started throughly commenting sublist controller for anyone who will work on this in the future.
- Declared the current resubmission process complete (up to testing).
- Made it so we can add submissions to review groups.
- Ran manual tests for resubmission.
  * Issue with something causing the submission form to not allow for a resubmission to submit.
- Started implementing warnings for if a submission is assigned to a review group that has the person that submitted the submission.
- Done adding extra features in the comment system.
  * Still cannot store comments in the database.

####11-24
- Lots of debugging for the resubmission process.
  * Found bugs from manual testing and led to many fixes. All manual tests now pass.
- Fixed it so comments can now be stored in the database.
- Did some styling across the website again. Primarily on the main page and in the submission list.
- Made it so the new submission and resubmission process works with the new status system.
  * Collaborated with Matt, Nic, and Mark on it.
- Made it so an email isn't sent to the adviser for resubmissions since they already approved submissions.
- Various helping others and little tasks that can't all possibly be remembered.
- Wrote and ran manual tests for the commenting system.
  * Found a few bugs while testing and squished them.
- Working on making it so comments and review groups carry over to a resubmission when it is made.
  * Experiencing issues with patching that we can hopefully get figured out by the time we need to deploy to Heroku.
  * Fixed. 11/24
- Styled the comment system so it has better mapping for extra functionality.
- Deployed to Heroku, practiced presentation, and tested.