Welcome to the UMM3601ursamajor wiki!

[To Do Before Presenting](#todo) <br>
[Initial Goals](#goals) <br>
[Completed so Far](#done) <br>
[Notes](#notes)


##Group
#####1080NoCode
- Matt K.
- Emma S.
- Nic R.
- Dalton G.
- Mags C.
- Otto M.
- Mitch F.

#####Schedule
- Matt: After 4 T,TH. After 2, M,W. Weekends good.
- Nic: Anytime after 4, not really Monday nights.
- Mags: Free T,TH mostly. Free after 4:30 M,F. W kinda busy. Weekends mostly open.
- Emma: See google calendar for more info, otherwise, afternoons until 4:30ish, Tuesday nights, weekends, mornings.
- Dalton: After 2 on M, Tu, W, F and after 4 on Thur. Work on Mon 6-8 and Tu 5-6
- Otto: After 6 any day. Weekends. 12-2 TTh. 10:30-11:45 MWF
- Mitch: Floating in the mist

<a name="goals" />
Goals for Iteration 3
=====================
* ~~Filtering of submissions for the reviewers so they see submissions they're assigned - 1 pt DONE~~
* ~~Filtering of submissions for co-presenters on the submission list view and add the co-presenter information to the displayed submission - 1 pt DONE~~
* ~~Get Travis working - 2 pt DONE~~
* ~~Get Heroku working as well - 3 pt DONE~~
* ~~Restriction to Morris only emails - 2 pt (Gives error message, still working to redirect to log in)~~
* ~~Add member roles (Admin, Presenter, Committee member, Committee co-chair, Adviser) - 2 pt~~
* ~~Separating adviser approval versus review process also adjust coloration in the sublist - 2 pt DONE~~
* ~~Notification emails for submitter's about their status change - 3 pt DONE~~
* ~~Change roles of other users as a admin - 3 pt DONE~~
* ~~Assigning reviewers to an abstract as an admin - 4 pt DONE~~
* Add commenting process for reviewing editing abstracts - 5 pt

Out of Scope
============
* List of sponsors being editable as a admin.
* Make colors editable as admin.
* Automatically sending emails to co-presenters* for feedback. 
* Automatically sending emails (Currently brings up email template, not automatically sending)
* Generating room assignments for presentations.
* Generating an email to adviser when an abstract is submitted with a link to the approval page.
* Adviser approval button/option for them to approve of a abstract.

<a name="done" />
### DONE so Far
* Restricted users to Morris only emails - Dalton (11/4)
* Added filtering of submissions by people, and re-factored and added functions isPresenter and isCoPresenter - Emma & Dalton (11/4)
* Researched commenting, looks like bootstrap may be the way to go. Needs more searching. onselelct. - Matt & Otto (11/4)
* Renamed submission status options so they made more sense and gave more detail - Dalton & Emma, Mags & Nic (11/4-11/5)
* Added emailing template sending with change of submission status - Mags & Nic (11/4)
* Notification emails for submitter's about their statuses (the email message depends on the status choice) - Nic & Matt (11/5)
* Added user assignment drop downs under admin tab. - Mitch (11/5)
* Separating adviser approval versus review process also adjust coloration in the sublist - Mags and Nic (11/6)
* Filtering of submissions for co-presenters (checking/testing) on the submission list view and add the co-presenter information to the displayed submission -Mags & Dalton (11/6)
* Connected Travis and heroku (have to change google URI directs in Mitch's google console account) - Emma (11/6)
* Automated e-mail templates now generate specific bodies based on what status chosen. Also contains the the presenters name in the template - Nic & Mags (11/7)
* Watched the several videos above and then read some of the links posted above as well. If we can't get it to work, then the textangular thing could be the next thing we try. - Emma (11/8)
* Filtered submissions based on member group - Nic & Mags (11/9)
* Filtered submissions based on your advisees - Nic & Mags (11/9)
* Edited roles display on admin page, and changed role selection to existing roles Nic & Mags (11/9)
* Continued to work on commenting - Otto, Dalton, Mitch, and Emma (11/9)
* Finished with Travis, all tests pass. - Emma (11/10)
* Got rid of the thing endpoint and all of the associations with it - Emma (11/10)
* Got all of the test working, especially the one for sublist filter inst empty - Emma (11/10)
* Got Heroku fully working - Emma (11/10)
* Role Change is functioning as well as Group Change - Nic & Mitch (11/10)
* Added css for buttons on various pages - Mags (11/10)
* Removed register and set up options for log in - Mags (11/10)
* Moved role change/group change to it's own page - Mags & Mitch (11/10)

<a name="notes" />
#####Notes
      - Look at this: http://www.developphp.com/page.php?id=822
      - And this: http://www.developphp.com/view.php?tid=1193 
      - http://tracks.roojoom.com/u/or-meirov,41/list-of-html5-wysiwyg-editors,4164#/trek?page=1 
      - http://textangular.com/



#####Things to show at presentation
* Filtering submissions based on different user roles (Presenter, Co-Presenter, Co-Presenter 2, Member, Admin, or Adviser).
* Show change of user role.
* Change a submission status and start an email.
* Error when trying to log in w/non X-500.


#####Notes from Presentation
* Keep status options, add adviser button for approval.
* Make the change status change area a button itself to open and edit versus the current small button in the corner.
* Make it so their 4 review groups versus 3 and prevent the -1 from showing.  
* To log out of the page, we could redirect to the Google+ log out page so the website is totally logged out of.
* Sort submission by timestamp or statuses
* Search though the submission list for presenter/co-presenters, featured presentations, or if there are special requirements.
* Multiple roles - could be issue for someone who presents & reviews or admin & reviews
* For role change, display better names for roles, warning if adviser is being assigned to their student's group for review.
* For group change, don't display the -1 auto assigned.
* Change 'member' to 'reviewer'.
* Add co-chair role.

