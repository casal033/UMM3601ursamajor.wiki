Welcome to the UMM3601ursamajor wiki!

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

~~FROM EMMA:~~
~~- I will be gone this Friday and potentially Saturday for some previous engagements. I will try to help out as much as possible and be around on Sunday and Monday for last iteration workings. I'm sincerely sorry I couldn't have more of a presence this iteration; it's been a short iteration and I've been super busy this entire past week. Thanks for everything guys!~~
- For Friday, feel free to put the heroku information into Mitch's google console thingy. The URL of the heroku app is: https://ursamajormongo.herokuapp.com/, and the redirect uri is: https://ursamajormongo.herokuapp.com/auclient_id=id

NEXT TIME:
I think that we should work on testing and planning out what we're going to present for Tuesday on Monday. Also, we should try to finish a little bit more about commenting. We are super behind on this iteration. AAAHHHH! Also, we should try to finish getting heroku set up.



Goals for Iteration 3
=====================
* ~~Filtering of submissions for the reviewers so they only see submissions they're assigned - 1 pt DONE~~
* ~~Filtering of submissions for co-presenters on the submission list view and add the co-presenter information to the displayed submission - 1 pt DONE~~
* ~~Adjust status drop-down so adviser approval is always first - 1 pt DONE~~
* ~~Get Travis working - Need Emma to do this since her GitHub holds our project - 2 pt~~
* Get Heroku working as well - 3 pt
* Restriction to Morris only emails - 2 pt (Gives error message, still working to redirect to login)
* Add member roles (Admin, Presenter, Committee member, Committee co-chair, Adviser) - 2 pt
* ~~Separating adviser approval versus review process also adjust coloration in the sublist - 2 pt DONE~~
* ~~Notification emails for submitter's about their statuses - 3 pt DONE~~
* List of sponsors being editable as a admin - 4 pt <- TBD
* Assigning reviewers to an abstract as an admin - 4 pt <- TBD
* Fix code for submission list interface to make colors editable and add information to submission display - 4 pt 
* Add commenting process for reviewing editing abstracts - 5 pt

Out of Scope
============
* Automatically sending emails to co-presenters for feedback.
* Generating room assignments for presentations.
* Adviser approval button/option for them to approve of a abstract, also generating an email to their adviser when an abstract is submitted with a link to the approval page.

### DONE so Far
* Restricted users to Morris only emails - Dalton (11/4)
* Added filtering of submissions by people, and re-factored and added functions isPresenter and isCoPresenter - Emma & Dalton (11/4)
* Renamed submission status options so they made more sense and gave more detail - Dalton & Emma, Mags & Nic (11/4-11/5)
* Added emailing template sending with change of submission status - Mags & Nic (11/4)
* Notification emails for submitter's about their statuses (the email message depends on the status choice) - Nic & Matt (11/5)
* Added user assignment drop downs under admin tab. - Mitch (11/5)
* Separating adviser approval versus review process also adjust coloration in the sublist - Mags and Nic (11/6)
* Filtering of submissions for co-presenters (checking/testing) on the submission list view and add the co-presenter information to the displayed submission -Mags & Dalton (11/6)
* Connected Travis and heroku (have to change google URI directs in Mitch's google console account) - Emma (11/6)
* Automated e-mail templates now generate specific bodies based on what status chosen. Also contains the the presenters name in the template - Nic & Mags (11/7)
* Filtered submissions based on member group - Nic & Mags (11/9)
* Filtered submissions based on your advisees - Nic & Mags (11/9)
* Edited roles display on admin page, and changed role selection to existing roles Nic & Mags (11/9)

- *Notes* Commenting is researched, looks like bootstrap may be the way to go. Needs more searching. onselelct. - Matt & Otto (11/4 - )
      * Look at this: http://www.developphp.com/page.php?id=822
      * And this: http://www.developphp.com/view.php?tid=1193 
      * http://tracks.roojoom.com/u/or-meirov,41/list-of-html5-wysiwyg-editors,4164#/trek?page=1 
      * http://textangular.com/
      * also the thing about aloha looks cool as well
      * Watched the several videos above and then read some of the links posted above as well. We can talk more about it later, but I think that we should try to push a  little farther on the two videos' example, and then if we can't get it to work, then the textangular thing could be the next thing we try. 

Otto, Mitch, and Emma are still working on ways to comment and trying to figure out the best things to do when it comes to commenting
