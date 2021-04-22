**4/22/2021 Standup Meeting**

* We showed Dr. Akbas the basic function of the app so far (displaying the innermost circle)
* The master contact list is mostly finished to filter the data, but must be integrated
	* This is the same thing with the block number feature
* The goal is to have the contacts implemented with the algorithm Friday night
* A hard-deadline is set for Sunday to finish the code, so we can spend all remaining time working on the presentation

**4/20/2021 Standup Meeting**

Team updates:
* Our team plans to have an integration meeting tomorrow so we can present to Akbas on Thursday for feedback
* Gabi: Integrating facebook comment parsing, trying to get Jason's work integrated and may have found a solution
* Gardar: Finished help button, ready to help the team with integration
* Jason: Ran some tests, on standby to help with integration
* Lizzy: Helped finish test plan for submission today
* Harrison: Getting the contact list ready for integration meeting tomorrow

Advice from Dr. Akbas:
* We should start getting the skeleton of our presentation together, so we can discuss that on Thursday as well
* Remember, consider this the presentation for the whole semester (not just this sprint), market the product well!
	* We should strike a balance between the techncial details of the project and work done, and how it ties into the marketing of the product and it's features
	* Give the most important points first, then when needed give small notes of technical details along the way
	* Don't want to bore the audience with everything that we did technically
	* Remember it's not a business class and it shouldn't only be marketing!

**4/15/2021 Standup Meeting**

* Gabi: Working on twitter integration and the algorithm
* Gardar: Adding help button, getting the views ready for eventual integration
* Lizzy: Got the documents done, will start working on the final test plan version
* Jason: Did a big twitter test to make sure it follows behavior with a bigger body of data
* Harrison: Did a little bit of work on the contact list, will finish on Saturday
* We should aim to have a prototype to show next Tuesday so there is time for feedback, and adjusting the product before the demo

**4/13/2021 Standup Meeting**

* Gardar: Waiting on hearing from people to integrate their components, helped Lizzy with documents, going to add a help button
* Lizzy: Finished up documentation for SRS/SDS
* Jason: Worked with Gabi to work out some issues with the twitter integration
* Harrison: Started actually writing the contact code, absolutely going to be finished by the end of the week
* Gabi could not attend today's meeting as she had an interview
* We are planning to have the entire final week just for integration and testing, no new code being written

**4/8/2021 Standup Meeting**

* Gardar: Has not accomplished much since Tuesday
* Gabi: Meeting with Jason tomorrow to integrate his work into the project
* Jason: Wrapped up making new project and getting it to work with Swifter
* Harrison: Did not work on the project since Tuesday
* Lizzy: Will start looking into SRS/SDS that are due next week

**4/6/2021 Standup Meeting**

* Gardar: Figuring out how to save values between views/app sessions, and ready to help with integration
* Gabi: Going to meet with Jason to integrate his part, then add the time element to the algorithm
* Jason: Figuring out project settings for Swifter, to help with integration
* Lizzy: Keeping documentation updated and submitting it when needed
  * We won't be penalized for not addressing "feedback" we didn't receive; we will get feedback before the final version is due
* Harrison: Rexamined code to pull user contacts from phone, once integration gets started I will work with Gardar on getting contact list hooked up
* We will give an update on integration progress next week

**4/1/2021 Standup Meeting**

Notes from Dr. Akbas:
* We need to add a notification or view that tells the user what JSON files to upload and where (for Facebook specifically)
* If at a future point in time you want to then rescan the circles, you need to re-download your JSON files and have them get parsed again
	* We need to clearly point out to the user that whenever they want to update their circles, they must reupload the JSON files

Individual Updates:
* Gabi: add time component to algorithm, work with Gardar and Jason to connect their views to the algorithm backend
* Lizzy: Update the SRS and SDS to be ready for final submission
* Jason: Work with Gabi and Gardar to integrate Twitter; look at using Swifter framework in a full project; test with a larger set of data
* Gardar: Work with everyone to connect all the backend work done with the UI views (Storyboard) Gardar has created in his project (his will serve as the single project)
* Harrison: Create master contact list to match contacts across media platforms, then add block contact feature

**3/31/2021 Sprint 3 Goals/Planning Meeting**

Individual Goals:
* Harrison: Create master contact list for all social media platforms, block contact feature to remove contacts from list; matching contacts is a stretch goal
* Gabi: Integrate data parsing, display list of people in circles, matching contact list with the circles
* Jason: Integrate Twitter functionality (with algorithm and into it's view)
* Gardar: Help everyone by linking the views (UI) with the backend functionality everyone else is working on
* Lizzy: Complete final documentation for SRS, SDS, Test Plan

Views:
* Block Contact View: Shows a list of the user's contacts, they scroll through and find the user they want to block
* Weights View: User can set weights for the algorithm
* Circles View: Calculates the user's circles and displays them
* Twitter View: User connects their Twitter account to the app

**3/30/2021 Sprint 3 Standup Meeting**

* Don't forget we are presenting to everyone, so do not assume people know anything about our project (the background, it's goal/primary functions, etc.)
* Gave a summary of the ups and downs we discussed in our sprint retrospective meeting
* Burn down chart looks solid, but will be much improved upon in this sprint
* We need to be very clear on what we will have by the end of this sprint/project
	* We need to specify exactly what interfaces will be done, what they will do/how they will be interacted *ith, the algorithm being used, what data sources are being used
	- Doesn't need to be a full document, even just bullet points would be good
* We should establish something of a timeline for ourselves (when we want to be finished with coding), so there's time for any issues we run into at the end before the final demo
First tasks for the Sprint:
* Gabi: Meeting with everyone to go over their components and integrate them together
* Jason: helping with integration, as well as cleaning up his code
* Lizzy: Look at feedback from this semester and last semester and get the documents into shape so that they are clear and stand on their own as a thorough description of the product
* Harrison: Finish integrating what I did last semester, and starting the master contact list (primarily pulling user's phone contacts and saving to the reference file)
* Gardar: Get the UI into final shape for the demo (more pleasing to the eye and adding full functionality to each view)

***

**3/29/2021 Sprint 2 Retrospective Meeting**

* Harrison: Good communication, always knew what people were doing; we pretty much finally fulfilled most of our goals for the sprint; would have been nice to get integration done
  * Ask for feedback ASAP on documents we turned in
* Jason: Feels like a week was lost to midterms, but otherwise we accomplished what we wanted to this sprint
* Lizzy: Solid communication between us all; downside was everyone getting really busy with midterms (tests, projects, etc.)
* Gabi: We did a good job this sprint, and hit most of our goals this sprint; didn't see many downsides this sprint, aside from integration (we should start sooner) and feedback on documentation
* Gardar: We did a great job working on the project but we weren't able to merge it in time
  * We need to use the MILESTONE tag in the Zenhub and do better to stay on top of that throughout the semester
  * Also agrees it was unfortunate to lose so much time at the end of the sprint to midterms; we should do more work earlier in the semester regarding integration so we can account for that end of semester stress
  * Have some in-person meetings to go over integration of our components

**03/18/2021 Standup Meeting**

* Gardar: Should the non-inner circle(s) just be a list instead of a little circle (because of so many people)?
  * Dr. Akbas doesn't care much how pretty it is, just keep it readable; like can even just show a number and if you click it a list is shown (no real preference/constraint); just need to be able to see number of people and who they are
  * Just about done getting XCode project working; design for block contact
* Jason: Started pulling Twitter data, trying to get it properly formatted
* Lizzy: Going to work on getting SDS V2 in shape for submission
* Gabi: Updated algorithm to reflect paper; going to integrate JSON parsing data
* Harrison: finished first JSON parsing code, the rest of the JSON files should have parsing code finished well in time for the demo; will work Gabi on integration

**03/11/2021 Standup Meeting**

* Gardar: Planned a meeting with Gabi to get XCode project running on his computer; working on displaying trust circles
* Jason: Investigated tweets/likes, and looking into testing
* Lizzy: Look back at SRS/SDS, prepare for upcoming sprint demo
* Gabi: Started implementing algorithm into XCode, work with Gardar and Harrison to integrate their work
* Harrison: Finishing up Facebook Likes JSON parsing, next step is feeding output into algorithm
* Dr. Akbas wants to remind us test plan is very important this semester, so we need to be thorough with it

**03/9/2021 Standup Meeting**

* Dr. Akbas sees a slight disconnect between the sprint retrospective and feedback and what he's reading in the peer evaluations
  * Don't wait until the end of semester or peer evaluations to solve issues
  * Your comments on peer evaluations should match up with your category grades
* Gardar: Going to meet with Gabi to finish getting XCode project imported; put emphasis on test plan due Thursday
* Gabi: Going to start putting work done on algorithm into code; work with Harrison on implementing JSON parsing
* Harrison: Working on Facebook JSON parsing; figured out JSON file structure and started coding the method to parse it
* Lizzy: Work on test plan for Thursday; busy with midterms this week
* Jason: Figured out the name issue with Twitter, just need to determine how to use the data found moving forward

**03/4/2021 Standup Meeting**

* Gardar: Going to work on the weights UI
* Gabi: add trust increment, take data from JSON flow into algorithm, have adjustable weights affect the algorithm
* Jason: work on pulling usernames and parsing data from Twitter API to send to algorithm
* Lizzy: working on finishing up the SRS V2 right away because of late feedback
  * We can submit SRS V2 later tonight
* Harrison: Parsing Facebook data and establish master contact list
* We do have a burndown chart established now and properly working for the sprint

**03/2/2021 Sprint 2 Kick-off Meeting**

* Estimates will be on scale of 1-5, from easy to hardest task
* Create our tasks in Zenhub by the end of the day
* Likes, comments, DMs, will be parsed from Facebook and Twitter; sent to algorithm for calculation
  * We can implement the file import via putting it in with the project files
  * Have an "iffy" way of handling the import for this sprint, try to get it smoother for the final demo
* Rename block number to block contact
* Negative interactions won't be survey based but instead just calculate in the probability/likelihood of their occurrence

**03/2/2021 Sprint Standup Meeting**

* Getting backlog sorted after the meeting
* Gardar: Going to work more on the UI
* Jason: Work more with JSON stuff for Twitter and pull data from it
* Harrison: Parse data from Facebook JSON files
* Gabi: Working more on the algorithm and it's implementation (Don't spend too much time on weights)
* Lizzy: Working on V2 of SRS and SDS, then start on test plan using feedback from last semester

***

**02/25/2021 Sprint 1 Retrospective**

* Gardar: We did very solid work on the research ;the demo went very well; he is glad we are just making decisions decisively
  * Could do better: utilize Zenhub; get weights/estimates sorted out for Burndown chart
* Gabi: Hates meeting remotely, would like to have more in-person meetings
  * We started off pretty organized, could use more communication
* Harrison: Communication is getting better but could still improve; nice to see SCRUM improving
  * We are on the same page more often
  * Doing a better job with research so we are poised for full-on implementation this next sprint, compared to last semester
* Jason: Gardar has been a great SCRUM master
* Lizzy: We are a lot more flexible/adaptable now for whenever we run into issues, which also stems from better communication
  * We are meshing together better as a team this semester, but does think communication could stand to improve

**02/25/2021 Sprint 1 Demo**

* Have a slide in the next sprint demo describing what the product owner is going to get at the end of the semester (so if the product owner doesn't like something with the product we can discuss it)
* Try to give a bit more info about what was done in the first semester next time (separate what was done then from what we did now)
* Be more specific with which platforms we are grabbing data from
* Algorithm needs to be given in more laymen terms so someone not familiar with it will know what the formula means
* The user match screen feels like a dating app to Dr. Akbas; maybe find a better way to describe/show it
  * Instead of match, just say "Same Person"?

**02/23/2021 Standup Meeting**

* Verification on the Sprint 1 Demo:
  * Talk in terms of the product; so not a slide per person
  * A small demo is fine; try to have each person talk about their topic for 1-2 minutes
  * 12-minute presentation at most so there is time for questions/discussion afterwards
  * Briefly introduce what has already been done (from last semester)
  * Also include plans for next two sprints/demos and the final product
* Don't forget to have a sprint retrospective after the demo as well
* Gabi: Worked more on fleshing out an algorithm to present for the demo
* Gardar: More work done on the UI (getting circle view together)
* Harrison: confirmed we can parse JSON files and started working on that
* Jason: working on Twitter auth and started pulling messages; only gives user IDs instead of usernames
* Lizzy: SRS/SDS main focus, looking back at them and getting research updated; start looking at test plan

**02/19/2021 Sprint 1 Organization Demo**

**Deciding What Data To Use**

* Call and Facetime are the only forms of data we can get off of a users phone. 
* Can pull contacts from a users phone and will be used at the master list for figuring out a users friends on social media. 
* Jason is planning to finalize the authentication process for Twitter - API will then be implemented in the application. 
* Have Facebook, Instagram, Snapchat data that we plan to use. Looking into a .json parser into swift. 

**Design for Application Moving Forward**

* Circle page
* Weights page
* Block number page. 

**Algorithm** 

* Working with Akbas to figure out how to put a weight on an interaction. Also combing through the shared article to understand key words that will help design this application. 

**02/18/2021 Standup Meeting**

* Once again, Dr. Akbas reminded us that all decisions should be finished by the end of the sprint (regarding major design choices)
* Lizzy: SDS has had major changes/updates made to it, so it should be a good base going forward for the rest of the semester
* Gabi: established a meeting with Dr. Akbas for tomorrow to go over the algorithm more
* Gardar: Trying to get a better look of the app for the demo, keep working on the pop-ups, still having trouble with the XCode project
* Jason: tried playing with the Twitter API; should have what we need for passive data collection
* Harrison: Started looking into how to parse .json files in Swift

**02/16/2021 Standup Meeting**

* Dr. Akbas is fine with us reading from .json files because it does not look feasible to automatically/passively pull data while in the app
  * At the end of the day he just wants to see lots of data from the individual, regardless of how it was obtained
  * The algorithm, data implementation, and integration of these components together, are the most important aspects of these apps
* Harrison: Facebook API cannot be used without Apple ID (obtained with Apple Developer program and registering the app); will have to go the .json route
* Lizzy: Begun work on the SDS and marking on everything that needs to be changed/amended
* Jason: Started downloaded .json files and inspecting the folder structure; downloaded Twitter API mockup project
* Gardar: Begun trying to get the burndown chart together; will begin work on adjusting UI; still trying to get XCode project working with Gabi
* Gabi: Needs to meet with Dr. Akbas to go over algorithm moving forward; computer still out-of-sorts

**02/11/2021 Standup Meeting**

* At the end of the sprint, we intend to present the research results on what data we will implement and how, as well as cosmetic changes that can be made (i.e. UI changes)
* Again, Dr. Akbas emphasizes there cannot be any more API research after this sprint
* The algorithm will have changes made to it so it better reflects the research paper (with a greater focus on the time element)
* Test plan has a larger weight this semester so we should start it sooner rather than later

**02/9/2021 Standup Meeting**

* On the topic of further research:
  * For the first half of the sprint or so we can do data exploration (determine exactly what resources are usable for the app)
  * By the end of the sprint we should be absolutely certain what can be used, and include that in our presentation
    * Specifically present on what is available, what is not, and what we analyzed
  * Goal should be choosing a minimum of one API to pull data from
* We can use what we already have for the SRS but remember that the SRS we submit needs to reflect what we are working on now, not the project from last semester
  * Get rid of requirements that are no longer valid
  * Okay to make requirements that extend pre-existing facets of the app
  * Should stand on it's own, shouldn't need another SRS to understand this SRS

**02/4/2021 Standup Meeting**

* Our PBL does not have an exact system for working out estimates.
  * Dr. Akbas suggests taking tasks that would take a sprint, breaking them down so each is a week at most; estimate can equate to number of days for task completion
* We should put together a goal/scenario for Sprint 1 (and the other Sprints too, but Sprint 1 is most important right now); start with overall semester goal and divide into sprints
* He expects the Sprint 1 goal by Tuesday
* Don't stay in the exploring phase too long, we should find out ASAP what is possible and start moving forward
* He also wants a breakdown of what changes will be made to the algorithm; "we are going to give you this algorithm, and show it is working" via tests

**02/2/2021 Standup Meeting**

* Dr. Akbas recommends assigning both difficulties and tasks (scope of the tasks and how many weeks it will take one/multiple people to complete) for every task
  * This can also be used to make sure the task workload is evenly divided up between the team
* Goals Dr. Akbas would like to see us fulfill:
  * Try to break the tasks down to a more weekly basis, rather than having big tasks that will take multiple springs to complete
  * Greater focus on the Scrum aspect of tasks this semester
  * Burn down chart would be good to have for discussion but it's implementation is optional
  * He also wants us to put emphasis on getting the data automatically/passively, rather than requiring the user to upload their own data sets
* The team is planning to cut back/out our plans for machine learning and focus on social media platform integration instead for the data collection

**01/28/2021 Stand Up Meeting**

* Create a case studio that will discuss the "product". 
* Suggested idea: research and algorithm, apply that algorithm, then we should expect a result based off this algorithm. 
* We discussed that we would like to decide if we need machine learning or not and if we can narrow down what we want for a result. 
* Suggested idea: Develop a better algorithm that is closer to what is proposed in the paper, add more apps. This may be enough for a product. 
* Big emphasis on getting more data from different applications. **What data can we get?** 
* Improve our algorithm is the main goal and can focus more on that part of the product. 

**01/27/2021 Meeting on Product Backlog**

* We discussed how we would like to use the machine learning: changing the weights, filtering out the data, looking to using other social media applications to pull data from. 
* Created a time to 
* We want to discuss with Akbas in our Standup Meeting about our test plan document. Furthermore, how we would utilize machine learning and if he knows anything about social media API's. 

**01/26/2021 Sprint 1 Meeting**

* Discussed our product backlog and wanted keep with some of the ideas from our spring retrospective. 
* Akbas idea: Collecting data from certain periods, and then comparing those periods of time against each other. We can use machine learning to look for these discrepancies, ask the machine learning algorithm the questions that we would like to ask the user instead that might adjust the algorithm. 
* Make the application stronger by collecting data from different applications. Once we have this data, we just need to identify how we would like to analyze this data and for what purpose. 
* Will reach out to Dr. Akbas about meeting separately to discuss more in detail what we would like to do with the research standpoint of this project. 

**01/24/2021 Spring Semester Project Goals**

* Want to add machine learning. 
* Want to add text massages. 
* Fix/improve already working project. 
* Improve the algorithm. 
* Question is we want to keep the database/cloud computing for this semester's project. 
* Would like to listen to Akbas ideas for this project.
* We talked about assigning a scrum master last semester and we decided that it would be Gardar. 
* What feedback could you give us for the test plan? 
***
**11/30/20 Sprint 3 Documentation Meeting**

The team met for two-and-a-half hours to go over the documentation and work together on making adjustments, adding missing content, addressing comments, and cleaning up the documents once all of that was done.  We worked hard to get them ready for submission.  We also addressed what needs to be finished on the project by the end of this week (the deadline we've set for ourselves is Saturday) so we have several days to assemble and practice the presentation so that we are well prepared for the Demo Presentation on the 9th.

**11/24/20 Sprint 3 Standup Meeting (Last Meeting!)**

Test Plan Questions:

- Usability Testing: Try to be as clear as possible?
	* The things we are testing should be matching requirements that already in the SRS, and that the tests being done are meeting the customer's needs.  We can probably relate these to a requirement where the user has to input or interact with the app; in order for the user to be able to read or input data they need to be able to read and navigate the UI, so we should have these usable tests related to those requirements.  We need to ensure that these are related to requirements that the user needs.
	* Also, include quantities whenever possible (for "clear", "large enough", etc.).
	* Dr. Akbas suggests collecting all the test cases in one section and then at the end of an appendix, include all of the test cases as one big table rather than giving them here (this is up to us).  We could also add these into the Execution Plan section as well.
	* Again, Dr. Akbas would prefer section 3.3 not have any test cases there but rather have them all grouped together in one place.
	
"Last Meeting Retrospective":

- It would be good for us to discuss on what we did well, what we didn't, how to learn and improve upon regardless of whether we stay on this project or go to a different one next semester.
	* Our group had excellent communication and made sure that nobody was left with any big issue to work on alone, but rather the whole group with work together to fix issues and keep everyone on the same page.
	* Our group had some issues with procrastination and waiting to long to do work/research, so if in the future we make sure to do research on the plans we make sooner rather than later, then any issues we run into will not be as damaging to the project.  There will be time to properly address these issues and find workarounds if need be with less stress for the group.
	* We should have had an active, clear Scrum Master in the group.  Next semester we should establish that from the get go.


**11/19/20 Sprint 3 Standup Meeting**

* Lizzy: Started work on making hand-drawn diagrams in SDS into digital ones; also further confirming we need the Apple Developer membership to fully utilize the developer environment
* Jason: Going to tie together his work with the main app that Gardar has
* Harrison: Still finding the best program to use for getting data from the iTunes backup
* Gardar: Can send push notifications from the terminal; again, will need Apple Developer to fully utilize notifictions
* Gabi: Clearing time up in schedule and should have something to demo next Tuesday

Comments:
- Changes with getting data need to be reflected in the documents (such as with the iTunes backup)
- We should be getting test plan feedback this weekend
- With regards to what can't be implemented without Apple Developer account, we would just say that this is what it would look like
	- If we can't get the notifications working perfectly it's okay, show what we can in the demo

**11/17/20 Sprint 3 Standup Meeting**

* Gardar: Issue with push notifications, without an Apple's Developer license we can only have local (not global) notifications for now.  Dr. Akbas says that will be okay then for this semester and we can look into that for next semester.
* Harrison: We will be able to export the data using iTunes backups into a .csv file for reading, which Dr. Akbas is okay with as the app is really just a research tool for this semester.
* Jason: Continued work on the radar chart, and while it cannot be interacted with it can be used as a visual aid for the user.
* Gabi: Not much to report on, getting caught up after quarantine.
* Lizzy: Continued work on SDS and SRS, attending to comments left on them; also helped Gardar with Apple Developer license research.

**11/12/20 Sprint 3 Standup Meeting**

* The team provided updates on how everyone is doing progress-wise.  The group explained to Dr. Akbas that Apple does not allow app's to read the user's messaging/calling logs.  He said it will be acceptable for the user to upload their own data logs for the app to work with, and if that can be put into the format of a .csv then that would be ideal too.

**11/10/2020 Sprint 3 Standup Meeting**

**SDS Questions**

* Section 4.1: if we do not have a hardware component, why do we need to include it? - We should include and say: our product does not include a hardware component.
* Section 4.3: why do we need to include this if we do not have any internal communication? - This would cover the any communication between any methods. How is the data being flowed through the system as a whole. 
* What do you meant by detailed explanations for our designs? - An explanation of all the components that are being used in the diagram so a reader has an understanding of what is being shown. 
* For sections 5 and 6, could you give an example of how these might relate to our project/why we need to include them? - Include this section and say: the product does not include this component.

**11/8/20 Test Plan V1 Meeting**

* The group convened to work on the Test Plan V1 document, and the meeting lasted for a little over an hour.  Most of the sections of the document were completed.  Several smaller remaining sections were divvied up, and sections 4 and 5 (the main sections) are to be worked on by everyone in the group.  In these sections, the team members will fill out test cases for the requirements they created/worked on in the SRS.  Most of, if not all, of the work is planned to be completed by 6PM tomorrow, at which point the team shall reconvene to have a final look-over the document and make sure nothing else is forgotten before the document is submitted.

**11/5/20 Sprint 3 Daily Standup Meeting**

* Gardar and Jason: Have both started research on how sliders can be implemented for adjusting weights in the algorithm
* Harrison: Organized Sprint 3 backlog, started research for pulling contact communication data
* Gabi: Finish Sprint 2 work (algorithm implementation)
* Lizzy: Finish up work on design documentation and start designs for code that has not been finished/written yet

* Dr. Akbas says is would be great to have distinct groups that the contacts are divided into with the algorithm (assuming it is done well), but says it's okay if that gets done next semester instead.
* The team will start working collectively on the Test Plan V1 over the weekend as it is due Tuesday.

**11/3/20 Sprint 3 Daily Standup Meeting**

* In the presentation for Sprint 3 Demo, we do not need to group contributions individually/by name on each slide.  We can mention who did what but do not need to explicitly lay out the presentation like that.
* There needs to be more focus on the algorithm this sprint in general, as well as in the final presentation.  The algorithm can always be furthered improved upon (tweaked/adjusted) in the next semester, but we need a strong foundation built.  Specifically, Dr. Akbas wants to see us define exactly what the algorithm will be able to do by the end of the sprint.
* Building off that last point, Dr. Akbas would like us to clearly define our constraints so that we can establish a very clear path of what needs to be finished by the end of the semester.  For example, rather than promise a fully developed algorithm, specify exactly what the algorithm will be capable of doing.
* Aside from those points of agreement, both Juan and Dr. Akbas were pleased with the presentation and Sprint 2 overall.  They want to see this final Sprint be the best of the semester.  The scenarios presented are good (just need constraints defined) and he will be happy to see them finished this Sprint.

***

**11/02/2020 Sprint Retrospective**

* We said that we should start earlier trying to get thing integrated, putting together presentations, and getting documentation together. 
* For this, we decided that we should have everything "done" three days before the next demo which would be November 21st. This way we can make sure we look everything over together as a team instead of finishing things up until the demo itself. 
* Created a new scenario list to send to Dr. Akbas for review. 
* Will ask Dr. Akbas about whether or not it is okay to allocate certain items for next semester. 
* Discussed what went well and what did not go as well during the last semester. 

**10/29/20 Sprint 2 Demo**

* Each team member contributed to the presentation and explained what they accomplished this sprint.

Feedback:

* We need to hold a team retrospective meeting to discuss what was done wrong and right in Sprint 2
* We need to make sure we continue to mention what the overall goal of the app is; for example at the end of our presentation we should have discussed how this all comes back to the overall all goal of the app, and how it seeks to better the user's mental health
     * For example, he is not saying treat this like a sales pitch, but treat Dr. Akbas and Juan as the customer, and not as professor and TA
     * We need to strike a balance between technical details and the overall goal of the project
* Ultimately he did say we are on the right track, and will discuss plans for Sprint 3 come next Tuesday.

**10/28/20 Sprint 2 Demo Planning 2**

* The group met at 4 PM to evaluate where members were at progress-wise with tasks assigned the previous day.  The remainder of the documentation tasks were divvied up, as most of it was finished at this point.  The code itself is all done, only integration (specifically the algorithm with the main project) remains.  The group is currently still tracking to have all necessary tasks finished and ready to present at the following day.

**10/27/20 Sprint 2 Demo Planning 1**

* Group met at 7 PM to go over final preparations for the Sprint 2 Demo.  Current plan is to have all code finished by the end of Wednesday at the latest, so there is time if needed Thursday morning to finish presentation.  Each group member identified what tasks they will be working on for the demo.

**10/27/20 Sprint 2 Daily Standup Meeting**

* Gabi: Finish fixing errors in algorithm code
* Jason: Help fix algorithm code errors
* Gardar: Help integrate others code into main project
* Lizzy: Work on diagrams in documentation
* Harrison: Help integrate contact pulling code into main project

* Group is still confident it is on track for having everything ready to go for the Sprint 2 Demo.

**10/22/20 Sprint 2 Daily Standup Meeting**

* Gabi:  Begun preparations for an integration meeting to be held on Sunday
* Gardar: Continued work on UI, the buttons have functionality now
* Lizzy: Continued prep work for SDS diagrams
* Jason: Downloaded work done from Github so far and begun familiarizing himself with it
* Harrison: More work on contact pulling, will be finished for integration meeting

* Dr. Akbas notes that he has no requirement for which iOS version the app must support, just that we need to state it in the SRS (ex: support for this version and up).
* We should look into different coding standards (IEEE, privacy standards, etc.) because it is likely our code is following at least some established standard already, even if we are unaware of it.
* Dr. Akbas would like to be able to download the app to his own iPad, but is okay if for this semester it is only usable on our computers/personal devices.  That can be something looked into for next semester.  If we do get to a point where we want to put it on the App Store, we need make sure the school is notified well in advance so the appropriate funds can be provided.

**10/20/20 Sprint 2 Daily Standup Meeting**

* Gardar - The app can switch between scenes/views
* Lizzy - Start work on documentation diagrams
* Gabi - More work on pulling data from CSV file and handling pulled data
* Jason - Update engineering notebook and help Gabi with coding
* Harrison - Adding UI to contact pulling; adjustments to make the method more flexible

* Akbas told the group to stay on top of updating the engineering notebooks, which will be monitored more closely from here on out.
* Start making preparations for the Sprint Demo, specifically integrating the code together
* He said we can show him what we have so far on Tuesday so he can offer feedback for adjustments before the demo on Thursday

**10/15/2020**

* Gardar - Made buttons that are connected that they can do something. He is looking to finish doing 
* Harrison - He can pull contacts from the phone. 
* Lizzy - Will work on fine tuning the SRS and SDS document. 
* Jason - Will work on the algorithm. 
* Gabrielle Stoney - Was able to read from a CSV file. Will work on using this data to plug into the algorithm. 

* Asked about the SDS and what design models are needed for the SDS document. 
* Akbas suggested that if we have a problem with another student, we should work to fix the problem as soon as possible. 
* Akbas said we should would to get an algorithm as soon as possible so that we can work to calibrate the algorithm better. **Make this a high priority. **


**10/08/2020 Sprint 2 Daily Standup Meeting**

* Gardar - Trying to learn how to implement swift better. Moving forward, he said we will meet in the middle to connect the algorithm. 
* Harrison - Started implementing the sample code on how to pull contact data. Moving forward, will run the sample code and will hopefully be able to pull contacts.
* Lizzy - Working of the software design.
* Jason - Interested in what the different weights will be and looking into how we can make a more accurate decision on what the weights will be. 
* Gabrielle - Stilling working through the video to learn how to use Xcode and Swift language. Moving forward, will hopefully have a the program reading from a CSV file. 

* Akbas Notes On Scenario: He said this is great if we know what all the “vague”  terminology. For example, he wants to know what portions of the mock up design we are going to show that are actually functional.  Elaborate on algorithm weights and "user-friendly" UI.

* Akbas suggests that we start showing/coming up with tests. This can be bugs we find, coming up with tests/predictions of the algorithm that we believe will result from the program.  He doesn't need to see all of the errors produced and fixed, just proof testing is being done to the fullest extent possible.

**10/07/20 Sprint 2 PBL Refinement Meeting**

* The team met to decide on which tasks needed to be accomplished for this sprint, and moved the corresponding stories into the Sprint 2 Backlog.  We also created the scenario for our Sprint 2 Demo, listing everything we intend to finish and showcase in the demo.

**10/06/20 Sprint 2 Daily Standup Meeting**

* Dr. Akbas wanted to know what we have planned to show for the end of Sprint 2. Dr. Akbas did ask we delegate someone to be the scrum master. This is because he wants someone to be looking over tasks and keeping track of things. He suggested that we can switch who is the scrum master. He asked that we write a scenario on explaining what the Sprint 2 demo will look like at the end of the sprint. 

* Lizzy - Working on software design.
* Gardar - Working on implementing the algorithm in Xcode with Gabrielle and Gardar. 
* Jason - Putting more thought on how the weights will shape the algorithm moving forward. 
* Harrison - Plan to start figuring out how to write code on how to pull contact list from a users phone. 
* Gabrielle - Working on how to read a CSV file and parsing the data. 

* We decided on using the daily standup meetings for discussing the algorithm and how we want to shape it. Dr. Akbas suggested that we can figure out a way to download the data from a previous time period to help get a general baseline for the algorithm. He also suggested we can allow the user to play with these weights as an option in the application so someone who is interested in doing research in this field can understand how the algorithm might work.  He is fine with the group focusing heavily on the algorithm this semester, so next semester as we continue to improve the app we can have the algorithm collect data in the background.

**10/5/20 Sprint 2 Pre-Sprint Planning Meeting**

* The entire group met to discuss what product we would like to deliver at the Spring 2 Demo, and furthered discussion on identifying what needs to be considered when building the algorithm.  The group ultimately determined that determining the trust level for any given contact will be comprised of two parts, one being the algorithm with a time component and the other an algorithm without the time component.  We came to this conclusion because while we think time is an important consideration for the purposes of this app, the people you trust most and that would occupy your inner circle(s) are not always people you are talking to on a frequent basis.  One of your parents may be among your most valued/trusted contacts, so just because you only talk to them once a week does not mean they are in a lower circle.
     * Trust = algorithm(without time component) + algorithm(with time component)

* The product the group defined the product we would like to present at the Spring 2 Demo, which will be presented to Dr. Akbas during the first official Sprint 2 meeting tomorrow.  The product will have a "Show Circle" button that when pressed, will activate the algorithm that pulls data (can be sample data stored in a spreadsheet potentially) and calculates the user's closest contacts, then prints their names on the screen.  We will discuss this with Dr. Akbas and build on it using any suggestions and questions/concerns he has.  Remember that the final goal for the project is to send notifications whenever someone drops to a lower circle/whenever a circle changes.

* Some other potential stretch goal ideas were discussed, including volume level in calls, emoji use, and typing in all-caps.  Another feature we would like to implement either late in the semester, or next semester, is consideration of what time of year it is.  In the winter season, when depression is often at a high, contacts might drop into different circles more easily, and thus more notifications would be sent to keep in touch with them.

***

**10/1/20 Sprint 1 Demo**

* Dr. Akbas wants us to have a functioning product, even if it does not fulfill all of the goals of the project, by the end of the second sprint.  Next Tuesday he would like to discuss what decisions we have actually made and what we will present to him for the Sprint 2 Demo.  What we showed here is good, but he wants (for example) clicking the buttons to do something like collect some data, and then have a basic (even if incorrect) algorithm implemented to perform some calculations with that data.

* He also wants to see more elaboration on the functions of the app as Helping Hand and helping the user, for example how the circles will be utilized.  Notifications when a user falls out of a circle, notification when you haven't contacted someone in your circle in a while, etc.

* We need to plan out what the equation will actually look like and use, rather than the more abstract plans we have for it so far.  Ultimately, we need to have a functioning prototype to show him for the Sprint 2 Demo.


**9/30/2020 SDS & Sprint 1 Pre-Demo Meeting**

* The group went over the mockup User Interface diagrams that were draw up in the last meeting for the SDS document. 

* Gardar presented a new application concept design. 

* Decided what was going to be presented for Sprint Demo 1. The demo will go over four different sections: User Interface designs, algorithm research, a solution to user permissions, and an update on documentation. 

**9/29/20 SDS V1 Meeting**

* The group met to go over what portions of the SDS need to be completed for the V1 submission.  Sections 1.2 and 3 were determined to be necessary for the submission.  Mock-ups were created and approved by the team for the different UI views that will be needed for the product to be presented at the end of the semester.

* Assumptions being made (in order for the product to work as intended):
     * User has an iPhone updated to the latest version (or a specific version)
     * User is communicating with at least 20 people
     * User communication is occurring on a daily basis

* The team will reconvene tomorrow (9/29) at 18:00 to work on the Spring 1 Demo.

**9/29/20 Sprint 1 Meeting Notes**

* Team gave updates on research and learning Xcode, which is moving along at a steady pace.

* The first sprint ends on Thursday, and with it is due both the SDS V1 and the Sprint Demo.  The team will be presenting progress made on the algorithm and data collection code, as well as mock-ups (and potentially non-functioning examples in Xcode) of what the UI will look like for the application by the end of the semester.


**9/24/20 Sprint 1 Meeting Notes**

* Gabi says every time there is a communication interaction, two-pop up surveys will be sent to gauge if it was a positive or negative communication, and how impactful the conversation was on a scale of 1-5.  This will be important feedback for the algorithm.

     * Dr. Akbas says it's a great idea, but the pop-up surveys need to be used strategically.  It can't ask questions after every text/call, or the user will likely grow tired of that.  Maybe trigger the questions with a condition (such as if it's after a long back-and-forth text conversation with someone).

* Remember this is version one for the SRS, so it will be improved upon.  Feedback Dr. Akbas gives will be what to include for the final version.  He cares more about the requirements and substance over formatting.

* As far as grades go, make sure that feedback given after each submission is accounted for and included in the final submission for various documents, otherwise points may be docked.

* Dr. Akbas says don't look at this SRS as an assignment, but rather as an overview of everything we want to have done/present at the end of the semester.  Don't include anything too vague, and don't promise too much.


**9/22/20 Sprint 1 Meeting Notes**

Vision Statement Notes:

* We need to make the vision statement a little more specific in some places.

* Change "communication" to "call, text, facetime"

* "mental health" too much of a promise, be more specific; call/contact someone when there is suspicion of suicide?  Or narrow it down more; creating an app that is used for the goal of making sure you touch bases with friends frequently

PBL Notes:

* Actually looks pretty good :D

Other comments/questions:

* On the citation part, there is a link to the paper related to this data set as well.  May be useful for gathering ideas on the project.

  * Link provided:
     https://networks.skewed.de/net/ego_social

* Starting Thursday or even next Tuesday, we can start work on prioritization with Dr. Akbas.  He suggests that we create a list of how we would prioritize the stories and then he can provide feedback on that.

* The table looks a little bulky for 3.1, so we do not need to put all the requirements in table format.  However, we do need to mention dependencies (on other requirements), source (is the requirement coming from product owner, the platform being used, etc.), and whatever else is needed for each requirement.  Dr. Akbas strongly suggests we seriously consider each of the requirement categories and include as many as we can when possible.

* On the topic of the engineering notebook, it is primarily for grading purposes.  Use the wikipages on Github, and ask Dr. Liu for an example if needed.