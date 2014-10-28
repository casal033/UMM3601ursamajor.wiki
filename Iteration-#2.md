Iteration #2
==============
[Initial Goals](#goals) <br>
[Predicted Complications](#complications) <br>
[Testing and Pair Programming](#testingAndStuff) <br>
[Progress Reports](#progressReports) 


##Group
#####720NoCode
- Matt K.
- Peter H.
- Nic R.
- Jacob O.
- Mags C.

#####Schedule
- Matt: After 4 T,TH. After 2, M,W. Weekends good.
- Peter: Anytime after 4, except Sunday.
- Jacob: After 4, most weekends.
- Joseph: pretty much any time.
- Nic: Anytime after 4, not really Monday nights.
- Mags: Free T,TH mostly. Free after 4:30 M,F. W kinda busy. Weekends mostly open.

<a name="goals" />
##Initial goals / plans:
1. __Story__: Make the submission form text editable.

2. __Story__: Get submission form "production" ready.
  * Involves making sure text doesn't run off the side for the submission list.
  * As of 10/26, we have reached this point.

- __Story__: Get the different users able to log in.

- __Story__: Have to be logged in to do stuff.
- As of 10/27, we have reached this point.

##Additional goals / hopes:
- Filter submission list based on users.
- Make this stuff only work for MORRIS Google accounts.

<a name="complications" />
##Predicted Complications:
- Being production ready for the form might not mean what our customers (Elena) wants it to mean.
- Steph has approved only having the text of the submission form being editable. (10/23)


- Filtering out non UMM/UMN Google logins.
- Not sure if we can prevent them from logging in, but we might be able to prevent them from doing things based on email.


- Figuring out how access to api stuff is restricted on a per-user basis?


#### Notes after Iteration #1 presentation
It seems as though the customer liked the interface that we have, but was extremely apprehensive regarding how the form would be updated in the future (apparently minor changes are made every 2 years or
so). Solutions to this suggested by the customer primarily included creating a control panel to effortlessly edit the form and have database models and views update automatically, or moving to using google as the primary means of data storage and handling as opposed to a database.

<a name="testingAndStuff" />
##Testing & pair programming
- Tested the submission form to make sure all data is being stored properly again after issues with different versions of Angular.

- Tested various final touches that were being made to the submission form.
- Includes testing storage after hard coding is removed in various spots. Manually testing that character limits are in place. Etc..


- Here are a few of the various examples of pair programming:
- Jacob and Matt testing/fixing the submission form.
- Nic and Mags trying to figure out having different users.
- Peter and Matt fixing some hard coding in the submission form.
- Peter Matt and Nic working on restricting web pages to those who are logged in.
- Jacob and Mags working on the submission form editor.
- Jacob and Nic working on storing the submission form's text in the database.


- Almost never had someone working completely alone without others to help or watch. Definitely had pair programming for more than 90% of the time.

##Manual Tests to Run
- To test the submission form fill in all fields/options and submit. Check the database either through WebStorm or the browser to confirm all data was stored.
⋅⋅- check the sponsors box by only touching a few of the checkboxes, make sure no nulls are stored.
- CSS and HTML are tested by visually confirming all the proper information is stored and is displayed correctly.
- Enter the routes of any and all pages that shouldn't be open to the public (submission form, admin page, submission list) you should be redirected to the home page or the login page.



<a name="progressReports" />
## Progress Reports
#### 10-23
- Created the new wiki page.
- Decided on user stories and informed customer of them.
- Met with customer and got approval to only shoot for editable form questions.
- Started removing hard coding in HTML submission form.
- Fixed issue with sources and made it non-static.
- Fixed abstracts going off the page on the submission list component.
- Fixed user getting log-in page when logged in.'

### 10-26
- Tested to make sure all data is stored properly to the database.
- Fixed issue with nulls showing up in the array of sponsors.
- Generated new routes a page for the list of submissions and an editor for the submission page.
- Generated an endpoint to store the submission form text.
- Created schema for aforementioned endpoint.
- Got data-binding working with the text areas in the front end of the subformeditor.

### 10-28
- Finished front-end for the submission form editor.
- Got the submission form editor to be able to display the current form text from the database.
- Made pages route back to the home/login page if a user is not logged in. This completes a story.
- Due to not being able to test HTML alone, went through the submission form HTML and read through making sure it is production ready (minus the changes needed for editable text). This finalizes the completion of a story.
