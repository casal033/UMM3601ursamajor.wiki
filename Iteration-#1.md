Iteration #1
==============
Initial Plans and Goals [Initial goals / plans][] <br>
[Predicted Complications](#PredictedComp)


##Group
#####360NoCode
- Joseph T.
- Peter H.
- Nic R.
- Jacob O.
- Mitch F.

##Schedule
- Mitch: Weekends, late.
- Peter: Anytime after 4, except Sunday.
- Jacob: After 4, most weekends.
- Joseph: pretty much any time.
- Nic: Anytime after 4, not really Monday nights.

<a name="InitialPlans"></a>
##Initial goals / plans:
- Set up project / environment and make placeholder site.
-- As of 10/8, got it all set up and began work.
- __Story__: Logging in with Google account.
-- As of 10/10, we were able to log in via Google.
- __Story__: Create submission (form).
-- As of 10/14, the submission form is complete with both HTML and Angular. They have been tested along the way.
- __Story__?: Store information from / for submission.
-- As of 10/14, it seems to be working. Further testing is required.

##Additional goals / hopes:
- Prototype a submission list to display relevant submissions. Currently only ones that the person is presenter/copresenter of.
-- As of 10/10, we have the component, still need to make it only show relevant.
- Time permitting, we would like them to only be able to submit if they are logged in with a Morris account or at the very least a Google account.
- Make it look as it might for later on in the project.
-- Currently, form looks pretty similar to familiar ones. Web pages are certainly not final yet.

<a name="PredictedComp"></a>
##Predicted Complications:
- Balance between database and Google drive for storage.
-- For this iteration, we decided to focus on just having form data stored in a database. No Google Drive integration.
- Filtering out non UMM/UMN Google logins.
-- Not sure if we can prevent them from logging in, but we might be able to prevent them from doing things based on email.
-- Not entirely focused on this for the iteration. Just focusing on having it work for Google logins.
- Figuring out how access to api stuff is restricted on a per-user basis?
-- Until we figure this out, it seems as though we will be unable to make use of the database.
- Validating that actual emails are entered instead of just strings.
