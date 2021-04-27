4/26/21

* We had a brief meeting (around half-an-hour) today (online) to work out the presentation
* Everyone has one or two slides to contribute to, and will rehearse their part to stay on-time
* I am presenting briefly on the Facebook JSON parsing, and then on the contact management (contact master list and block contact view)

4/25/21

* We met for three hours today in-person to finish what we can (the core functions) of the project
* Ultimately, we got the master contact list working
  * Contact matching is strict, requiring identical names to match
* With Gardar making the UI, I reworked the block contact feature to use text entry instead of a dynamic list
* The code saves all entered names to an array and then removes any matches it finds from the dictionary
* During this time, I also created the test sets of data for the Facebook JSONs, because none of us have used Facebook regularly to communicate with friends, using a list of names Gabi gave me
* Gabi and I also decided to hard-code a dictionary of the master contact list for testing/demo purposes; the code I wrote 100% works, but again this was necessary because we are working in the iPhone simulated environment provided by XCode, and not with a real code
* Again, we managed to get the core features integrated and working
  * Twitter works on it's own but not in the main project for some reason, Gabi and Jason have been troubleshooting that for weeks
  * The weights view had some work done but in the interest of time we gave it lesser priority, and it did not get finished

4/24/21

* Spent several hours repurposing the unfinished block contact code from last semester
* The goal is to finish this tomorrow morning before Gabi, Gardar, and I meet to integrate everything
* Only issue I'm running into is dynamically creating the buttons on the list

4/22/21

* We have set a hard deadline to finish all code on Sunday, whatever we finish then is what we will present
* I will do some work on finalizing basic contact matching for the final in-person meeting on Sunday

4/21/21

* Gabi suggested using a Dictionary for the contact list instead of a CSV file, this changes everything
* It's a much easier solution than saving to a CSV, relatively speaking
  * It works like an array disguised as a database, where each entry is a key paired to a value
  * The key will be the contact name, and the value the trust value calculated by the algorithm
* We (Gabi, Gardar, and myself) spent over an hour together integrating the code, I rewrote what I had to use a dictionary
* I shared my code with Gabi and showed her how the dictionary works, so we can use it in the rest of the program
* We also discussed how the framework for the presentation will look so we can run it by Dr. Akbas tomorrow as well

4/20/21

* Spent over three hours working on the contact list
* I have it saving to a CSV but the solution will be awful to integrate with the main project
* We are having an in-person integration meeting tomorrow, I will bring it up with them there

4/15/21

* Took another hour and a half to work on the contact list again
* Gabi said she could not get her CSV code from last semester to completely work
* I am now less sure I will be able to adhere to the schedule I set for myself, still aiming to finish it this week

4/10/21

* Spent two hours starting the code for the contact list
* The plan is to save everything to a CSV file, with help from Gabi's implementation last semester
* Running into some trouble with iterating through the CSV, examples I've found online are deprecated

4/5/21

* Spent about an hour looking back at my code from last semester that pulls contacts from the user's local phone file
* I don't remember exactly how all of it works so I need to finish figuring that out
* I intend to reuse what I can for establishing the master contact list this semester

3/31/21

* Team met for a little under an hour to flesh out the goals for the sprint/rest of the semester
* I will be prioritizing the master contact list
* Also going to work on the block contact feature; proper contact matching is an unlikely stretch goal

3/29/21

* Attended our Sprint Retrospective meeting
* As always we had facets we could improve on, but I felt as a whole we have come a long way since last Fall 

3/24/21

* Spent way too long (over five hours) trying to finish the parsing for replies, which I finally did 
  * Codeable structures are extremely finnicky, to say the least, if you keep them at default setup
  * You can add flexibility to them to be less prone to program crashing, which is what I had to figure out
* I figured out how to give Swift the option to ignore data that it can't decode, as the illegal characters were in the comment text, which we don't need anyway
* Also put together my slide for the sprint demo tomorrow, as well as adding what will be done next sprint for the final product

3/23/21

* Spent two and a half hours working on the JSON parsing code; encountered and issue where there are symbols Swift won't accept (namely "\\") because it doesn't like Unicode
* Met up with Gabi in-person after one of our classes to answer some questions about my code, to help with integration of it into the algorithm

3/20/21

* Spent an hour starting JSON parsing for the comments/replies data, which is also stored in it's own JSON file
* Structure is similar to that of the reactions, but not the exact same

3/18/21

* Finished JSON parsing for Facebook reactions (likes, etc.), sent to Gabi for integration
* Added meeting notes

3/16/21

* No class today, spent another couple hours working on JSON parsing, finally figured out the structure and how to implement it
* Now I need to take into account all of the different cases encountered for finding the "author's" name (different wordings)

3/13/21

* Spent just shy of two hours working on JSON parsing, learning the facets of the Codeable structure to implement it

3/11/21

* Spent an hour to continue learning JSON parsing in Swift, hoping to finish parsing Facebook's likes/reactions JSON sometime tomorrow
* Next step is to send it to Gabi and help with integrating it to feed output to the algorithm

3/9/21

* Gave team the rundown on my findings yesterday with regards to the Facebook JSON files and cleared up the assumptions I was making (they were all correct)
* Going to prioritize parsing DM data last as it is the most complicated; also added meeting notes to the wiki

3/8/21

* Ran into some issues while starting research on parsing JSON files in swift
* Firstly, the friends.json file only has the friend's name on Facebook and nothing more, no phone number (so it will have to connect contacts to master list some other way)
* Every DM is saved in a separate folder for each contact, rather than all of them in a single JSON file, which means I may need to learn how to navigate folders too, if we decide to keep DM's for Facebook in
* Likes are stored in a single JSON file, so shouldn't be difficult to obtain them
   * The user who is being liked is not stored in it's own field, but rather in the "title" describing each reaction, so additional cleansing must be done to obtain the name
* Comments are handled pretty much the same way as likes, so once I finish likes the other shouldn't be too hard to figure out

3/7/21

* Added meeting notes from 3/2 (including kickoff meeting) and 3/4
* Met with Gabi and Jason this morning for a little over twenty minutes to get a better grasp of what data is being pulled from JSON files and how we are going to handle it
  * We found out that it looks like the social media platforms connect everything through phone number, so that will likely end up being our key (as we are assuming friends you are in contact with are added in your phone contacts, or on Facebook)  
  * Also determined we need to ask Dr. Akbas, as the customer, about his preferred method for file upload (just put the files in one location and press a button for app to do it all at once, or have to find and upload the files individually)

3/4/21

* Updated what I will be working on this semester as topics in the PBL.  
* Also spent an hour going over comments on the SRS and addressing them for it's submission today

3/2/21

* Added previous meeting notes and sprint retrospective notes to the wiki

2/23/21

Added Meeting Notes from the Standup last Thursday.  Started work on my portion of the presentation (just getting my notes together).  Also added the meeting notes for today's meeting.

2/22/21

I spent a couple hours throughout the course of the day investigating and playing around with parsing JSON files in Swift.  Swift has JSON file parsing functionality built into it, so there doesn't seem to be much reason to convert it to a CSV first.  Depending on how integration goes, it is possible that relevant data pulled from the JSON will still be written to a CSV for the sake of the algorithm, so that the work from last semester hopefully doesn't have to be redone, but again I will have to work with Gabi on that.  Either way, this should make the process fairly simple on the user's end.

2/19/21

Meet in-person with the team to go over finalizing project decisions, this way we can present on our research and how exactly we will be proceeding for the Sprint 1 Demo.  I am going to discuss how the master contact list (pulled from the user's phone) will be used to connect all of the user's contacts from the different social media platforms they use.

2/18/21

Added the meeting notes from the 11th and 16th to the wiki for reference (didn't realize I forgot to add the meeting notes from the 11th until I went to add the meeting notes from Tuesday).  Talking with team about SDD and looking over the comments and edits on there to make sure everything is as sorted out as we can get it for it's submission today.  Will download my Facebook data as a .json; also going to start looking into how to parse that in Swift.  I'll have a definitive solution worked out (even if it isn't 100% working) regarding parsing the file so I can show off my findings in the Sprint 1 demo next week.

2/16/21

Spent an hour and a half looking for a workaround for the Facebook problem but there isn't one.  We will have to look into reading and pulling data from .json files instead.

2/13/21

Spent two hours investigating Facebook API.  Found out after downloading the SDK and setting a project up in XCode that you have to have an App ID to connect to Facebook Analytics (with the Graph API), which requires registering the app via the Apple Developers program.  Going to see if there's any workaround for this.

2/11/21

Spent an hour making changes to/amending requirements in the SRS, helping get it updated for this semester.  Also added the meeting notes from Tuesday's meeting.

2/10/21

Spent an hour beginning to install Facebook API on swift and see if it will work for pulling data.  I will have to wait until Friday/this weekend when I have proper time to sit down and go through all the data I can pull with the Graph API.

2/9/21

Added the meeting notes I had for the standups on 2/2 and 2/4, also continued research on the cloud service and Facebook/Messenger API integration.  As far as Facebook goes, it has an SDK with a feature/component called the Graph API that allows you to pull all sorts of data from the account of the currently signed-in user, which includes what posts they like.  I am less certain about Messenger; you can send messages through an API with it but I cannot find anything so far on pulling data about who is being messaged and when.  Ultimately it may be possible to integrate Messenger but I am not certain.

2/6/21

Spent a couple hours researching the potential for using a cloud service to pull local user data (call/text) and seeing if that would be feasible at all this semester, or if we should completely devote our energy to the API integration instead.  So far what I'm finding mostly just confirms what I found last semester.  It may be possible but at this point it might be more worthwhile to invest in the API's integration, which we know will work.

2/4/21

Spent about half-an-hour adding the tasks I will be working on this semester to the PBL/Zenhub, as well as cleaning up the old tasks still left in the PBL from last semester.

1/24/21

Met with team for a little under an hour to start getting a general idea of our goals/intentions for the project this semester.  We each pitched in our ideas and thoughts on the project and what we could approach Dr. Akbas with in the coming week regarding tasks/PBL setup.

***
12/6/20

After three hours today I finally found a tool to export the call history log from an iTunes backup to a csv file, and I shared it with Gabi, who is going to use her knowledge of reading from csv files to pull the necessary data.  In the meantime I am still looking for a tool to get message history but my efforts have been fruitless so far.  It turns out a lot of these tools online, especially on GitHub, no longer work after changes Apple made to how the data is stored in iTunes backups a couple years ago, and many have not been updated since.  Once again, Apple's stringent privacy policy changes have changed how the project will have to be approached in the future.  I am already planning to spend some time over the break researching for a better solution to this to implement next semester, as this whole ordeal has been very frustrating.

Our team also had a meeting for about 45 minutes going over what still needs to be done over the next couple of days.  We set a deadline for ourselves; at 5 PM on Tuesday we call the project done regardless of what work might remain, so that we can put the presentation together and prep for the demo the following morning.

12/4/20

Spent about two hours today looking for a way to export messages and calls/Facetime data logs as csv files from an iTunes backup.  This is continuing to be far more difficult than I imagined, as many solutions I've looked at online in the vein of 'free' tools won't export all of the log history unless you pay for the service, or they won't export to a csv (one only exported to a text file which is more hassle than it's worth).  I am going to start looking into repositories on GitHub, with hopes of finding a Python tool or something similar to extract the data.

11/30/30

Like most everyone else in the group, I took some time off over Thanksgiving break and jumped back in to things with the start of the week.  Today I started with a little work on the project and starting back up on my code for reading from a csv, but 99% of my time spent working on the project today was finishing up the documentation due (SRS, SDS, and Test Plan).  I spent half an hour going over comments left on the documents, then our group had a two-and-a-half hour-long meeting making changes, adjustments, adding in missed sections, and so on.  We also went through our engineering notebooks to help flesh out the revision histories properly, and cleaned up the Scrum Board.  I prioritized work on the Test Plan and SDS, helping further define test cases and transcribing the written diagrams to digital format, respectively.  I spent another hour or so after our meeting continuing to clean up the documents, make some more amendments to the documents and helping my teammates get them ready for submission.

11/24/20

Daily Standup Briefing: I spent two hours this morning continuing to narrow down the choice of potential programs to use for data extraction from the iTunes backups, and I am looking at several different potential options now.  I also updated the meeting notes.

11/19/20

Daily Standup Briefing: Not much accomplished as I spent virtually all day Wednesday taking exams.  This morning I spent about an hour spending some more time looking at programs (specifically started looking at open source projects on Github) to see about extracting this data.  Spent a lot of that time getting Python set up on my Mac.

11/17/20

Daily Standup Briefing: We will be able to use a program on the user's computer to take an iTunes backup and create a .csv containing message history data.  The next step will be looking into making sure that csv is properly formatted, can be read, how to import it into the app, etc.  This will allow the rest of the app to stay as-is at least for the rest of this semester, without changing goals/priorities of the project.  I also updated the meeting notes for the most recent two Standup Meetings.

11/13/20

As a group we have determined that for now we will have to use an external tool for taking the iTunes backup the user creates and creating a csv file that has the message history logs.  I spent two hours trying different tools out, as well as looking at potentially open-source options on Github we might be able to take and adapt for ourselves.

11/12/20

Daily Standup Briefing: Research shows that you cannot grab iOS messaging/call/FaceTime history from within the phone/application itself, Apple privacy reasons makes that impossible.  However there may be alternatives with external API's and cloud computing that may make this a possibility using iTunes backups, which can be accessed and read by third-party programs (as best I can tell so far).  The end result is that at least for this semester, the application will probably only be able to read from sample data that we feed it.

11/11/20

I spent a solid 3+ hours today trying to figure out how to mark when the user engages in text/call/FaceTime with one of their contacts, however because of Apple's Privacy Policies it would appear that you cannot read these files, you can't even log when one is received (even if you don't need to read the contents) outside of the Xcode sandbox.  It is possible there may be some sort of "workaround" for our app's purposes at least with messaging to tell when a message has been sent using the iMessage Apps' Messages API (not that we could ever confirm that the message was actually received by the recipient).  As for calls and FaceTime, I have not really scratched the surface of that yet.  I have also found the alternative may be that this data can be obtained from iTunes backup files instead of directly within the app/phone itself (I have found that there are some apps that use iTunes backups though I don't know the procedure they use for this yet); there is the "ricloud API" which claims to allow access to call and message history.  They have a Python library that is available on Github at: https://github.com/reincubate/ricloud.  We could potentially go this route but it would require full cloud computing to be set up to work with the app. There is also the potential of requiring users the to use the app as a messaging app (like Whatsapp or GroupMe for example), but I think that would be more of a last-resort option because it would require a complete retooling of the application.

11/10/20

Daily Standup Briefing: I have help contributed to the Test Plan V1, specifically with test cases and making risk assessments.  Also, on Sunday I spent some more time researching pulling communication data and I see that Apple is very particular about how that is done.  I have set aside plenty of time tomorrow, Wednesday, to properly research this and should have potential solutions ready for Thursday.

11/9/20

I finished up my portion of work on the Test Plan V1, as well as helping with Lizzy's test cases.  The team had another meeting to make some final decisions so the document would be completed and ready for submission tomorrow afternoon.

11/8/20

The team had it's first of two meetings to go over the Test Plan V1 submission.  I helped work on filling it out and added a summary to meeting notes.  I also spent half an hour really starting to dig into pulling communication data and as Jason had mentioned several weeks ago, it does seem Apple is very particular about how that data is pulled and handled and what can be done with it.  I've set aside several hours on Wednesday so that I can have a proper research session into solutions for this, and will hopefully come up with something.

11/5/20

Daily Standup Briefing: I've begun research for the data collection of contact communication today, and I organized the Sprint 3 Backlog.  Also updated Meeting notes for the standup.

11/4/20

Added meeting notes for the daily standup from yesterday.  I also updated the Scrum board and set up the Sprint 3 Backlog for everyone based on the scenarios the group established in the previous couple of meetings.

11/3/20

Daily Standup Briefing: After going over tasks with the group, we divided up work before our standup meeting with Dr. Akbas.  I will be working on implementing the block numbers feature (with Gardar), and pulling communication data (calls/texts/facetime).

10/29/20

We had our Sprint 2 Demo, in which I presented an overview of what was accomplished last sprint and what I accomplished this sprint.

10/28/20

Continued work on making amendments to SRS documentation, addressing comments from Dr. Akbas and any other issues/concerns presented by the group.  That took about an hour.  Spent another hour and a half researching the Apple Developer Guidelines to address in the Applicable Standards section (1.2) of the SRS, as suggested by Dr. Akbas.  Participated in another team meeting to go over group progress before the demo tomorrow.

10/27/20

Daily Standup Briefing: Finished work on basic contact pulling and displaying project code, now just need to help integrate into main project.

Attended a team meeting to go over more Sprint 2 Demo preparations, spent a cumulative hour continuing to get my project on Github which is giving me way more trouble than it should (I sent my project files to Gardar separately), and started helping Gardar try and get my code integrated into the main project.  Updated meeting notes.

10/26/20

While trying to upload my code to a branch off main in the repo, I messed up and spent an hour and a half recovering/rebuilding my project files.  Team had a 30 minute meeting going over integration; plans have been made on who is doing what so that we will be comfortably ready for the demo on Thursday.

10/23/20

Spent two hours getting the code for pulling and displaying contacts polished up, and added comments as best I could to explain how it works.

10/22/20

Standup Briefing: Not as much accomplished as I would have liked between today and Tuesday, just continued some work on the contacts project.  Tomorrow and this weekend, especially Sunday, I will have plenty of time to finish it up, connect what I have on a separate branch to the github, and then I will probably need to work with Gabi/Gardar to see how it might be connected to the rest of the project.  Updated Meeting Notes page.

10/21/20

Spent an hour continuing work on contact pulling code.

10/20/20

Standup Briefing: I have begun connecting the Xcode for pulling contacts from the phone to a UI so that it can make a list of all contacts on the phone for the user to look at.  Updated Meeting Notes page.

10/19/20

Started work on displaying list of contacts visually (in the UI) for the user.  Right now I am just setting it up to pull all available contacts and display them, but the plan is that this method/class will be adapted to display any specified selection of contact names (whether it be circles, blocked numbers, etc.) for the user to view.

10/15/20

The rough code project I have can now pull contact names from the user's phone.  It will likely need to be tweaked more before it can be integrated with the rest of the app.  I still need to figure out how to get it connected to UI, and from there I need to get it uploaded on it's on branch in the Github so I can help Gabi and/or Gardar with connecting it to the rest of the project.

10/12/20

Continued development work on project.  Almost finished skeleton code for pulling contact names from the Phone's contact list.

10/7/20

Started a project in Xcode to begin learning how it works/how to use it.  Going to make a mock-up program that uses the sample code provided on the Apple Developer website for navigating the Contacts framework.  By the end of the week/weekend I hope gotten it running in some capacity, even if it's just code for pulling a single contact name.  Also added meeting notes for a group meeting on the topic of organizing the Sprint 2 Backlog and creating the scenario for our Sprint 2 Demo.

10/5/20

Added meeting notes for a Sprint 2 Pre-Planning meeting the group held.

10/1/20

Filled out section 1.2 of SDS V1, and submitted the document to the repo. Adding meeting notes for the Sprint 1 Demo.

9/28/20

Did more digging into Xcode/Swift, their distinction, and how to pull contact information from the user's contacts for use in an application.  I learned the distinction between Xcode and Swift (Xcode is the IDE and can _use_ Swift, which is the actual programming language).  Swift has functionality built into it for accessing Contacts information, no special API is needed.  Specifically, because we are only reading from Contacts and not editing it, the library is already optimized for thread-safe, read-only usage, which is good security-wise.  The Apple Developer website actually has sample code provided for navigating the Contacts framework, including fetching and formatting information pulled.  I also learned from it that as far as privacy/security goes, you must declare intent to access Contacts in the app through use of "NSContactsUsageDescription."

NSContactsUsageDescription is what is called a Cocoa Key.  It must be included, and will handle automatically creating the pop-up/notification that prompts the user to allow the app access to the contact info on the device; until then all access is blocked.  Cocoa Keys, identified by the NS prefix, are used to specify the reason for why you need you application to be granted permission to access various services and other devices.  The string entered here is what will be displayed on the pop-up to the user when the device requests permission to access contacts.  These exist for many of the other libraries our app will need access to as well, so down the road I will be coming back here when other doing research and putting together permissions for the other services.  This key will need to be included in a Info.plist file, otherwise it will crash when trying to access the data.

Added meeting notes.

9/25/20

Polished up remaining sections of the SRS V1 and helped submit the document to the repository.

9/24/20

Added meeting notes to wiki page.  Worked on more SRS documentation, specifically sections 3.7, 3.8, and 3.9.

9/22/20

Created Engineering Notebook, and created a Meeting Notes page.  Added notes from the meeting today.

9/18/20

Finished installing and booting macOS VM, created an Apple ID to log-in with.  Started preliminary research on API's for pulling data from Contacts on a mobile Apple device.  Next time I work on the project I will add to the SRS (specifically to sections 2.4, 2.5, 3, 3.1, 3.2, 3.8, and 3.9), as well as provide a concrete API/method for pulling Contacts data on iOS.

9/17/20

Created an Apple macOS virtual machine (VM) environment on my computer, for future programming use (as I do not have a Mac).

9/15/20

Added stories to PBL: "User/Security Permissions" and "Pull List of Contacts and Message Data" epics, as well as all stories belonging to those.