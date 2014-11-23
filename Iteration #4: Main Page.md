Welcome to the UMM3601ursamajor wiki!

* Heroku - Maggie
* Travis - Maggie
* Google Developers - Mitch

Each group has its own wiki page for communication within teams.

Groups for Iteration 4
======================
* Team Sub0 - Joe, Jacob, Mitch, Savannah, & Peter

* Team Numeros Unos - Otto, Dalton, Emma, & Hongya

* Team 10 - Matt, Nic, Mark, Maggie, & Brandon

Stories for this Iteration
==========================
####Team Sub0
* See wiki for greater detail on all.
* Commenting (Mitch, Jacob, Joseph) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * Mostly in process of investigating and experimenting. 11/17
  * Comment system is working. Currently just putting it in the details view until we ask customer where they want it. Adding some extra features still. 11/20
  * Commenting System is completely done and storing in the database as expected. It also has the "extra features" done. -11/23

* Resubmitting/Submission history (Joseph, Jacob) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * Largely done with this story as of 11/17. Still have a few features to implement.
  * Working on a minor bug with data-binding related to Sponsors[]. 11/20 ![](http://ll-media.tmz.com/2007/01/06/question_mark-1.gif)
  * "Completely done." Needs to be tested thoroughly. Also, need to ensure it works well with the rest of the system.
  * Found some bugs while testing but squashed them, has now been tested again and is working swell! 11/23
  * We have manual tests written for this process. 11/23

* Transferring things from Google group to Mongo group (Joseph, Jacob) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * Done transferring what we wanted from the submission list. 11/14

* Styling website (Peter) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * As of 11/17, the website is looking less like "Software Desgin made it" and more like a regular web page.
  * Styled many of the new components added during this iteration. 11/20 & 11/23

* Automated testing ![](http://img4.wikia.nocookie.net/__cb20130106012648/civilization/images/c/c3/13px-Red_x.svg.png)
  * It's too ridiculous!

* Ability to assign a submission to a review group. (Joseph, SF) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * 11/22

####Team Numeros Unos
* Separate user roles (Emma, Otto)![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * chair![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * separate tabs for different roles, checking if someone can see certain tabs![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
* Adviser approval (Otto, Dalton) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * Automatically send email to adviser telling them to login to see abstracts and approve them![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * Create adviser view with a button for approval (like the changing of statuses)![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
* Testing for currently existing Angular filters (Otto) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * Testing for older filters done. 11/20![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
* Continuation of testing for new Angular filters (Otto) ![](http://img4.wikia.nocookie.net/__cb20130106012648/civilization/images/c/c3/13px-Red_x.svg.png)
  * Looking into how to do newer Angular tests. 11/20
* Smaller stories ![](http://img4.wikia.nocookie.net/__cb20130106012648/civilization/images/c/c3/13px-Red_x.svg.png)
  * In progress 11/20

####Team 00111100 00110011
* Making status editable by the admin. (Mags) ![] (http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
   * Drop-down options editable 
   * Associated colors editable 
   * Email template editable 
   * Not able to add statuses yet. ![](http://ll-media.tmz.com/2007/01/06/question_mark-1.gif)
* Multiple submission list views "My Submissions", "My Reviews",... ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
* Handling user with multiple roles (Admin & reviewer, student & rev., adviser & rev.) ![](http://img4.wikia.nocookie.net/__cb20130106012648/civilization/images/c/c3/13px-Red_x.svg.png)
* Heroku (Mags) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * Trying to get seed data on Heroku. 
* Testing (Mark, Matt) ![](http://img4.wikia.nocookie.net/__cb20130106012648/civilization/images/c/c3/13px-Red_x.svg.png)
  * Check the submission list to make sure the changes stayed. tests work. 11/18
  * Currently breaks the submissions that had that status. 11/18
  * Currently not implemented but will be soon. 11/18

Smaller Stories
==========================
* Warnings (Joseph, SF) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * Warning when trying to change reviewer to a review group where they are either a presenter, copresenter, or advisor of any of the submissions assigned to that review group.
  * Warning when trying to change review group for a submission where there is a reviewer in that review group who is either a presenter, copresenter, or advisor for that submission.
* Sending emails to co-presenters* when submission status is changed ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
* Google+ log out/log in (link available) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * Clean up error message when someone logs in with not UMM email
* 4 Reviewer groups ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
* 'Member' -> 'Reviewer' ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
* Heroku database
    * Get seed info up ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
    * Button to upload collections
      * Currently will push whatever seed data we have onto Heroku and will delete whatever was on Heroku previously.
* List of sponsors being editable as a admin.
* Generating room assignments for presentations.
* Exporting abstracts into booklet
  * Began making pieces of this, but haven't solidified what we want that to look like
* Generate numbers for T-shirt order
  * Put t-shirt information on account information as an editable field
    * In progress, needs a little more fixing
* Improve/check usability of the website.
* Redoing the search bar to be more user friendly ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
* Handling multiple advisers per submission
  * waiting on
* Notifications within website about what needs attention 
  * (Ex: When a adviser needs to approve a submission, have some notification that points to where they need to go to do so.)
  * Notification showing how many unapproved submissions user has. (SF) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
* Handling if a presenter submits with the non morris emails (currently not touching advisers) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
* Make status changing area clickable versus small button. (SF) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)

Notes for Emailing Customers
===================================


Notes for inter-group communication
===================================

Emma is mentioning:
Earlier there was a failing travis test, and I went through and found which test it was. I'm unsure why it's failing since it was autogenerated and it hasn't ever failed up until now. Currently I've commented it out, but it'll be something for someone to look into.
  * This has been fixed. 11/15. JPO

Jacob is mentioning:
All groups should shoot for having their stories ready for final deployment by afternoon next Monday (11/24). That way, we can deploy the application all at once to Heroku, manually test it like never before (even though plenty of testing should be done before this point!), and prepare/practice a presentation. All this stuff takes time and should be accounted for appropriately. If anyone foresees delays, they should inform everyone else as soon as possible.

Emma is mentioning:
Maybe we should make more logic that will not show tabs if the user only has one role

Mags: Talked with Elena,
* Ask if an adviser should be able to un-approve a submission
* Elena said no. If a adviser wants to un-approve the admin should be able to delete the submission and it's then the presenter's job to resubmit.
* However what if a presenter submits with the wrong adviser OR if the adviser's name or email is spelled incorrectly.

Emma talked with Elena:
Elena said that chairs:
*  shouldn't be able to change the admin or make someone a chair. 
*  don't need access to "housekeeping" stuff: printing the program, keeping track of T-shirt sizes, etc. 
*  do have access to the rooms list, though. 

##Testing / Manual Tests to Run
- We write these as if they were instructions for future users to have reference for how we tested. We performed the relevant tests whenever a feature was modified/added and deemed ready for testing. In this way, all the tests below were likely performed multiple times. Absent of a specific date stating when it was tested does NOT mean it wasn't tested. 
- These tests were written for iteration 2 for the Mongo team. They should still be relevant and ran frequently. Might need some updating in places. ALL TEAMS SHOULD BE TESTING THESE! (As well as writing new manual tests relevant to their own new stories.)

- To test the submission form storing data in the database, fill in ALL fields/options and submit. Check the database either through WebStorm or the browser to confirm all data was stored. Be very sure to verify each field in the schema is present and has appropriate value
 * Currently works in that it creates the submission and stores all relevent things in the database. It should be noted that the presenters account is the one it is visable on. You can create a submission that is not listed under your email address and so is not visable.
- To test editing of submission form text being stored to the database, make recognizable changes in ALL of the text areas. Hit the submit changes button. Verify the changes were made in either the browser or mongo plugin.
- CSS and HTML are tested by visually confirming all the proper information is stored and is displayed correctly. Changes are made one at a time when implemented to verify they work as expected. THis is easily done with grunt serve updating the page instantly when saved. If they don't work as expected, we verify our code and knowledge of how it should work is correct.
  * This seems to work with all html edits that were made.
- To manually test not being able to access pages while not logged in, enter the routes of any and all pages that shouldn't be open to the public (submission form, admin page, submission list page, submission form editor), you should be redirected to the home page or the login page. If not, document the issue and make sure everyone is aware.
  
- To test the data-binding for the submission form and the submission form editor manually (or future forms), put the variable being data-bound to temporarily in the HTML. Proceed to change the variable where that variable is modified (on the page, not in the code!) while watching to check that the variable displays the appropriate changes. Be sure to remove the testing variable upon completion! Do this with each and every data-bound field/variable.
- To test that only the admin account can see the admin pages, log into a non-admin and try to access them by typing the page into the browser manually, they should re-direct you away. Then, sign in as the admin, should be able to get to the pages via links or typing into the browser. Also, try to access while not logged in at all, shouldn't be able to.
Also, make sure only the admin accounts can edit the items in the submission list with the new status change features.
 * It should be noted that the chair has admin privs.
- To test confirmation for submitting to the database on submission form or submission form editor, prepare either for submitting like usual, then hit submit; a confirmation window should appear. Try hitting cancel, you will go back to submission page and the database should not have vhanged yet; verify this through the browser or mongo plug-in. Also, hit submit and then confirm; verify that the page re-directs and the database IS changed.
- To test changing the approvals and statuses of submissions, sign into an admin account and make sure an edit and delete button appear. Change the status to a different status, hit cancel; no changes go through. Change status again, hit submit; change goes through and new color appears. If status is "Awaiting Adviser Approval", then approval should be false (No). If status is any of the other three, then approval should be true (Yes). Make sure changes between any statuses results in the appropriate approval changes. Try the delete button; make sure the submission is no longer in the submission list.
 * All admin functions seem to work. 
- To test that a presenter can only submit with Morris emails, sing into any account and begin to generate a submission. Feel free to enter any emails (although must be real emails with an @ sign) into the presenter and copresenter email slots. Upon pressing submit, an alert will show up if any emails weren't Morris emails. If all were valid Morris emails, the submission will submit. Nothing broke this function.
 * Currently this only affects the submiters the advisor email can be a non morris email.