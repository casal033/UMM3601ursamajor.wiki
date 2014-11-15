### Stories for this Iteration (only Numeros Unos)

- __User Roles__
  * Roles are: reviewer, presenter, admin, co-chair, adviser (with these exact names, user means anyone)
  * ~~Add co-chair role and solidify the privileges the co-chairs have~~
  * ~~Tabs on submission list for separate roles~~
    * Have checks seeing if someone's name appears on any presenter, copresenter, or adviser spots to see if people can see specific submissions and which tab to put them in

- __Adviser approval__
  * Automatically send email to adviser telling them to login to see abstracts and approve them
  * Create adviser view with a button for approval (like the changing of statuses)

- ~~__Testing for current angular filters__~~

- __Baby stories__
  * Warning when reviewers are assigned their advisee's submissions
  * Google+ log out/log in (link available)
    * Clean up error message when someone who isn't morris logs in
  * ~~4 Reviewer groups~~
  * ~~'Member' -> 'Reviewer'~~
  * Heroku database
      * Button to upload submissions
  * Improve/check usability of the website.
  * List of sponsors being editable as a admin.
  * Automatically sending emails to co-presenters* for feedback. 
  * Automatically sending emails (Currently brings up email template, not automatically sending)
  * Generating room assignments for presentations.
  * Generating an email to adviser when an abstract is submitted with a link to the approval page.

### Done so Far
* Finished with all the filter testing that we're going to be doing for now, although we know that Joe is doing some more for filters he wrote (11/14/14) - Dalton, Otto, Hongya
* Made it so that for each submission, you can only see what part you play if you play it.... doesn't show that you're not an admin if you're not an admin (11/15/14) - Emma
* Got rid of all member references, made sure all user references do indeed mean user (11/15/14) - Emma
* Added a co-chair role completely! (11/15/14) - Emma

### Notes and Resources

### Potential Complications/Difficulties
* We don't all know the codebase very well, so it'll be interesting for us to implement a bar on the subList page to show if someone has multiple roles
* Having to go through file by file looking for when we use incorrect user role naming so that we can edit them, sort of intense refactoring happening there

### Out of Scope