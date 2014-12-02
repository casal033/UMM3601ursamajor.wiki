Meeting Times
====================
-Tuesday: 3-5
-Wednesday:

Numeros Unos stories
====================
* auto-send to adviser upon submission - 4 jbs?
* ~~reject button in addition to approve button for adviser approval - 2 jbs~~ Emma && Hongya (12/2/14)
* have to finish function that pressing reject button will do - 2 jbs
  * put in chairs emails to sendGmails
  * put in changing of status (or status-like thing)
* ~~check in submission form should be umn.edu instead of morris.umn.edu - 1.5 jbs~~ Emma && Hongya (12/2/14)
* ~~warning if there isn't a morris email but let person continue - 1.5 jbs~~ Emma && Hongya (12/2/14)
* ~~warning for presenter to submit email or else the adviser won't get a notification to approve the submission - 1 jbs~~ Otto && Dalton (12/2/14)
* t-shirt sizes (if not implemented by end, put back into submission form) - 5-7 jbs
* Fix error with logging in (unable to logout with non-morris email) - ? jbs

Pairings
=================
* Otto and Dalton made warning for presenter sending emails, researched login issue, started working on t-shirt change in form.
* Emma and Hongya

NOTICE: I've gone through and edited the wiki more formally, ready for us to do the best job at communication, preparation, and tracking this iteration as possible! Please do not completely get rid of sections or pieces, but feel free to edit and add!

Meeting Times
====================
- Tuesday: lab time, 3-5
- Wednesday: 2-4
- Thursday: lab time
- Friday: lab time

Numeros Unos stories
====================
* auto-send to adviser upon submission - 4 jbs?
* ~~reject button in addition to approve button for adviser approval - 1 jbs~~ Emma && Hongya (12/2/14)
* have to finish function that pressing reject button will do - 2 jbs
  * put in chairs emails to sendGmails
  * put in changing of status (or status-like thing)
* ~~check in submission form should be umn.edu instead of morris.umn.edu - 1.5 jbs~~ Emma && Hongya (12/2/14)
* ~~warning if there isn't a morris email but let person continue - 1.5 jbs~~ Emma && Hongya (12/2/14)
* ~~warning for presenter to submit email or else the adviser won't get a notification to approve the submission - 1 jbs~~ Otto && Dalton 12/2/14
* t-shirt sizes (if not implemented by end, put back into submission form) - 5-7 jbs
* Fix error with logging in (unable to logout with non-morris email) - ? jbs

Done so Far
===========

###December 2, Lab Time
* warning for presenter to submit email or else the adviser won't get a notification to approve the submission - Otto and Dalton
* warning if there isn't a morris email but let person continue - Hongya and Emma
* check in submission form should be umn.edu instead of morris.umn.edu - Hongya and Emma
* visited with customer (see above section on communications with customer) - Emma, Dalton, Hongya
* reject button in addition to approve button for adviser approval - Emma and Hongya
* began adding functionality to the rejectSubmission button (mainly so far only sending of emails) - Emma and Hongya

What's up next?
===============
* finish functionality of rejectSubmission button
  * adding chairs' emails to the email sending
  * adding in the changing of the status (or status-like thing)
* adding a space for 2 additional advisers
* look into auto-sending of emails
* fix the error about logging out after logging in incorrectly

Instances of Pair Programming
=============================
* Otto and Dalton made warning for presenter sending emails, researched login issue, started working on t-shirt change in form (12/2/14)
* Emma and Hongya worked on making an adviser rejection button, and began putting in functionality for the function. Decided that it would be necessary to make some type of status (possibly doesn't have to be a status as long as it would look like a status change or would be very obvious that the submission was rejected) (12/2/14)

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

Testing
=======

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
* And the last story we have an estimate for is when someone logs in with a non-morris email, the program logs them in, but still gives them an error page. This makes it unable for them to log out without closing the browser or holding down the back button to find another link to go to. We're currently unsure how many jbs to designate to this story, but in theory maybe the ending result would be a button to log them out on the error page so that htey can log back in correctly.

Things to Show Off at Presentation
==================================
* notice telling presenter to send the email that is about to be generated
* new check that allows presenter to submit a submission even if someone is using a umn email (instead of morris.umn.edu), including warning the presenter that there is a non-morris but UofM email address
* reject submission button that currently sends emails to presenters (upon asking) and admins