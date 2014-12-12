[Meeting Times](#meeting) <br>
[Our Stories](#stories) <br>
[Progress Reports](#completed) <br>
[Pair Programming](#teamwork) <br>
[Communications with Customer](#customer) <br>
[Testing](#testing) <br>
[Our Initial Estimations](#estimating) <br>
[Presentation Plans](#presentation)

<a name="meeting" />
Meeting Times
====================
- Tuesday (12/2/14): lab time (Hongya, Emma, Dalton, Otto), 3-5 (Hongya, Dalton, Emma)
- Wednesday (12/3/14): 2-4 (Dalton, Emma, Otto, Hongya coming at 3)
- Thursday (12/4/14): lab time (Hongya, Emma, Dalton, Otto), 12:30-2 (Emma, Hongya, Dalton)
- Friday (12/5/14): lab time (Emma, Dalton, Otto, Hongya)
- Saturday (12/6/14): 11:30-2 (Dalton, Emma, Otto)
- Sunday (12/7/14):
- Monday (12/8/14): lab time (Otto, Emma, Dalton), 2-3 (Dalton, Emma)
- Tuesday (12/9/14): lab time (Otto, Hongya, Emma, Dalton), 3-4:40 (Emma, Dalton)
- Wednesday (12/10/14): 2-4 (Dalton, Emma)

<a name="stories" />
Numeros Unos stories
====================
* ~~check in submission form should be umn.edu instead of morris.umn.edu - 1.5 jbs~~ Emma && Hongya (12/2/14)
* ~~warning if there isn't a morris email but let person continue - 1.5 jbs~~ Emma && Hongya (12/2/14)
* ~~warning for presenter to submit email or else the adviser won't get a notification to approve the submission - 1 jbs~~ Otto && Dalton (12/2/14)
* ~~reject button in addition to approve button for adviser approval - 1 jbs~~ Emma && Hongya (12/2/14)
* ~~finish functionality of rejectSubmission button~~ Dalton, Emma, Otto, and Hongya (12/3/14)
  * ~~add withdrawn status~~ - 3 jbs Dalton, Otto, Emma (not actually 3 jbs, more like 1.5)
* ~~edit functionality of approve submission~~
  * ~~change rejection from true to false and change accepted from false to true - 1 jb~~ Dalton, Emma, Otto, and Hongya (12/3/14)
* ~~adding a space for 2 additional advisers - 5 jbs~~ Dalton and Emma (12/3/14)
  * ~~add in adviser spaces for subform editor~~ Otto and Emma (12/4/14)
* ~~finish t-shirt stuff, Mitch is planning on helping us during Thursday's lab, but still needs more pondering and time; can't figure out routing issue/what's going on - 5-7 jbs~~ Dalton, Otto (12/9/14)
  *  ~~get rid of t-shirt info in subform editor and schemas (subform and submission) - 1 jb~~ Emma (12/4/14)

<a name="completed" />
Done so Far
===========

###December 2, Lab Time
* warning for presenter to submit email or else the adviser won't get a notification to approve the submission, did some research on automatically sending emails - Otto and Dalton
* warning if there isn't a morris email bu
  * ~~add t-shirt size info back into submission form~~ Emma (12/8/14)t let person continue - Hongya and Emma
* check in submission form should be umn.edu instead of morris.umn.edu - Hongya and Emma
* visited with customer (see above section on communications with customer) - Emma, Dalton, Hongya
* reject button in addition to approve button for adviser approval - Emma and Hongya
* began adding functionality to the rejectSubmission button (mainly so far only sending of emails) - Emma and Hongya

###December 2, 3-5
* continued playing with getting the t-shirt sizes to update, still needs more playing to work - Emma, Dalton, Hongya

###December 3, 2-4
* added status (withdrawn) which is activated when someone rejects a submission (or if a presenter pulls out). It's gray color scheme.
* finished the rejectSubmission button with full functionality for a adviser/admin to reject a submission
* added two more advisers spaces in the subform, submissions / seed, schemas, sublist, and fixed filters and other functions in sublist.controller.js
  * ~~add t-shirt size info back into submission form~~ Emma (12/8/14)

###December 4, Lab Time
* Added manual tests for everything implemented up to this point (Dalton and Hongya)
* Added a space for coadvisers in the subform editor (Otto and Emma)
* Commented out t-shirt information in the subform editor (Otto and Emma)
* Fixed piece in sublist controller so that when someone rejects and accepts with the button, it will automatically update the comment, instead of keeping it the same (Otto and Emma)
* Wrote a manual test for the coadvisers in the subform editor (Emma)
* Started writing some automated unit tests, YAY! (Dalton and Hongya)
* Took t-shirt out of submission schema (Emma)

###December 4, 1-2
* Worked on adding a search for feature presentations (Emma, Dalton, Hongya)
* Added function that will show on the details page whether a submission is interested in being a feature presentation or not (Emma, Dalton, Hongya)

###December 5, Lab Time
* Worked a little more on a test before realizing the test was more elaborate than we thought (we eventually thought it wasn't worth our time) (Otto, Emma)
* Worked on end-to-end testing, mainly research (Dalton)

###December 6, 11:45-2:00
* Added a place for assigning rooms, including a text area and a button (Emma, Dalton, Otto)

###December 7, 6:30-7:10
* Fixed some little bugs, such as testing that primary adviser's email must be morris, making sure an email is only sent to adviser on resubmission if an adviser changes, and finishing up implementing roomAssignments to the entire site (Emma)

###December 8, Lab Time
* Added reviewer as a role that can see some of the filters on the submission list. Also wrote some manual tests and looked at e2e testing again. (Dalton and Otto)
* Added an abstract book page (Emma)

###December 8, 2-3
* Added a test for abstract book, went through and added filter so that only accepted submissions show in abstract book (Dalton, Emma)

###December 9, Lab Time
* Got t-shirt stuff to finally work in account info (Dalton, Otto)
* Changed Maggie to just user (Emma)
* Got an abstractbook test to work (Dalton, Emma)
* Added tests for filters on sublist (Otto, Hongya)

###December 9, 3-4:40
* Last minor bug fixes in project before running the presentation today (Emma and Dalton)

<a name="teamwork" />
Specific Instances of Pair Programming
=============================
* Otto and Dalton made warning for presenter sending emails, researched login issue, started working on t-shirt change in form (12/2/14)
* Emma and Hongya worked on making an adviser rejection button, and began putting in functionality for the function. Decided that it would be necessary to make some type of status (possibly doesn't have to be a status as long as it would look like a status change or would be very obvious that the submission was rejected) (12/2/14)
* Dalton, Hongya, and Emma worked on playing with t-shirt functions; kept getting a 404 error, and agreed that perhaps Mitch might be able to give us some insight into what we're missing in the function (12/2/14)
* Dalton, Emma, Otto, Hongya worked on finishing the rejectSubmission button and added the withdrawn status (12/3/14)
* Dalton and Emma worked on adding two more adviser spots in the subform and then correspondingly edited it to take them in on sublist (12/3/14)
* Hongya and Dalton updated the manual testing on the wiki and then started writing automated unit tests (12/4/14)
* Otto and Emma worked on finishing up the reject button bugs and the coadviser bugs (12/4/14)
* Hongya, Dalton, Emma worked on making the feature presentation filter and showing the feature presentation on the details view (12/4/14)
* Otto and Emma worked on a test that we eventually gave up :( (12/5/14)
* Otto, Emma, Dalton worked on adding the place for room assignments (12/6/14)
* Dalton, Otto worked on writing manual tests (12/8/14)
* Dalton, Emma worked on adding a test and filter for abstract book (12/8/14)
* Hongya and Otto worked on adding automated tests for the sublist filters (12/9/14)
* Dalton and Emma worked on editing an abstractbook test so that it passes (12/9/14)

<a name="customer" />
Communications with Customer
============================
* Dalton, Hongya, and Emma went to Elena's office today to discuss questions (12/2/14)
  * Notices for advisers before they finalize approving or rejecting submissions
  * What should happen when an adviser rejects a submission
    * Notice explaining what the adviser is rejecting
    * An email should be sent to the admin/chairs explaining that there was a submission that was rejected
    * Question asking if they would like to send an email to presenters/copresenters as well to explain that the submission was rejected
    * Some sort of indicator that the submission was rejected on the page
    * The option to choose to approve instead (in case adviser changes mind or it was an accident)
  * Auto-send should be necessary when a presenter submits a presentation
  * Prioritizing of other baby stories for when we finish main stories (now typed in priority order on the main iteration page)
* Dalton, Otto, Emma emailed Elena and Stephanie with a question (12/3/14)
  * Asked if any adviser should be able to approve a submission or what dealing with that should be.
  * Answered that only the first adviser listed (primary adviser) should be able to approve/reject submissions

<a name="testing" />
Manual Testing
==============
* To test that the check in the submission form is for umn.edu, go to the homepage, login, and create a submission. Attempt to create submission with non umn.edu emails or without valid emails, will not let you submit the submission. Now try with all the emails as umn.edu and it will work. (12/2/14)
* This test is very similar to the above, just enter an email that has umn.edu, but not the morris part and the warning will pop up. The email will pop up and the submission will still be sent, but the person with the non-morris email will not be able login to URSA-Major. (12/3/14)
* To test the reject button, login as an admin. This will allow you to change the status of any given submission to the status "Awaiting Adviser Approval" then click on the submission and hit the reject button a window will pop-up, hitting ok will reject the submission and open a window to send an email to the admin. Currently it is sent to the admin@admin.com which will need to be changed to from being hard-coded to a dynamic variable. Now the status will be withdrawn. Hitting the approve button once the submission has been rejected will still change the status to "Reviewing in Process." One thing that we noticed upon testing this was that hitting approve once a submission had been withdrawn or rejected, will not change the comment for the status. This actually is not bug, as the comment on the status should be something that is changed manually. (12/4/14)
* To test that two additional advisers have been added in relevant places: first start by creating a submission with more than one adviser, next when you submit the email to the advisers all the entered emails of the advisers will be sent the email letting them know that they need to approve a submission. Next go to the submission list and check to see if multiple advisers are listed. Upon Elena's request, the primary adviser should be the one who approves the submission. To test this login as the different advisers and attempt to approve the submission, you will not be able to with non-primary adviser accounts. A further place that this change is reflected is in the subform editor. To test the change login as an admin and go to the subform editor and view the additon of other adviser fields to the editor. (12/4/14)
* To test that the subform editor contains coadviser spots, login as the admin. Then go to the admin page, and click on Edit the Submission Form. If you scroll down to see the adviser section, you will see that there are spots to edit the titles of the admin areas. If you edit, and click submit, then navigate back to the submission form, you can scroll down to see that the changes were saved. (12/4/14)
* To test the room assignment editor sign-in as an admin or chair. Then go to the submission list and click on the details button of a submission, the room assignment editor is at the bottom. Change the current room or add a room assignment if it is blank, click submit, then to check that it updated refresh the page and it should be the input that you entered. Another test would be to get rid of the entered room and leave a blank space and submit, then reload the page. The value should stay as the previous entry, as we decided that you shouldn't be able to enter an empty room assignment. When a submission is created though, it has an empty room assignment. (12/8/14)
* To test the filter drop-downs that relate to resubmissions sign as any non-presenter/advisor role and make your way to the submission list. You should see drop-downs on the left side below the search bar. Before going here make sure that there are several submissions that are flagged for resubmission and that have differing responses on whether or not they would like to be considered for the feature presentation. Then choose an option from one drop-down at a time and make sure that the submissions that appear have the correct requirements for being shown by this filter. Make sure that multiple filters at once work as well. Try signing in as reviewer to make sure that the Filter by review group drop-down is not shown. (12/10/14)

<a name="estimating" />
Estimates
=========
This iteration, we've decided to estimate the size of stories on a jelly bean scale of 1-10, 10 being the biggest and 1 being the smallest.
* The first story is figuring out auto-send emails to adviser upon submission of an abstract. We decided this was probably around 4 jbs, since no one as really looked into this and we're not quite sure how to implement this.
* The next story is making a reject submission button. We figured that this was probably around 1 jb (possibly less) simply because making buttons aren't difficult at all.
* After making the "physical" button, we then have to give it functionality. This, after asking what the customer wants the button to include, Hongya and Emma decided this might be around 2-3 jbs. However, after beginning, this might be cranked up to more of a 4 jbs because it involves traversing through user list, checking for chairs, filtering, and potentially making some sort of status.
* And to go with this, there's also the making of a new status that would be adviser rejection. This could potentially be a not real status, but we're not sure. This is probably about a 2 jb thing.
* Next, we have to write a check that emails can be umn.edu, not morris.umn.edu. We decided this story would be about 1.5 jbs, which I think became more like 3 jbs when you add in the warning when someone submits a university of Minnesota email instead of just a Morris email (but lets them continue).
* Adding in a warning for submitter of submission so that they know to send the email to adviser (at least until we get automatic sending) was initially viewed as 1 jb. This proved accurate, as Otto, Dalton, and Emma finished it on the first day.
* One of the last, and most difficult stories is implementing t-shirt sizes and making them editable based on stuff on account information page. We think this story could be aroudn 5-7 jbs. If it isn't fully implemented by end of the iteration, we will put it back into the main submission form.
* Another story to estimate was the adding of 2 additional advisers, for a total of 3. Although this isn't too difficult, advisers are implemented in a lot of places, and so it would be a lot of refactoring to correctly make 3 advisers. Therefore, we have decided this is about 5 jbs worth.
* And the last story we have an estimate for is when someone logs in with a non-morris email, the program logs them in, but still gives them an error page. This makes it unable for them to log out without closing the browser or holding down the back button to find another link to go to. We're currently unsure how many jbs to designate to this story, but in theory maybe the ending result would be a button to log them out on the error page so that they can log back in correctly.

<a name="presentation" />
Things to Show Off at Presentation
==================================
* signed in as User
  * 2 more co adviser spots
  * submit a submission, with incorrect emails
    * primary adviser and primary presenter must be morris
    * co advisers and presenters can be just umn
  * notice telling user to send the email that will be generated
  * recognizes co advisers on sublist
* signed in as Adviser
  * reject submission button sends email to admin, but only to presenter upon asking
  * rejecting changes status to Withdrawn automatically
  * only primary adviser can reject/approve submissions
* signed in as Admin
  * abstract book
  * room assignment editing in sublist (really just keeps track of assigned room)
  * search capabilities on sublist page
  * edit multiple adviser titles in subform editor