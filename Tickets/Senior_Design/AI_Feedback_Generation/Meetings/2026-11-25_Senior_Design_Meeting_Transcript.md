---
title: "Transcript: AI feedback system and December 7 presentation plan with team"
date: 2026-11-25
source: auto-transcript pasted by Matthew (names and words as transcribed, not corrected)
---

# Transcript: AI feedback system and December 7 presentation plan with team

Notes: [[2026-11-25_Senior_Design_Meeting_Notes]]

Me: Hello. I hope everyone's day is going well. 
Hanna: Hey. Hello. I'm doing good. 
Me: Good to hear. Okay. So I just wanna just talk about the meeting I had from... With doctor Jeng yesterday. So, essentially, she was she was really adamant about having you guys, like, present like, some of the AI features I've been working on. She she really wants that to be part of it. So I was just thinking about, like, how can I just, like, get that going with what we've been working on? And just coming up with couple ideas. So I made a little slide deck about what we've been what we've been working on. And how that can change and look for the next two weeks before your presentations. I personally think it'll be... It's like a simple deliverable. It should be able to be done by... Have you guys decided when you guys are doing presentation on December seventh or ninth? 
Hanna: We haven't decided, but I'm pretty sure all the groups already like, all the spots that for December 9 have been filled. Pretty sure we're just gonna do in December 7. 
Me: Okay. 
Hanna: I also I'm not sure how much we'll how much we can squeeze in, like, two weeks. Just because I don't I don't think we've done any implementation on the AI feature. Like, this 
Me: Yeah. 
Hanna: the senior design team, I think it's just been documentation so far. 
Me: Yeah. It has been 
Hanna: If I'm not wrong. 
Me: So I mean, Henry has been working on that, and Hailey has been making this the database module schema to be able to save the feedback and to be able to read it. So that at least get going. It's just now at least Henry needs to be able to just actually make the calls to this specific database. To save the feature and to pull out data. So I think that should be done at least by the end of the week. Hailey's already made a pull request for her database module. So I just need to be able to approve that. And then that should be going. And then I plan to have Cam to just update it with testing for a to add into the CI pipeline. I'm a just show, like, a little slideshow really quick. About, like, what I've been what we have so far, what could we do, and just hear what you guys think will be feasible or just, like, able to do. Because I don't know what else you guys have beyond this class, whether it be work or your class workload. So just hearing, like, if you guys think this is something we can deliver by the end of semester for... By your presentation, cool. If not, not a big deal. And here we go. Okay. Are you guys able to see my slides? 
Hanna: Yes. Yes. 
Me: Cool. Alright. So as I mentioned, right now, we currently have Hailey's modules being in the pull request at the moment. So she's able to... She made a DB to be able to save your... Save a specific student's feedback over a whole week. And then we have Cam who's already started on the CI pipeline for the whole project. So every time we make a verge into main, it'll be checking all the tests we have to make sure there's no regression. And that everything's working smoothly and there's nothing that's, like, breaking from the previous features we have. And then in general, we have all the health metrics between the call list being saved each day throughout for... Into the Firebase. So that's accessible right now. And then right now, like I mentioned, so what we're working on is just Henry still has his route being worked out for for the coaching feedback system for selected students, and I think it's an app info page. What I plan to do is talk with Chris about, like, advice on how should we be prompting Claude to look at the feedback for... Or looking at the health metrics of this... The... Whatever has been collected. So at the moment, I just have it looking... Just giving, like, a generic feedback based off what's been recorded whether it's through the sleep data, heart rate data throughout the day, workouts if that's applicable, if the user actually were recorded their workouts. And then I'm currently... Hannah, I mentioned that if you could be looking to user stories, And then I'm planning to have Hailey reach out to you about, like, how we can change as I'm fine tuning the the feedback system from the SmartTuxo app. I was thinking we can also do that, the same thing for the coaching dashboard to be... Once you're able to generate feedback, At least for now, Henry is just going with the generic template of just, like, general feedback based off of whatever was recorded. And then after the meeting with Chris, I plan to, like, just fine tune it. So how the feedback works today is, like, it's being... All the health metrics are being collected on the watch. Then it goes through the phone It gets saved into the Firebase. It has all the rules and settings that it's supposed to be looking for. The cloud writes the feedback, and then it's saved into the database as well. So we have, like, the headline showcasing, like, what the main thing that it gets off the readings or the health metrics that's been collected. He gives some signals. And it gives... It tells the users, like, what they should be focusing on. So for... To go more in-depth on what that looks like, Claw... I set it up how Claw would be looking at your total sleep, your deep sleep, how long you've been awake, during your sleep time, get an idea of, like, how your sleep efficiency is, and it compares your heart rate between when you wake up and the previous day. So right now, I just kind of, like, set basic rules. So, like, if a batch sleep would be if you sleep less than six hours, Deep sleep would be bad if you have it for less than sixty minutes. While your sleep is less than seventy minutes, If you have fragmented sleeves, whether you wake up to go to the bathroom or whether you just wake up in general throughout your sleep. So if you have that for more than, like, thirty minutes, I just bark as bad. If your resting heart rates changes more than five, that's another implication. And then just seeing your resting heart rate changing between three to five and just getting an idea of, like, how hard your workout is. And that'll, like, give and give Claude, like, an idea of, like, how should you be generating the feedback So for an example, I have here for, like, a selected day of mine. Let's see. So here, I have a, like, a real health day recorder. Right? So it shows that it's left for seven and a half hours. But I was awake during... For about forty minutes during the night. With a total of, like, fifty six minutes of deep sleep. And later on the day, I did, like, a twelve minute hard run. So it notices that my overall sleep was not under six hours. But since my deep sleep was under sixty minutes, but the total being over seven hours, it doesn't lead with like, saying that for the headline. It shows that I also was awake over thirty minutes, so I had fragmented sleep. Pretty bad. What it doesn't know is that, like, I was, like, getting woken up by, like, the cats or my alarm. So that was, like, making it more fragmented. It wasn't because, like, I just couldn't sleep. I had something else, like, just wake me up in general. So, yeah, so that's how it's getting its ideas. So right now, I'm just trying to figure out how to fine tune the roles to make it better And me go to the next slide. So right now, we have, like, the athlete app, the Smart Textile app, where he just looks at the specific athlete's generates the feedback to them, whereas the coaching card is looking through, like, the seven days of whatever is being collected from the user. It's outputting, like, the whole goal. But it's to get an idea of, like, what their trending looks like for their health was looking throughout the seven days. So it's the point of the performance summary is to, like, showcase, like, how is the athletes doing throughout the week. He gives, like, a single paragraph, a picture about the seven days what it's been looking like. It can help make a decision for the athlete whether they should be continuing on as they are. Should they be holding back? It just gives them an idea about what their performance up And for the key insights, it lists about, like, a pattern of, like, what's been going on. It gets an idea of, like, whether they're harassing heart rate, staying consistent, if their sleep is going to be the same. And then list, like, little key signals about, like, whether their averages are... Or how their averages are overall trending. And then finally, for the for needs action, it just... It helps the coach. Like, what should the coach look like? What can it be? Like, what... We're just giving them advice overall. So those are, like, the two difference between the Smart Textile app where else... This is just looking for a specific day for the athletes. Where else the coach's car is looking through for, like, trends and seeing, like, how are they going throughout their weeks. So at the moment, I signed Hannah to come up with the user stories on when we should not be able to have the coach feedback to be generating the best AI feedback. So, like, currently, we're just coming up with, like, user stories on one they should and should not And based on if they should, able to generate the feedback. Maybe we can just give them a message like, okay. This is alright. But if this is something we should not be, like, generating feedback, like, let's say, if they didn't wear their watch, or whether they are missing their sleep data, Maybe that could be something that, like, we say, no. This is not enough. It's sufficient amount of data collected. We should not be able to generate. Just, like, leave a message to let them... The user know that they're not allowed to make that feedback. So over this week, I plan to be talking with Chris about, like, I'm planning to give him my health metrics that was collected between me and Carlos. We will look at, like, specific days on when we worked out. So that we can generate a feedback and get his input about, like, is this something he would follow? Is this something that looks correct? And then I'm planning to, like, ask him, like, more in details, like, how does what were the, like, ideal recovery look like for sleep So as I mentioned, I put it, like, if you have less than sixty minutes or six hours of sleep, it'll just be indicator that, like, you're not recovering well. I just put random numbers I don't know if that's, like, true or not, so I just need to hit or I just need to look into, like, how can I figure out what will be really good sleep and, like, how? What will be the optimal for recovery for, like, your deep sleep or or, like, getting an idea of, like, how much of a difference of your heart rate is showing. So throughout... Between one and other, if there's any between that, So I'm planning to ask him about, like, just feedback on, like, how I'm going about with the feedback. For the select students health metrics for the week and the single day for the student athletes. So I plan to work on getting a better idea of, like, how we can train Clot to, like, get better feedback based on your health metrics. So yeah, in general, like, we wouldn't want to have the coaches be repeating calls every single time. And then one bad call is, like, a waste of money in general. So what I'm planning to do for this week is just review. Let's see. Hailey's pull request. I plan to go with Cam about more... How we can start adding test coverages for her module. I need to loop back with Henry to see where he's at for making the coach cards and actually implementing the the AI feature to be able to save into the Fed Firebase database that Hailey made and to be able to generate actual feedback. So that part, he's just going to build that generic template. And then once he's done with that, we'll move over with Hailey to be able to work on that fine tuning to be able to get that more precise feedback. So maybe that can be, like... We can show, like, a before and after of how kind of a feedback has been created. So, Hannah, I would still like you to on, like, guardrails user stories, so we can just come up with that. To get an idea of when we should block the AI feature to be generated. So we'll look into that. And once we're able to do the user source for that, then we can, like, work on implementing the actual code once we documented all the use cases. And then... Yeah. So I think we can do that for, like, the next two weeks. The one thing I also wanna if you have time, Esmeralda, So one thing I was thinking about as you're working on the the roster for the coaches or I forget what specifically... What you're working on, but it it is with the roster Correct? 
Esmeralda C Munoz: Yes. So, actually, it was with, connecting the team roster to the Firebase, but that's already done. I finished yesterday. So 
Me: Okay. 
Esmeralda C Munoz: I can work on the next thing. But I, did already submit a request. I, I connected the 
Me: Alright. 
Esmeralda C Munoz: team roster in the team builder to the Firebase. 
Me: Okay. 
Esmeralda C Munoz: Yeah. 
Me: Alright. And are you working on anything else, or is that the last thing that Carlos had you work on? 
Esmeralda C Munoz: That's the last thing he had me work on. Yeah. So next to the 
Me: Okay. 
Esmeralda C Munoz: lamenting, the AI feature or whatever you wanna assign to me, could start working on. 
Me: Okay. So that's why I was thinking with the AI feature for this. So, like, as you have as you work on the roster, what I'm thinking about is, like, think on another page, you're able to, like, see, like, all the coaches roster outline or, like, who who's on their team. So maybe we can work on, like, getting, like, the... Like, AI feedback based off of all the the athletes on the roster. So at least for now, it's just going to be me and Carlos. So I plan to, like, have the... Whatever coach account you've been working on, maybe even make a new one. Where we add me and Carlos on the roster. So one of the things we're planning... Or I'm planning to do with him is, we both record, like, a run or maybe three runs for a whole week. And then we can, like, figure out or look into, like, how would the AI feature what kind of feedback would we get, like, based off at least for two players so we can get, like, a gauge of, like, how this process works and what it looks like So that's what I'm what I'm thinking about just implementing for your side for the roster. About, like, getting, like, a whole team's insights generated in one. So that's one thing I still I wanna look into about, like, how I can, like, get that pathway for you. And then talk about with Carlos on what he thinks about that. And then I believe in the home page, you're able to see, like, like, the roster of your your your student athletes. Correct? And it shows, like, maybe we can have one feature where it's... We're we're able to list all the people that needs, like, the specific attention because on... If... For the for the feedback that Henry's working on, it'll give, like, a warning or, like, it'll give, like, a suggestion that this is... The student needs like, extra looking into. So I believe in the home page for the coaches roster, they are able to see, like, which students, like, statuses are for the day or the week is. I'll be looking more into that. But, yeah, overall, I would like you to be working on like, coming up with, like, feedback for, like, all the athletes of the coaches roster. So that's something I'll plan to work on making a ticket for for now. And then I'll loop in with Carlos to make sure this is, like, good. 
Esmeralda C Munoz: Yeah. Okay. Got it. So would you want me to 
Me: You know? 
Esmeralda C Munoz: work on, like, adding it to the existing team roster, a section 
Me: Yeah. 
Esmeralda C Munoz: like, next to each player's name that would in the future, show whatever whatever their current condition is based off of the the AI generated feedback for each player. 
Me: I think that would be a good start. Let me just, like, look at your actual branch first. 
Esmeralda C Munoz: Okay. Yeah. Okay. 
Me: Just so I can have, like, a better idea and then talk with Carlos. 
Esmeralda C Munoz: Okay. 
Me: I'll help you... I'll have, like, a more direct pathway of, like, how it should be going towards. So... Yeah. So that's that's much there where I am at. Again, I don't know what your guys' schedule is for the next like, two weeks or even for this week. I'm assuming you guys are busy with family and friends or whatever. But overall, I think this is something we can we can come up with or, like, finish by the time you guys need to present. So, like, just her reiterate, Cam, you'll be in charge of, like, testing all these features. So for our first phase, we'll be working with Hailey's module to make sure her database is schema and everything is working correctly. So we'll work on that. Once Henry is done with his portion, we'll review testing that and then we'll update testing for the AI feedback once Hailey finishes the fine tuning in a week or so. And then we also will be covering Hannah's... Hannah, you'll be as you work on the user stories, once you finish, like, once we finish out gathering, like, all the use cases, we can start looking to how we're going to implement and develop the guardrail up upon Henry's, like, feature, what he's been working on for the AI feedback. And then Cam, once she's done with that, we begin more testing with that. And then for Esmeralda as well, we'll be covering her test cases once she finishes her feature about, like, the roster, like, overall team. Feedback. And then, as well, that you're just working on, like, creating the actual feedback for the coaches team based off the roster. Then I'll look into what else could we be adding into for the feature. Into that? But... Yeah. So is there any questions? I hope I was 
Hanna: You've been 
Me: Clear. Hope you guys have a good understanding. 
Hanna: yeah. I think you've been really clear. I just have a couple 
Me: Yeah. 
Hanna: questions. 
Me: Sure. 
Hanna: Just to confirm. Like, I wanna know what our final deliverable will be. Like, something like act... I don't know how to word it, but, like, actually written it out because I feel like a lot of the work we've been doing has been testing. Or documentation. 
Me: Mhmm. 
Hanna: And the only person I see that's, like, been implementing a new feature with, like, actual code, I believe, is Henry. So at least for me, I know when we're going to present and do our demo, I'm a little I'm... I don't really... I'm not sure of what we're gonna demo, and I'm not sure of what I'm gonna say because for me, personally, I've been fixing the homepage. I've been fixing stuff, but I haven't worked on a new feature at all. 
Me: Yeah. 
Hanna: So I know I'm gonna get marked down just because I haven't worked on a feature. 
Me: Okay. 
Hanna: And, like, documentation is, like, 
Me: Alright. 
Hanna: like, documentation is good. But gonna do a git report and the report is gonna be based on 
Me: Yeah. 
Hanna: our commits. 
Me: Okay. 
Hanna: Stuff like that. Yes. 
Me: Sure. I got you. Okay. 
Hanna: So I wonder what our final deliverable will be. 
Me: Mhmm. Go on. 
Hanna: On December 7 when we do our demo. 
Me: Okay. Was there someone else that was seeing Or 
Esmeralda C Munoz: I do have a question. 
Me: I do have a. Okay. 
Esmeralda C Munoz: For my portion specifically, the feedback that you want me to focus on generating, would that be towards the roster? Like, suggestions for what like, what starters the coach should have or, like, what specifically what type of feedback do you want me to... Would be, like, prioritized? For the the team roster. 
Me: Think we, that should... Again, I think we should just keep it basic for now. 
Them: Okay. 
Me: Just so we could have something, like, deliverable. So, like, it's like... I was thinking we can lay the foundation, like, we'll see, like, basic things like let's say, realistically, I wanna try to have me and Carlos' health metrics in that roster So the things I would like you to, like, look into for generating feedback is just, like, how is sleeping doing for the team? Because sleep, that determines your recovery for for that day. So 
Them: Yeah. 
Me: We can, like, look into that. I'm planning to do... What I'm planning to do specifically is going 
Them: Okay. 
Me: To be running at least three times for the week. So you'll be able to hopefully see, like, a trend of my heart rate and my b o two max. And maybe you'll be able to see, like, me improving throughout the day and then you're able to, like, generate, like, feedback based off of that. 
Them: Okay. 
Me: So that's that's what I'm hoping for for that. 
Them: Yeah. 
Me: Hello, doctor Jang. I was just talking about what we talked about last night, how you would like to have the team to have some deliverables of AI feature for their presentation. So last night, I was just working on just thinking about overall for the project, how... Where they're at, and what they could be realistically outputting by the time they need to present. 
XUNFEI JIANG: Hey, K. And, actually, I would like to check with the senior design team if you would be able to present your work on Monday. December 7, 
Esmeralda C Munoz: Professor I believe we will, but we did have 
XUNFEI JIANG: a question. Mhmm. In terms of... Since 
Esmeralda C Munoz: we happen to get started on this... On the Boreclo platform, which was already well established. So our primary focus was was updating existing 
XUNFEI JIANG: features Mhmm. Is that something that we 
Esmeralda C Munoz: would lose points on, since we didn't have to build a lot of new features since, the Oracle team wanted us to focus on making sure that we finalize existing features. Is it okay if we're presenting the existing features that we worked on? 
XUNFEI JIANG: I will suggest a present what you added to the system For example, the user profile information, you're including head, k, weight, for those information. So how user would be able to interact with your system to provide those information And, I think I also asked that in your user requirements So since the coaching dashboard is designed for the coach or trainers, And in terms of retrieve those information, should the user provide the information from the smart textile mobile application or the coaching dashboard should enable the coaches. To add those information if they have, like, regular measurements of those. 
Esmeralda C Munoz: Okay. Got it. But for Boracol's specifically, we didn't... If we didn't necessarily add new features because the existing ones, we just modified the existing features and, finalized or helped finalize those features. So is it okay if that's what we're presenting? Because that's what we've been, 
XUNFEI JIANG: primarily on. So present what you worked on as in in terms of the request you could also mention. So those are the new requirements the team per as in... These are also documented in your software's system requirements. And what's your design. So you can show to UI design and also show to maybe some logics or to approach that key feature was designed. If I used the weight hierarchy, for example, so what is your design? You can present the UI, how user would be able to input those those information, and also what is the logic gate for retrieve those information and presents them to the user in... For example, individual profile... Not the user profile. The isolating for page, and, k, how those information will be presented in the team inside page. 
Esmeralda C Munoz: Okay. Got it. Thank you. I wanted to ask what 
XUNFEI JIANG: hi, professor. I wanted to ask what our what are our expected deliverables 
Them: When we present? 
XUNFEI JIANG: Like, what do you want us the AI and SASK. As in you could present, example, give us some simple data. What would be the response from the the Cloud AI? It's that Cloud AI you're using? 
Hanna: Or Yeah. 
Me: Yes. Claudia. 
Hanna: Was that something Henry was working on? Matthew? I'm not totally sure. 
Me: Yes. He was making, like, the generic template of, like, the basic feedback, what it will look like for the selected student athlete over a week. And then that's where I'm having Hailey working on As I meet with Chris later on the week, I'm planning to fine tune to be able to, like, figure out, like, when he's looking at the health metric... Or health metrics 
Them: I see. Yeah. 
Me: How can, like, again, like I mentioned, currently, like, if you're sleeping less than six hours, 
Them: Yeah. 
Me: It'll note to itself that this is not really good or whether if you have less than sixty minutes of deep sleep, 
Hanna: Sleep. 
Me: So that's 
Hanna: I think that's where I got confused because original AI team was me, Esmeralda, and Hailey. And then yeah, me and Esmeralda haven't done anything in regards to that. I'm starting the documentation this week, but I think that's where the confusion is. And my second question to the professor, I... Is, like, documentation sufficient? 
Me: Gotcha. 
Hanna: As a deliverable? 
XUNFEI JIANG: Because Oh, so as you mentioned that, k, what documentation you worked on? So may I ask... When you talk about, k, you are working on the documentation, what is the 
Hanna: documentation for? For example, I got assigned the Oracle team to do, like, user stories 
XUNFEI JIANG: to guardrail against the code that Henry implemented. Yeah. As in this, there is something that key. Your work. You can present that key as your your tasks. And, also, you can show, k, how many different stories and what those stories are. 
Hanna: Okay. Sounds good. 
XUNFEI JIANG: And that's... The AI team, I talked with Matthew yesterday. So we already have the the simple data from at least the three person, Carlos, Matthew, and there's another one, Also in the broker team, the data with us. We had also had some data from two previous teammates So given this different type of... Was a different person's data, we can use AI tool, k, fix the user user, k, health metric data and see how AI will respond so we can show this key as a demonstration of the AI feature. And if we're able to present, k, those information in the user's interface, that will be great. But if not, I think you can still show this key. Progress in terms of the AI feature and the commissions asking. The team is working on... K. Those AI features presented. To the users through the user interface. 
Esmeralda C Munoz: Okay. Thank you. So just to clarify, if we have not completely implemented the AI feature because it might be a bigger, 
XUNFEI JIANG: Mhmm. A bigger feature. 
Esmeralda C Munoz: We can, show what we already have proposed for the future. 
XUNFEI JIANG: Yeah. So as soon we have the requirements, we can type out what you propose 
Esmeralda C Munoz: to work on. And s and k. 
XUNFEI JIANG: Hannah could explain for these AI features. What be the user story looks like? And, k, what the team has worked on for which user story what is the current status. You have already finished it, and you can explain it because of any reasons. K. There were delays, k, according to your previous timeline, 
Esmeralda C Munoz: this is what the team is 
XUNFEI JIANG: planning to work on. In the foreign sprint or in the foreign semester. 
Esmeralda C Munoz: Okay. Perfect. Thank you. 
XUNFEI JIANG: Bye. So as in similar for the other teams, I noticed here there might be some adjustments k? In the role of each member and also your responsibility. So present what you have worked on. 
Hanna: Okay. Sounds Does anyone have any questions for the professor? 
XUNFEI JIANG: Okay. So Okay. So then I'd like to check if you are confident to present on Monday. December 7, 
Hanna: That's fine with me. 
XUNFEI JIANG: And so you have around one half week. 
Esmeralda C Munoz: Okay. Thank you. Okay. 
XUNFEI JIANG: So now I will add your team to Monday's presentation list. And if there is no question, I'm going to leave the breakout room. 
Hanna: Okay. Thank you, professor. Yeah. You're welcome. 
Esmeralda C Munoz: Thank you. Thank you. 
Me: Alright. Cool. December 7. Deliverables. Should be made I I I I still think it's reasonable timeline Me, personally, I this is what I've been working on for the coaching or for the SmartTouch lab, and that took me about two weeks. Just on my own. So spread about with, like, four people. I figured I'll be doable too so you guys are able to showcase it and learn how this works. So, again, I just wanna reiterate at least for this week, Hannah, if you can work on the user stories. So by the time when we come back, maybe on Monday, I can join you guys' class again so we can review that I'll also be working on the user stories myself. So I can implement the same thing into the Smart Textile app. Let's see. It says Cam will be just be working on testing Hailey, I will plan to be work... I'll do your... I'll merge your pull request on the Firebase module. And then I'll make sure to circle back with Henry. Hopefully, he can have that finished by Monday about, like, implementing the feedback system so that you're able to record and generate feedback of a specific athlete and save into the database. As Meralda, I'll look more into getting a better idea and just, like, getting a pathway so how you can start beginning to implement the AI feature too. And then, yeah, I think that's that's where I'm now. Again, I hope I would be clear Is there any questions that you guys have? 
Haley Kenney: Yeah. So right now, while I'm waiting for you to do the pull request and Henry to do his part. Is there anything that I could be doing in the meantime? Like, to help 
Me: If you can help 
Them: Stories 
Me: Yeah, if you can help Hannah as well with the user stories, 
Haley Kenney: Okay. 
Me: You can look into that. I plan to show you the documentation of how I have the AI feedback being generated with all, like, the signals and how it's set up. So I'll just, like, fix up my documentation, push them to GitHub, and I'll show you the link so you can review it so you can, like, get an idea of how this works. And then how you can see what you can carry over when you update the AI feedback after Henry's done. So you can, like, start on working on the the handoff once he's done. 
Haley Kenney: Okay. 
Me: Okay. 
Haley Kenney: Thank you. 
Me: So, yeah, I think that's that's it for now. Zach, I hope you'll be doing good with the... I believe you're working on the invitations So I hope that 
Zachary Bayles: Yeah. It'll be good. 
Me: Is alright. And and then Jamie, I'm to be frank, I I don't really know what you're working on. But if you feel like if you're worried about, like, whether 'll get docked because your work is not as much, I can also look into, like, what we can also potentially do from our AI feedback system. But yeah. Alright. Cool. Well, I guess that's it for me. I'll just make sure to reach out to Henry and see where he's at. And then yeah, I'll probably circle back around Friday at least to just leave a message to you guys, see where you're at, you know, what's needed. And just to make sure that we're on track to be able to, like, give you guys enough time to review what you worked on before you guys start presenting it on December 7. 
Esmeralda C Munoz: Sorry, Matthew. I have one more question. 
Me: Alright. Yes? 
Esmeralda C Munoz: Which page will this AI feature be on? 
Me: That's what I 
Esmeralda C Munoz: The front end? 
Me: That's what I'm I'm thinking about. Either it's going to be in the home page 
Esmeralda C Munoz: Mhmm. 
Me: Or I believe there's another page where it shows a list of all the p... The coaches roster with all their 
Them: Yeah. 
Me: Athletes, and I think there's, like, a heart rate page or... I forget which page. So I'm thinking about one one of those or both of those. 
Esmeralda C Munoz: Uh-huh. 
Me: That's something I need to just configure with Carlos first. And I also need to look into your your branch just so I can, like, visually see, like, determine where would it be better or if it'll be yeah, to just implement above pages. 
Them: I think 
Me: So let me circle back 
Hanna: I think you showed us some mock up 
Me: With you about that. 
Hanna: of it on the athlete info page. No? Maybe I'm confusing things. 
Me: I believe the the... Me or 
Hanna: No, Carlos. 
Me: Yes. Yes. He did 
Hanna: Think he showed us something like that. Yeah. 
Me: Show, like, an AI generated Yeah. I remember that mock up. That's where I... I'm I'm thinking of having it implemented, but I think I just need to re re... I haven't looked at the coaching dashboard in a while. 
Them: Oh, yeah. 
Me: I think it will be also good to have it, like, on the home page as well. I forgot where, but I I could've sworn there was, like, a section where it lists all the coaches, like, their roster athletes. And it showcases some health metrics with them. Again, I just need to double check and, like, like, confirm with Carlos if he thinks it's a good idea. And then just really think about it. Because I'm a be honest. I I don't really think about Esmeralda's task until... I mean, until 
Esmeralda C Munoz: Yeah. 
Me: This morning. So I'm still, like, about, like, how it can be 
Esmeralda C Munoz: Yeah. 
Me: Working and what's you know? I'm still, like, thinking that over. 
Hanna: Okay. Sounds good. And if you can also 
Me: Yeah. 
Hanna: upload the slides on the Discord 
Me: Yeah. Sure. 
Them: I would appreciate that. Yeah. 
Me: Okay. 
Hanna: Thank you. 
Me: I'll upload the slides. No worries. Alright. So is there any more questions? Just... I hope I explained things good. 
Esmeralda C Munoz: Everything was super clear. Thank you. 
Me: Alright. Yeah. Alright. Sounds good. Then I'll look into all the pull requests. I'll look into creating new tickets. To assign to you guys. And then we'll see where we go from there. So free to reach out to me if there was anything unclear. Maybe... And then I'll try... In general, probably at least next until you guys have presentation I'm I'm going to, like, step back on development for Lisa's SmartTextle app and at least for my work, it's slowing down. So I'll make sure to just step up and help you guys to be able to have deliverables so you guys can have a good presentation about the AI feedback. System. Okay. Cool. With that being said, you guys for taking your time. We'll see where we go with this. You guys have a good rest of your day. Enjoy Thanksgiving. Be safe. 
Esmeralda C Munoz: Thank you. Happy Thanksgiving. 
Me: Take care. Bye. Bye. 
Esmeralda C Munoz: Happy Thanksgiving, y'all. 
Me: Bye. See you. 
Esmeralda C Munoz: Thank you. Bye. 
Me: Bye.
