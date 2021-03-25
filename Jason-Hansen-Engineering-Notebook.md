**3/25/20201 - Sprint 2 Demo**
* Small tweaks and clean up
<details>
  <summary> Swifter/Twitter demo (click to expand)</summary>

![](https://imgur.com/nWjmPyb.gif)

</details>

**3/23/2021 - Reduce requests and remove extra code**
* Removed the need to lookup both users in message history, only search for the user not using the app
* Does add one request with new function verifyCredentials to get the app users ID
* Removing code related to the original swifter demo (timeline fetching, displaying timeline to user, extra views not needed, extra imports etc)
* Small issues with order of operations again, messages were comparing to user ID from verifyCredentials before user ID was given back

**3/20/2021 - Formatting and testing**
* Direct messages groups are ignored
* Shared format with group to ensure formatting is similar to the work with Facebook
* Started conversion of messages timestamp, currently off by a few months and many years

**3/19/2021 - Using extra twitter users**
* Created new test specific user to create DM history with 2 different names
* Pulling messages and favorites with trouble seeing data pulled
* Each username is creating an extra request for user objects
* Messages: Sent by _, Sent to _, Time _. (Unix time)
* Favorites: Original poster _, Time _. (Own format date timestamp)

**3/18/2021 - JSON parse with Swifter**
* Using print outs of messages and user objects and favorites with jsonviewer.stack.hu, able to see exact structure easily
* Started loops for information gathering, running into problems with order of operation (prints out data before data is pulled/filled within array)
* Swifter version relies on if let (variable name) { do stuff } which happens at different times compared to print outs. Some order of operations involved.

**3/14/2021 - JSON parse tests**
* Attempted using Swift based solutions (strict, needs to know exact JSON format)
* Looked into Swifter's solution and pulled screennames from favorites

**3/11/2021 - Started Swifter Favorites Testing**
* Print out whole JSON similar to start of direct messages
* Decided to finish favorites before messages because screennames and names are included

**3/7/2021 - Swifter Function Tests**
* Compare the use of swifter functions with own twitter account ID scrubbed from messages JSON
* lookupUsers vs showUser vs searchUsers

**3/4/2021 - Standup Meeting**
* Twitter Dev Portal research on Usernames/IDs
* Compare swifter functions

**2/25/2021 - Sprint 1 Demo**

**2/23/2021 - Standup Meeting**
* Got Twitters data dump to compare to messages pulled from API. They are the exact same structure.

**2/22/2021 - Swifter Twitter API work**
* Was able to workout the getDirectMessages function (gives recent messages in reverse-chronological order)
* Results in messages but no screen names, research into lookup users for getting screen names started

<details>
  <summary> JSON Print image example (click to expand)</summary>

![](https://imgur.com/5sivdFT.png)

</details>

**2/19/2021 - Team meeting**
* Begin Demo prep and see where the team is.
* After meeting was able to get authorization/authentication working for swifter demo app
> Couldn't work out messages as of yet

<details>
  <summary> Login Demo gif (click to expand)</summary>

![](https://imgur.com/xfVF01o.gif)

</details>


**2/18/2021 - Standup Meeting**
* Twitter Swifter API testing
> Got errors with depreciated code, need to look into OAuth process with twitter official development.
> Joined Twitter official API development thing to get consumer/secret keys for app to work with.
> Documentation shows support for messages, usernames, contacts etc.

**2/16/2021 - Standup Meeting**
* Facebook .zip/JSON data was returned today
* Picked up Twitter API research and got started with Swifter framework's demo project

**2/12/2021 - Got response from last semester group**
* Most data was pulled from social media websites in JSON form.
* Looked through the structure of my Instagram JSON/.zip data.

**2/11/2021 - Standup Meeting**
* API research continues
* SnapKit by snapchat is focused on posting from another app / does not have ways to read messages or lists of contacts.
* Begin data requests from multiple websites.
* Instagram returned JSON/.zip data same day.

**2/10/2021 - Contact other group about API**
* Ask about getting data through API because most API's seem to limit permissions.

**2/9/2021 - Standup Meeting**
* Researching data from API's for passive vs downloading data separately.

**2/4/2021 - Standup Meeting**
* Going Over PBL. Begin data research for Snapchat/WhatsApp.
* Signed up for Snapchat API development team thing. And twilio for whatsapp. (alternative to business api?)

**2/2/2021 - Standup Meeting + PBL**
* Switching focus off of ML and more on what data can we get "Systematic information gathering".
* Discussed PBL creation and tasks

**1/27/2021 - Semester Goals Meeting**
* Team meeting focused on working out how we move forward starting this sprint.

**1/26/2021 - Standup Meeting**
* Discussed Machine Learning and wanted outcomes for this semester. Focus on data we can get for ML to work on, based on time periods.

**1/24/2021 - Goals Meeting**
* First general team meeting to evaluate where we left last semester and goals for this semester. Preparing to discuss plans with Akbas.


### Fall Semester
<details>
  <summary> Previous Semester Content (click to expand)</summary>

**11/30/2020 - Final Documentation Work**
* Worked with team on SRS, SDS and Test plan.

**11/24/2020 - Final Standup Meeting**
* Sprint retrospective during meeting

**11/20/2020 - Fully integrated**
* Created new branch with integrated view and framework
* Needed to ensure framework was included
* Ask for visual recommendations for:
     >Colors of lines or triangle  
     >Animation Duration     
     >Animation Triggers  
     >Line size for readability    

**11/19/2020 - Standup Meeting**
* Move work on Radar Chart to actual project
* ^ Began by having most recent project branch copied

**11/17/2020 - Standup meeting**
* Report on the lack of draggable points for the chart
* Work the chart into a visual aid, rather than the input itself

**11/15/2020 - Radar chart work**
* Finish up rework with framework in separate project

**11/12/2020 - Standup meeting**
* Unable to easily use SwiftUI code
* Researched IOS Charts framework
* Begin to rework SwiftUI version with Charts framework
* In response to text information accessibility, researched and tested a iTunes backup program to retrieve text logs: iMazing

**11/10/2020 - Standup meeting**
* Researched the use of JS in XCode
* Decided on not including the JS implementation
* Watched SwiftUI tutorial to get a grasp of radar charts in XCode

**11/8/2020 - Team meeting**
* Worked with team on test plan

**11/5/2020 - Standup meeting**
* Found and worked with JavaScript implementation of a flexible Radar Chart

**11/3/2020 - Standup meeting**
* Research "stat" triangle (Radar Chart)

**10/29/2020 - Sprint 2 Demo**  


**10/27/2020 - Standup meeting**  
* Help with errors in XCode
* Found issue with file path after cloning algorithm github branch

**10/22/2020 - Standup meeting**  
* Roughly tested combining both github branches  

**10/20/2020 – Standup meeting**  
* Update engineering notebook and help Gabi with testing  

**10/15/2020 – Standup meeting**  
* Catching up on Xcode projects  
* Idea for visual representation for user to change weights from Akbas  
 
**10/08/2020 – Standup meeting**  
* Research the different ways weights will be able to affect the system and looking into how we can make a more accurate decision on what the weights will be.
* _“Do we need a maximum value/ what will that be”_

**10/07/20 - Sprint 2 PBL Refinement Meeting**
* Worked on putting specified stories into respected parts

**10/06/20 - Standup meeting**
* Planning out how the weights will shape the algorithm moving forward.
* Begin testing to see how trust values will spread

**10/5/20 - Sprint 2 Pre-Sprint Planning Meeting**
* Identify what we need for algorithm, divided it into to two sections
* Discussed our prototype algorithm
* Researched CSV read/write with Xcode

**10/1/20 – 1st Demo**
* Begin to plan out what the equation will actually look
* Plan out sprint 2 demo ideas

**9/30/2020 - SDS & Sprint 1 Pre-Demo Meeting + Algorithm Discussion**
* Document and go over algorithm research/plan
* Met with Gabi to discuss plan for algorithm and arbitrary weight ideas  
     >Refined idea around +/- quality  
     >Duration  
     >Plan to trigger surveys strategically  
     >Possibly timestamps?  

**9/29/20 - SDS V1 Meeting**
* Worked on dividing and finishing documentation

**9/29/20 - Standup meeting**
* Learning and beginning simple Xcode projects

**9/24/20- Standup meeting**
* Research ways to send user surveys to gather data such as impact (originally planned to be after most interactions)
* Closest Circle plan of ‘ranked’ people or ‘levels’ of trust
Strong, Medium, Low (5, 15, 30)

**9/22/20 - Standup meeting**
* PBL/vision refinement and discussions

**9/16/2020 – Meeting with Akbas**
* Discussed research starters and overall plan for what decisions we need to make
* Came up with some attribute ideas  
     >Positive and negative interactions  
     >Type of communication (Call, text, Facetime) with weight  
     >Call duration  
     >Emojis present in texts  

**9/15/2020 - Standup meeting**
* Algorithm Research  
     >Researched social brain topic  
     >Used Journal http://jasss.soc.surrey.ac.uk/15/1/3.html  
     >Tested and researched java implementation of journal  

</details>
