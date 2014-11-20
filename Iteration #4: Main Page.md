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
* Commenting (Mitch, Jacob, Joseph) ![](http://img4.wikia.nocookie.net/__cb20130106012648/civilization/images/c/c3/13px-Red_x.svg.png)
  * Mostly in process of investigating and experimenting. 11/17
  * Comment system is working. Currently just putting it in the details view until we ask customer where they want it. Adding some extra features still. 11/20
* Resubmitting/Submission history (Joseph, Jacob) ![](http://img4.wikia.nocookie.net/__cb20130106012648/civilization/images/c/c3/13px-Red_x.svg.png)
  * Largely done with this story as of 11/17. Still have a few features to implement.
  * Done with this story. Working on a minor bug with data-binding related to Sponsors[]. 11/20
* Transferring things from Google group to Mongo group (Joseph, Jacob) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * Done transferring what we wanted from the submission list. 11/14
* Styling website (Peter) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * As of 11/17, the website is looking less like "Software Desgin made it" and more like a regular web page.
  * Styled many of the new components added during this iteration. 11/20

####Team Numeros Unos
* Separate user roles (Emma, Otto)![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * chair
  * separate tabs for different roles, checking if someone can see certain tabs
* Adviser approval (Otto, Dalton) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * Automatically send email to adviser telling them to login to see abstracts and approve them
  * Create adviser view with a button for approval (like the changing of statuses)
* Testing for currently existing Angular filters (Otto) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * Testing for older filters done. 11/20
* Continuation of testing for new Angular filters (Otto) ![](http://img4.wikia.nocookie.net/__cb20130106012648/civilization/images/c/c3/13px-Red_x.svg.png)
  * Looking into how to do newer Angular tests. 11/20
* Smaller stories ![](http://img4.wikia.nocookie.net/__cb20130106012648/civilization/images/c/c3/13px-Red_x.svg.png)
  * In progress 11/20

####Team 00111100 00110011
* Making status editable by the admin. ![](http://img4.wikia.nocookie.net/__cb20130106012648/civilization/images/c/c3/13px-Red_x.svg.png)
   * Drop-down options editable
   * Associated colors editable
   * Email template editable 
* Multiple submission list views "My Submissions", "My Reviews",... ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
* Handling users with multiple roles (Admin & reviewer, student & rev., adviser & rev.) ![](http://img4.wikia.nocookie.net/__cb20130106012648/civilization/images/c/c3/13px-Red_x.svg.png)
* Heroku (Mags) ![](http://img4.wikia.nocookie.net/__cb20130106012648/civilization/images/c/c3/13px-Red_x.svg.png)
  * Trying to get seed data on Heroku. 11/18
  * Errors on account. 11/20
* Testing (Mark, Matt) ![](http://img4.wikia.nocookie.net/__cb20130106012648/civilization/images/c/c3/13px-Red_x.svg.png)
  * Check the submission list to make sure the changes stayed. tests work. 11/18
  * Currently breaks the submissions that had that status. 11/18
  * Currently not implemented but will be soon. 11/18

Smaller Stories
==========================
* Warning when reviewers are assigned their advisees'/own submissions (for people who are reviewers and presenters/copresenters/advisers)
* Google+ log out/log in (link available) ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
  * Clean up error message when someone logs in with not UMM email
* 4 Reviewer groups ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
* 'Member' -> 'Reviewer' ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
* Heroku database
    * Get seed info up
    * Button to upload collections
* List of sponsors being editable as a admin.
* Generating room assignments for presentations.
* Exporting abstracts into booklet
* Generate numbers for T-shirt order.
* Improve/check usability of the website.
* Redoing the search bar to be more user friendly ![](http://www.home-air-purifier-expert.com/images/small-green-checkmark.gif)
* Handling multiple advisers per submission
* Pop Notifications
* Handling if a presenter submits with the wrong adviser OR if the adviser's name and/or email is spelled incorrectly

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