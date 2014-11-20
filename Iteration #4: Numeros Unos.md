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
  * Warning when reviewers are assigned their advisee's/own submissions (for reviewers who are also presenters/copresenters/advisers)
  * ~~Google+ log out/log in (link available)~~
    * Clean up error message when someone who isn't morris logs in (perhaps make this a redirect/link back 
    to login page instead of just an error message)
  * ~~4 Reviewer groups~~
  * ~~'Member' -> 'Reviewer'~~
  * Heroku database
      * Button to upload submissions
  * Improve/check usability of the website
  * List of sponsors being editable as a admin
  * ~~Automatically sending emails to co-presenters for feedback.~~
  * Generating room assignments for presentations
  * ~~Redoing the search bar to be more user friendly~~
  * Multiple advisers per submission
  * Generating abstract book
  * Generating numbers of a t-shirt order
  * ~~Handling if presenter submits with incorrect adviser/spelled wrong~~

### Done so Far
* Finished with all the filter testing that we're going to be doing for now, although we know that Joe is doing some more for filters he wrote (11/14/14) - Dalton, Otto, Hongya
* Made it so that for each submission, you can only see what part you play if you play it.... doesn't show that you're not an admin if you're not an admin (11/15/14) - Emma
* Got rid of all member references, made sure all user references do indeed mean user (11/15/14) - Emma
* Added a chair role completely! (11/15/14) - Emma 
* Added an account information page which displays who is logged in, what email account is being used, and what role they have, working on adding a space for t-shirt size (11/15/14) - Emma
* Added an email to be generated to advisers upon submission sending, generated alert telling submitter to send email (11/17/14) - Emma and Dalton
* Added button for adviser approval and an email notification for the presenter of the submission that has been approved (11/18/14) - Otto, Emma, and Dalton
* Handling that emails submitted are morris (11/20/14)- Emma

### Notes and Resources

### Potential Complications/Difficulties

### Out of Scope

### Questions
* Emailing (subject specifically)
* Ask about angular filters and what to test

### Testing
* Emma wrote a function that checks that presenters and copresenters' emails are all Morris emails. In order to check this manually, all the user needs to do is put emails in (must include an @ sign), and then check. The user can check presenters and both copresenters, but must note that to check copresenters, the presenter email does need to be filled in. The function works correctly when copresenters emails are empty or filled in. Nothing broke this function.