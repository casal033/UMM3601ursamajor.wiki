### Upcoming meetings
* Monday afternoon (2-4:30)
* Tuesday afternoon (2-5)
* Wednesday afternoon (11:45-4)
* Possibly Friday afternoon
* Sunday afternoon (12-5)

### Stories for this Iteration (only Numeros Unos)

- __User Roles__
  * Roles are: reviewer, presenter, admin, chair, adviser
  * ~~Add chair role and solidify the privileges the chairs have~~
  * ~~Tabs on submission list for separate roles~~
    * ~~Have checks seeing if someone's name appears on any presenter, copresenter, or adviser spots to see if people can see specific submissions and which tab to put them in~~

- __Adviser approval__
  * ~~Automatically generate email to adviser telling them to login to see abstracts and approve them~~
  * ~~Create adviser view with a button for approval (like the changing of statuses)~~

- ~~__Testing for current angular filters__~~

- __Continuation of Testing for angular filters__

- __Baby stories__

  * ~~Handling if presenter submits with non morris emails~~
  * ~~Google+ log out/log in (link available)~~
    * Clean up error message when someone who isn't morris logs in (perhaps make this a redirect/link back 
    to login page instead of just an error message)
  * ~~Redoing the search bar to be more user friendly~~
  * ~~4 Reviewer groups~~
  * ~~'Member' -> 'Reviewer'~~
  * ~~Automatically sending emails to co-presenters for feedback.~~
  * ~~Heroku database~~
      * Button to upload submissions
        * Is this necessary?
  * ~~Make edit status a whole button instead of little thing on side~~
  * Improve/check usability of the website
  * List of sponsors being editable as a admin
  * Generating room assignments for presentations
  * Multiple advisers per submission
  * Generating abstract book
  * Generating numbers of a t-shirt order
  * Warning when reviewers are assigned their advisee's/own submissions (for reviewers who are also presenters/copresenters/advisers)

### Done so Far
* Finished with all the filter testing that we're going to be doing for now, although we know that Joe is doing some more for filters he wrote (11/14/14) - Dalton, Otto, Hongya
* Made it so that for each submission, you can only see what part you play if you play it.... doesn't show that you're not an admin if you're not an admin (11/15/14) - Emma
* Got rid of all member references, made sure all user references do indeed mean user (11/15/14) - Emma
* Added a chair role completely! (11/15/14) - Emma 
* Added an account information page which displays who is logged in, what email account is being used, and what role they have, working on adding a space for t-shirt size (11/15/14) - Emma
* Added an email to be generated to advisers upon submission sending, generated alert telling submitter to send email (11/17/14) - Emma and Dalton
* Added button for adviser approval and an email notification for the presenter of the submission that has been approved (11/18/14) - Otto, Emma, and Dalton
* Handling that emails submitted are morris (11/20/14) - Emma
* Started to implement a view for changing t-shirt size (11/23/14) - Emma and Dalton
* Began looking into making an abstract book page for admins and chairs (11/23/14) - Emma and Dalton
* Tried to transfer t-shirt sizes to be part of user schema and be editable on account information page, and take off of submission form; couldn't quite figure out Auth stuff, was going to ask Mitch for advice on what he did about the role change Auth functions (11/23/14) - Emma and Dalton

### Notes and Resources

### Potential Complications/Difficulties

### Out of Scope (stuff to work on for future iterations)
- T-shirt size selection in account info (started).

### Questions
* Emailing (subject specifically)
* Ask about angular filters and what to test

### Testing
- To test that a presenter can only submit with Morris emails, sign into any account and begin to generate a submission. Feel free to enter any emails (although must be real emails with an @ sign) into the presenter and copresenter email slots. Upon pressing submit, an alert will show up if any emails weren't Morris emails. If all were valid Morris emails, the submission will submit. Nothing broke this function.
- For testing the email generation for alerting advisers: go to the mainpage and click the Creat a submission button and then enter in info for submission and an email for the adviser. It needs to be a valid email format, or you will be unable to submit. 
- For testing the adviser approve button: sign into an account that can access the submission status view, click on the status, change the status and the message however you desire, then click submit and email will pop up that will include the message you entered in the submission. You don't need to change a status or the message in order to send an email. There doesn't really seem to be anything that breaks this function.