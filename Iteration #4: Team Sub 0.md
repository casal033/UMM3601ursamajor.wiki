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



<a name="goals" />
##Initial Goals / Plans / Stories

### Stories for this Iteration (only Team Sub 0)

- __Story__: Implement the commenting system for submissions.
  * Estimate:  N/A
  * Team Sub0 is working on it.

- __Story__:  Create a system so users can resubmit submissions, resubmissions have to be approved, and keep track of old submissions ("Linked List of submissions").
  * Estimate:  N/A
  * Team Sub0 is working on it.
  * Bulk of it is done as of 11/16. Still need to "work out the details."

- __Story__:  Transfer submission list and other pieces from the Google Group's code.
  * Estimate:  2 units
  * Jacob and Joe (Team Sub0)
  * Completed as of 11/14.

- __Total Weights of Stories for Sub0__: Not relevant for this iteration.


###Additional Goals / Baby Stories:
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


### Notes and Resources


### Out of Scope



<a name="complications" />
##Predicted Complications
- Obviously, there is potential for version control issues.
  * If there are issues, it is better to share them and work them out than try to figure it out yourself to avoid upsetting people.
- Testing things other than filters.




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



<a name="testing" />
##Testing / Manual Tests to Run
- Maggie has the Travis-CI account set up.
- Emma has figured out how to make automated tests for filters.
- It would be nice to figure out other automated tests to run.
  * Testing the DBs shouldn't be too difficult. See previous Yeo lab for an example.

- __Manual Tests__:
- Manual tests are written so that testers can perform them in a step-wise manner. They are given a procedure to follow and expected results. If the expected results are not the actual results, a test has then failed and should be marked as such on a wiki. Ideally, all manual tests will be run whenever significant changes are made. At the very least, tests should be run if anything the test "touches" has been changed. When possible, should be tested on Heroku for full thoroughness.

- To be updated by taking from previous wikis. May want to move this to the main wiki for the iteration.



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

####11-17
- Implemented the bulk of the resubmission system.
  * Bug with parent submission of resubmission not storing all correct resubmission data.
    * Doesn't break anything, so pushed it.
    * Fixed the same day.
  * Still need to work out other details.
- Continued tweaking the submission list.
- Continued improving the look of the page.
- Made it so only appropriate people can flag submissions for resubmission or resubmit submissions.
- Worked on commenting for and testing CSS that has been implemented throughout all iterations.
