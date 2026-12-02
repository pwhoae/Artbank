---
title: "Jonathan Blow — If AI Solved Coding, Why Is My Software Still the Same?"
source: "https://www.youtube.com/watch?v=IRK8h67ol7Q"
author:
  - "[[The Students]]"
published: 2026-11-13
created: 2026-12-01
description: "Jonathan Blow and Wolf Tivy discuss the explosion of complexity in software, why today's AI can't produce better code than people, and what the world would look like if it could.00:00 Software engin"
tags:
  - "clippings"
---
![](https://www.youtube.com/watch?v=IRK8h67ol7Q)

Jonathan Blow and Wolf Tivy discuss the explosion of complexity in software, why today's AI can't produce better code than people, and what the world would look like if it could.  
  
00:00 Software engineering's pomposity  
05:22 A field with no experience  
16:39 Unix and the landfill of decisions  
33:24 AI as a search algorithm  
59:28 Where is the productivity?  
1:17:17 Forks, waste and technical debt  
1:33:53 Another bubble  
  
\======================================  
  
The Students is sponsored by Zcash: https://z.cash  
  
\======================================  
  
Jonathan on Youtube: @jblow888  
Jonathan on Twitter: https://x.com/Jonathan\_Blow  
Wolf on Twitter: https://x.com/wolftivy  
  
Join The Students at our upcoming events: https://luma.com/thestudents

## Transcript

### Software engineering's pomposity

**0:00** · If you actually could do what everybody says AIs can do with code, that would just be probably the most valuable company in the world.

**0:10** · Welcome, Jonathan Blow.

**0:11** · You're a legendary programmer and video game developer. I think I first got onto your work back in 2010s before The Witness. So back in the days of Braid. You've done The Witness now, and most recently, The Order of the Sinking Star. Yeah. So I think some of the stuff I've been most interested in from your perspective is your opinions on software in general. And more recently, maybe AI, but also just software in general.

**0:42** · I remember you—gave a great talk, the kind of collapse of civilization with a focus on software. And so I'd love to talk about some of that kind of stuff— today.

**0:53** · So.

**0:54** · It is a large topic.

**0:57** · I'm almost not sure where to start, except to say that... So I gave this speech in 2019 that simultaneously a lot of people responded to at that time because it's verbalizing something that simultaneously a lot of people felt, but that also a lot of people still disagreed with, which is part of why that sort of thing hadn't been said very loudly.

**1:31** · It was typical of the kind of thing that myself and my friends would grumble about all the time—which is simply that, okay, software is getting more complicated. As it becomes more complicated, it's becoming more unreliable. And we've got this entire—Again, you have to transpose back to this time because nowadays things are even very different, as you mentioned with the AI thing.

**1:55** · But going back to then, before this AI explosion happened, it's like we have this software engineering industry that for decades has had what I could only characterize as a certain pomposity around software engineering techniques, paradigms, right? Whatever these are. So object-oriented programming is a thing. That's the '80s version. But it's like, oh, if you don't do object-oriented programming, you're a bad engineer because it's designed to solve this and that and that.

**2:28** · And then in the '90s, it's like, oh, if you don't do functional programming, you're a bad engineer because this and that. And there have been several variants, although because we don't have any new ideas anymore, now we're still cycling through. I mean, the functional thing comes back up every 10 years, and then there's Rust people, which we can talk about that if you want.

**2:54** · But in general, it's very strange because on the one hand, what's an engineer? An engineer is somebody who understands constraints imposed by reality— and designs things, taking those constraints as input and generating a desired effect, right?

**3:13** · And how do you know if engineering works?

**3:16** · Well, you must achieve the desired effect, right? If you— Right, the performance if you build a bridge for everybody to drive across, and then they all fall into the canyon and die, maybe you shouldn't have been very pompous about your bridge engineering principles that you— argued with everybody about during the construction of that thing. But that's exactly what software engineering has been doing year after year for decades.

**3:41** · Yeah, you get these data breaches, performance problems.

**3:45** · I mean, you can't even push a button on a webpage and have something predictable happen anymore.

**3:52** · Yeah, sometimes.

**3:53** · The failures are so common and so mundane that everybody just accepts them as this is just what computer software is.

**4:06** · So in real engineering, like building a bridge—there's at least traditionally kind of an understanding that the engineer is liable for the results.

**4:17** · And a real engineering discipline seems to have this kind of built-up professionalism of the discipline through the engineering associations and effectively a guild, right? That even at some times in history, there would be things like, well, the engineer has to live under the bridge for a while, right?

**4:35** · And if the bridge collapses, the engineer goes to jail. And so there's this built-up culture of humility and caution around designing things that are safety-critical. And if you look at the history of the software industry, I think we had some of that in the aerospace part of software. But that hasn't trickled down into commercial software.

**4:58** · Commercial software has been kind of Wild West the whole time. And do you think it's just that the field never found its serious foundation of legal consequences and regulation, or is it that the initial generation knew what they were doing and it's gotten worse?

**5:19** · What accounts for this problem in software engineering?

### A field with no experience

**5:22** · It's hard for me to know exactly, both because I wasn't exactly there in the early days. I'm quite young still. But also, it's just very multifactorial, I think. I do think— and anything you say, you can always turn it around and say, "But I see counter-evidence to this thing." But it's always one of those things where yes, you can have a trend and the opposite at the same time.

**5:53** · So one of the things that you mentioned is maybe people in the old days knew what they were doing, and I think that's true, even though there have always been some fraction of programmers who are just totally incompetent at the same time, right? Mm-hmm. But, well, the further you go back in time, first of all, the systems were simpler.

**6:19** · Both the computer hardware was simpler, and there wasn't a giant mound of software built up. Yeah, that's right. So if it was the 1970s and you wanted to just sit down and you get hired at a company, and it's like your job this first week or month or whatever to acclimate yourself to the software before you try to do anything with it. There probably wasn't that much to figure out, right? Mm-hmm.

**6:45** · Because things were so much simpler compared to— in the '70s, they thought that flow charts were a reasonable way of diagramming a program. Which I don't even know if you know what that is now.

**6:58** · Yeah.

**6:58** · Obviously, I've heard of flow charts, but— Well, so—people don't diagram programs like that software flow charts. Yeah. Just writing if statements. So they sold, when I was a kid, they sold these little templates at RadioShack where you would trace with a pencil. Here's a diamond. A diamond is like an if statement. Oh, yeah. And a circle is like something else. Logic flow charts. Yeah. And like a rectangle.

**7:20** · One line of code is essentially a polygon of some kind or even—yeah a sub line. And nobody would take that seriously now because it doesn't scale past a certain point. Mm-hmm. But that's how simple software was then compared to— I'm sure—Mm-hmm people at that point thought it was complicated enough.

**7:46** · So firstly, the code that you would author right now, just as I'm showing up somewhere, what am I trying to accomplish?

**7:55** · This is where, again, I have to get a little bit specific and maybe try to explain something.

**8:07** · I would say that the dynamic range of that has gone up, which is to say that at the high end, it's much more complicated than it was in the—like a video game now, a state-of-the-art video game—yeah, it's just huge is just... Yeah. People have no idea. Video games are the most complex software that I know of, right?

**8:30** · People usually would think, oh, I'm sure medical softwares. Imagine something serious like space, running a— yes a rocket or something. Supercomputer software or something. No, all of that stuff is simpler. Even though I'm not saying it's less serious.

**8:45** · It's obviously—yeah, I know more serious, but it just so happens that video games— I'm just going to drop a statement that we could come back to later if you care, but just by way of explanation for why that is. Video games kind of want to defeat software engineering, the discipline of software engineering. And the more fun a game is, the more that it interferes with the idea of software engineering. Interesting. Right.

**9:11** · We can just put that on the side—okay.

**9:13** · I'll accept it for now for now.

**9:14** · Because it's a little bit off topic of your main thing. Yeah.

**9:17** · But okay, so to go back to your question, why?

**9:21** · Okay, well, so in addition to things used to be simpler— Mm-hmm it's also software has been a growing field for my entire life. Maybe that has just changed recently. I don't know.

**9:33** · You mean in terms of the number of people getting into it?

**9:35** · Yeah.

**9:35** · Just how many software engineers are there in the world? Mm-hmm. Year by year. Mm-hmm. That's just been going up and up and up and up. It was exponential for quite a while, I'm sure. Mm-hmm.

**9:48** · And that has a few effects, right?

**9:51** · So firstly, the very obvious— where do the people come from?

**9:55** · Usually, they're coming out of college or something like that, right? Or post— it's a little more rare now, but if they got into software a little bit later in life, as a career change, there are various places, training programs and whatever. Mm-hmm. So you come out of some place like that, some kind of education, and you're like, "I'm done with my education.

**10:23** · I'm ready to sit down and do this." And, well, that means you have zero years of experience, right? Right. And so as long as it's a growing field, so if the rate of growth is 50%, which it wasn't, it wasn't ever this bad. It might've been one or two years, but if it doubles every year, right, then half of the people have zero years of experience. Right.

**10:50** · A quarter of the people have one year of experience. I see. Yeah.

**10:52** · I pick doubling because it's very easy—yeah, it's easy to think about, yeah to see, right?

**10:56** · An eighth of the people have two years of experience, right? Right. And so that adds up to one year of experience average—right I believe. I hope I didn't just make a math flub on here, but yeah. It's—well, it's something like that. It has some finite average, right? It's quite small. Yeah. It converges to one. But it doesn't matter. The exact number doesn't matter. It converges to—Mm-hmm not a lot of experience, actually.

**11:22** · Because it takes a long time. Computers are complicated. I thought I was good. So before I went to college, I did for years programming at home on home computers, and then I went to UC Berkeley, just across the bay. Mm-hmm.

**11:35** · And did some years of computer science. Four or five years, depending on how you count. Mm-hmm. And I thought I was one of the best students. That's obviously very subjective. Yeah. But then I came out of school, and I was like, "Oh, wow." Because I went to try to do hard stuff, and it was like, "Oh, I actually don't know how to do most of this." Mm-hmm.

**12:03** · I thought I knew a lot of things, and then just suddenly... And so you start getting that actual experience, and that takes time because there's so much to know. I probably five years out of college or six years, probably. I have some invisible in my mind level of stratums of programmer.

**12:31** · It probably was enough to kick me up a level, right?

**12:38** · But yeah, if nobody has six years of experience, you can't expect people to really know what's going on ever. And so as long as the field is rapidly growing, you have this thing where a small number of people know what's going on, a small number of people remember anything. Within a company, it's a well-known phenomenon, like, "Oh, that guy's been here five years.

**13:03** · He was in the meeting when they decided to do this thing in the first place and remembers why."

**13:08** · "Why this, why that, go ask him," right?

**13:10** · Or, "He wrote this code," whatever. But even just stuff like... So I've been around long enough that I remember I wasn't there, for example, when the Unix operating system was being created, but I was there during the time in the early '90s when everybody was making implementations of Unix, let me say. Both because, so in the late '80s to early '90s, you had all these workstation vendors that were making commercial versions of this stuff.

**13:46** · But then home computers started getting more powerful, and Microsoft wasn't really giving anyone a good operating system for them—yet, right?

**13:54** · It was just DOS at that point.

**13:56** · Yeah. I forget when Windows NT first came out, but that— NT was like '98 or something, wasn't it?

**14:05** · I don't know. I'm forgetting.

**14:07** · Because I was more on the Unix side at that time.

**14:12** · But, so there were a bunch of people who were like, "Why don't we just port Unix to home PCs?"

**14:20** · And you had projects like NetBSD and FreeBSD, which were in a deathly war—factionated situation at all times. And then Linux, of course, is the one that sort of won— that, and it actually came along a little later, as far as I remember.

**14:40** · But, the point being, if you're in that environment, you see all the discussions about why do people think a Unix operating system is a good idea compared to other things and all that, right?

**14:54** · And then the other thing around that time is this is when, I mean, the middle of this time, like the mid-'90s, is when the web was starting. And most people have no idea what the discussions were around the web originally. It wasn't supposed to be what it is today. And then it makes sense why it's so bad now, actually. Because it wasn't designed to be the thing that it is. But nobody knows that.

**15:17** · And so, what you end up with is these situations where, let's say somebody gets five, six years of experience now. They look around, they're more experienced than most of the people around them, but they just don't know a lot of this other stuff. And so then they'll have some holy war over how JavaScript is awesome or whatever.

**15:44** · And I don't know that that's that programmer's fault because it's like we're living on a giant landfill where the trash just keeps layering and layering.

**15:53** · Yeah.

**15:53** · Well, that was one thing— Digging down to the bottom of that is hard.

**15:56** · So for everything I just said, right— I am some version of that who doesn't know the operating systems of the 1970s and whatever, because I wasn't born, right?

**16:09** · But we're still living with a lot of those decisions.

**16:13** · Yeah.

**16:15** · Well, inherently.

**16:16** · A lot of stuff we inherited from Unix, right? It seems like this— Yeah. Well, okay, but— There's this increasing complexity over time, even just because the computers are getting more powerful, and—the stack just gets deeper every year. And then, a lot of this stuff is just locked in, and so you're calling it a landfill of—of concepts.

### Unix and the landfill of decisions

**16:39** · Well, this goes back to, okay, so what is Unix? Well, it's got a particular kernel design that was simple in the early days and stuff where the kernel managed security—and memory protection and all of these core operating system functions.

**16:54** · But then at the user level, which most people are familiar with, so let's stay there— there were these ideas like we're going to treat system resources like files, so you could just read a file and it would be stuff.

**17:07** · Right. You just read the keyboard.

**17:08** · That got, yeah, carried a lot further over time, especially with Linux. But in the early days, that was the idea, and it's like, well, if I'm doing something interactive as a systems administrator, I can get the same information via the same interface as somebody who's writing a program, right? And that seems simpler. And you just have to remember, though, that the motivation for this was to be simple and fast and easy.

**17:42** · And then you look at it now, and it's somehow heinously more complex than it was in those days.

**17:47** · So the simplicity goal was lost quite some time ago, right? And so why are we doing things this way?

**17:58** · And there are legitimate reasons for this, right?

**18:00** · Kind of lock-in type stuff.

**18:03** · What do you think is the legitimate reason?

**18:06** · Well, yeah, I mean, computers today are quite different than they were 50 years ago when Unix— was invented in a bunch of ways. They're all parallel now— and so you might try to do a different fundamental kernel architecture if you knew that. So Oh.

**18:22** · A lot of the security problems that we have, I mean, how much do we want to drill down into this stuff—on a general podcast? But going way back in the day, you had one CPU, right?

**18:38** · And people would share it. They were called time-sharing systems— back in the day. Which sounds weird. It sounds like you get in and out of the chair, but technically that's actually what happens is multiple— Programs are getting in and out of the chair Yeah. It's like you get 10 milliseconds, you get 10 milliseconds, whatever. And all modern operating systems still do that, it's just at a much finer granularity.

**18:58** · Now, that made sense when there was one CPU, but now we have all these security problems of the form— Like the Heartbleed thing You submitted a very classic one back in the day. I actually don't remember. I remember this as the TENEX Tiger Team anecdote, which was told to me by a professor at UC Berkeley. But when I look this up today, the information seems completely lost.

**19:25** · But it was the original version of this and maybe will serve to explain the problem for the more complicated ones. There was a government system. They were like, "This is totally secure."

**19:37** · They hired some professors to, "Can you hack this?

**19:43** · Can you figure out the password on this system?

**19:44** · We believe it's very secure." And they did it in an hour or something. And then the government's like, "What did you do?" And a password, everyone's got 500 passwords now, which is one of the many problems, but a password is some string of gobbledygook. And this secure system had a private copy of the password. This was before modern encryption and stuff. It had a private copy of the password.

**20:09** · You submit the password, and it just does a typical computer loop. Is the first character the same? Is the second? Is the third? Whatever. And so you can do some stuff. So I have my garbage password that I want to guess, and this loop is going to read it, and so I'm going to set this across a page boundary.

**20:30** · So operating systems do virtual memory, where some of your data is actually in memory and some of it's on the disk, because you only have a limited—amount of memory.

**20:39** · So you split the password where some of it's in memory and some of it isn't, and then you call the password check routine and you say, "How long did it take?"

**20:47** · And if it took long enough, you're like, "That went across the page fault." So all—of the password up until that point was correct. And so you just start that with the first character. There's only 256 possible—first characters.

**21:02** · Just guess it character by character.

**21:04** · Actually, it's more like 70 or 80.

**21:06** · I don't know what it was in the 1960s or whenever this was, but there's not that many first possibilities, and so you just do that until you have the whole thing. And so that was back a time when everybody was like, "Oh, wow, we have to be a lot more sophisticated about this." And so people got password comparison algorithms don't do this naive thing anymore. They'll wait some time.

**21:29** · Of course, passwords are encrypted now, and you don't ever store the plain text. And so typically you would do it like, I'm going to run the whatever— The hash data munging on the password and then do a comparison separately so there's no contamination between the things.

**21:47** · Even so, you end up with a lot of these problems that we've seen lately because it just can become... And I'm also speaking about this in generalities because this is not my area. I'm not a security specialist or anything. But it just becomes infinitely complicated to defend against things as the attacks become more sophisticated and subtler.

**22:11** · And so nowadays, though, you might look at the whole thing and be just like, "Does it make sense that I'm sharing a CPU with the kernel?"

**22:19** · Because some of these attacks are like, "Oh, was the data in the fast memory cache?"

**22:27** · "Did the kernel load it into the cache?" Or whatever.

**22:30** · Yeah.

**22:30** · Well, like the Heartbleed thing, or I think it was that recent sort of unfixable bug that has hit some of these CPUs where—it's a cache collision kind of problem—where they can tell what's in there.

**22:46** · So whereas nowadays, if you make a consumer CPU—if you go to, I don't know, across the US how many people have Micro Center now, but it's in some states. You go there, you buy a PC. It's just like a typical gamer PC or something. There's going to be between 8 and 16 CPUs on that. Actually, there's way more. We can get into that.

**23:10** · Right, because it's all the—ancillary chips now 8 and 16 primary CPUs on that, not counting the GPU and anything else. And so you could just say, well, just the operating system just gets one of those, and you don't get to see any, and it just runs in a totally isolated thing, and then you communicate with it in a totally different way. You don't system call or trap into talking into the kernel.

**23:34** · There's a variety of methods by which you could communicate with something remote without waiting, but you would just change that entire design of everything, and just nobody's that motivated to do that.

**23:52** · Well, it seems like this is the sort of consistent problem in software engineering, and maybe one of the reasons that the field has this feeling of being a big ball of mud is once a paradigm is kind of established, like here's how we do CPUs, everything's kind of running on this old CVM, sort of the C virtual machine model. We're all running—Unix-like operating systems and so on.

**24:15** · Once it's established, the cost of changing is quite high, but then you're locked into those decisions, and you're not actually having any kind of iterative improvement, and instead all the so-called improvement is stacking another layer on, right? And then at some point, there's 20 layers of God knows what. None of the decisions are particularly definitive or good because they were just locked in from the earliest version that worked.

**24:42** · Yeah.

**24:42** · Well, and this is the thing about software is it gets bigger over time—seemingly. It's got some entropy and growing entropy over time, inertia. But it also hardens over time. Because if you want to change something, then the more stuff there is, the more likely you have to touch that part of the program for your change to be successful.

**25:07** · And some of the software engineering tricks, well, you could say that one of the core fundamental ideas of software engineering is that you're supposed to disassociate everything from everything else, so that there are no dependencies on, this part should not depend at all on the design of this part and so forth. And in the limit, that's impossible. And so you try to keep it down.

**25:30** · But again, the more complex your system is, the harder that is to do. Well, before I get to the next part of it, I'll just say that this then in practice makes these kind of changes, like I mentioned, kind of impossible. I guess you could make a version of Linux that in reality, and maybe someone's done this.

**25:55** · Again, I haven't, but it wouldn't be the good version of it because the design of the Unix kernel is that you talk to the kernel by running an exception instruction on your CPU.

**26:09** · And so you could—do a thing where you bridge that, where that just traps into a local mini kernel that sends a network message and whatever, and the performance would be terrible and whatever. But the point being, when Linux was first released onto the internet, it was a small, sprightly operating system, where if you wanted to make this kind of change, it would be pretty easy. Relatively speaking. Now it's just completely impossible.

**26:32** · Right. Because so much is depending on it.

**26:35** · Yeah.

**26:35** · People can't even do much smaller things than that. And I think that actually makes this garbage accretion problem worse because you have a young programmer, he shows up, he wants to contribute, he's got a lot of energy. What's he going to do?

**26:51** · And it's like, well— Add another layer to the stack you're not going to change anything fundamental about the operating system now.

**27:00** · It's very rare.

**27:02** · So when I was in college, there would be people who still did, "Oh, here's my file system," or whatever that's better— than the standard one. Sometimes those people run into other kinds of problems in life, and go to jail for the rest of their life, and then their file system is not...

**27:28** · Who are you thinking of there? It's so— You could look up ReiserFS. He was at Berkeley contemporaneously—approximately. He was like a year ahead of me or— but even that, that's incredibly rare now, and I think it's because, well, maybe the current file systems are at least pretty good.

**27:51** · They work.

**27:52** · What are you going to do?

**27:52** · They sort of work. Yeah.

**27:54** · You used to have a list of complaints like, "Oh, when I reboot the machine without shutting it down nicely, I lose a bunch of data." And then it's like, "Oh, now, okay, we got a better file system. Now when I reboot the machine without shutting it down, I usually get back most of my data, but I have this long recovery process when I'm starting up of like 15 minutes."

**28:13** · And now for the most part, you really don't have these problems, and that's great.

**28:19** · So what do you do as a programmer?

**28:21** · And it's apparently you make a JavaScript framework that, I'm just going to say, doesn't provide any value to anyone. But once in a while, if you win the fashion lottery— it can be the big thing that everybody uses that month and— It becomes another layer in the stack.

**28:41** · Well, that's like the ultimate level of winning. Most of these, even if they're successful, they become trendy for like— some years and then get thrown away and forgotten about.

**28:50** · Right. Like Angular 2.

**28:52** · Sure. I was never a web programmer, but yeah.

**28:58** · Well, I guess the question is— is this thing irreversible?

**29:05** · Well, first of all, is this a problem?

**29:07** · Second of all, if it is a problem, is it irreversible?

**29:10** · What do we expect to actually happen here?

**29:12** · Because you're describing a process where the system gets bigger and more complex, not always in useful ways, but also more locked in every year.

**29:23** · Does this at some point run into a collision course with reality?

**29:27** · If the computers stop getting faster or something, or does the software engineering ecosystem get so bad that things start breaking down, it's actually actively getting worse?

**29:41** · Or is it like, it's always kind of a mess like any ecosystem, but there's enough of a competitive dynamic that if it gets really bad, someone will come out with a new one that's better and sort of gets us back to something working.

**29:54** · What's your prognosis on where this all goes, and how bad is it?

**30:02** · How bad is it is the most difficult question to answer because I think nowadays, I don't think most reasonable software engineers would argue that software is super buggy and full of holes. Again, especially in this latest AI thing that has happened— Yeah. Sorry in the past few weeks at the time that we're recording this.

**30:25** · Cyber apocalypse.

**30:26** · Yeah.

**30:26** · There's been all sorts of bugs that people have found.

**30:33** · And the most absurd one, just so those in the know can time this, is one of the entire very popular branches of Linux, Alpine Linux, which was founded, whatever that means, in order to be like some version of what I'm talking about of simple and understandable and not a lot of cruft, and so you would think better engineering and whatever. And it just turns out, if you just type a long enough garbage password, you just get into the machine with full authority for everything.

**31:10** · This is some kind of buffer overflow in the— Yeah. I didn't even look at what was the cause of it. But it's like, "All right, guys." And so I don't know. I think that would be the stance of most people. A lot of people who have heard me complain about these kind of issues, which maybe I even do less these days. So 2019 was when this was bugging me the most.

**31:35** · And then what I found was like, yeah, there's a small number of people who care about these kind of things. But it's not enough to turn the tide of where software is going, insofar as I can tell. Unless somebody does something miraculous and cool. What might that be? I don't know.

**31:52** · Make an actual new operating system that works better, and it would have to live in the shadows for some years, because it wouldn't— Yeah. It has— It wouldn't be a replacement for a consumer operating system.

**32:03** · Yeah, because it has so far to catch up to— the amount of work that goes— Because computers are so powerful these days, you could have a little virtual machine that runs Windows programs and whatever. That's, in principle, not that hard anymore.

**32:22** · But— Like Wine.

**32:24** · Yeah. Or Valve has this thing called Proton. So their Steam Deck machine actually runs Linux, but it runs basically every Windows game on Steam very well.

**32:37** · It has the Windows API, basically.

**32:39** · Yeah.

**32:39** · Which is quite complicated and all this stuff. And so that's definitely a proof of concept. And I think Proton, I don't know if they based that on Wine or if they started over, but Wine at least predates this. In the old days, Wine never worked that well, but maybe now it does.

**32:59** · I don't think it works that well, but that's the last I checked.

**33:03** · So anyway, to get back on track.

**33:08** · What was the question?

**33:10** · Where is it going to go? As this kind of buildup of cruft within the software ecosystem, where do we actually expect this to go?

**33:17** · I don't know. It's very unpredictable now. So let's bring in the AI topic, right?

### AI as a search algorithm

**33:24** · Yeah. It's like, but come on.

**33:25** · You can write software for free now. The AI is better than human-written software.

**33:30** · Well, one of those statements is— How would you respond to that?

**33:33** · Yeah.

**33:33** · I have a very different viewpoint on the AI stuff. I don't think AI is good at writing high-quality code. I just observe what it outputs and I'm like, "Yeah, this is kind of a mess."

**33:49** · If somebody produced this code at normal human output speeds and normal human costs, like I'm paying this guy programmer salary per year, you probably wouldn't hire this guy most of the time, right?

**34:04** · But it's the fact that it's really fast and the fact that it's really cheap. But that, at least though, prevents a certain kind of off-the-rails mentality. There's a certain kind of magical thinking. So if you don't look at the details of what's happening at all and you're just like, "Oh, AI is good at programming. AI gets better every year. It's going to get better at programming every year.

**34:32** · All software will be written by AI, and there won't be any human programmers. And it'll all be way better than anyone could write," and all these things. And there are quite a few serious people on the internet saying this kind of thing. I don't see evidence for that. I do see some elements of that being true in a way that could impact software quality positively, but it's more likely to go the other way. Okay.

**35:07** · So what exactly...

**35:10** · This is actually something I'm still actively thinking through as I'm going to state the question. But we talked about these security breaches that have been found. And another thing that I'm thinking about is these mathematical proofs that have come out lately where, again, the actual proofs are trash.

**35:28** · Right. They're the unreadable— uninsightful kind of— They're trash except for the fact that they're correct. Hopefully.

**35:36** · Hopefully. Yeah.

**35:37** · If they don't have a mistake, which probably most of them don't, but I'm not a real mathematician or anything like that.

**35:44** · So there's something here about what AI is doing. What is fast and cheap right now?

**35:52** · Well, it's some kind of search algorithm— that is better. So in the old days, if you wanted to do a search algorithm over a large space, it was just pretty dumb. You had to, like, "Oh, I'm going to try this and backtrack and try this and try this," and all that.

**36:11** · And so rather than thinking about the AI as a magically intelligent creature, I'm very specifically lately thinking about it as a search algorithm that kind of gets what you mean if you're telling it what you want. And it's really good at doing really big searches really fast. But it's not good at quality of creativity in any way that I've ever seen. It's not good at... This is related, but maybe a more specific.

**36:47** · It's not good at judgment calls.

**36:48** · So in programming—there's just like, how do I implement this thing?

**36:52** · What are going to be the ramifications if I do it this way versus that way?

**36:55** · And the thing is, if you use one of these systems where it explains its thinking— it'll say, "I'm going to do this this way because this is the right trade-off," and— you'll get this narrative, but you look at the output and you're like, "Good trade-offs have not been made here."

**37:17** · Yeah. I've seen this. Yeah.

**37:19** · Yeah. The other thing I will say, too, is because there's always some fraction of the audience who's going to be like, "You don't know what you're talking about, man."

**37:25** · It's a skill issue.

**37:26** · I think if you don't see what I'm talking about start to appear until what you're generating goes beyond a certain level of complexity. I think if you have a little loop... So one thing that I used AI to generate, I needed to color some cells of a spreadsheet to give it to somebody else for some random purpose. And I don't do spreadsheets.

**37:57** · I vaguely know some of the stuff and the little do the sum of things here and whatever. But I don't know most of that, and this was a situation where we're going to have the code output a spreadsheet in a format called CSV, which is the most minimal— thing ever that doesn't have formatting or highlighting or—any of that stuff.

**38:22** · And then let's load it into Excel, and let's run a little thing that'll format and highlight, and bold and whatever—the things, and you could pretty much one-shot that, and the output that comes out looks pretty reasonable. But it's like 30 lines. And on the one hand, that's incredibly valuable to someone who isn't a programmer or even to me. So Microsoft Excel is programmed in a language called Visual Basic that's been—around forever.

**38:56** · I never learned it, never wanted to learn it.

**38:59** · Just for me to figure out everything to do this from first principles, it probably would've taken, even though I've programmed in many languages, I've made a number of languages, it probably would've taken five hours—to do or something. And with the iterations that I did and all that, it probably took one hour or something. So again, we're still not talking about an infinite speed up like people talk about and this is a rare case because how often are you learning a new programming language or whatever?

**39:33** · But this was a context in which it was useful, it saved time. I'm going to throw this away anyway— so it's not going to be part of some— That seems to be— system that has to be robust.

**39:43** · That seems to be the best place to use it. If you have really well-defined constraints, you don't really care how you get there. The system will use its incredible search process to get there, meet those constraints, but what's under the hood is like you never want to see that again.

**39:57** · Yeah.

**39:57** · So I use this example to just illustrate that I see how someone could have the opinion that AI is great at programming, actually. Because look, very clean 30 lines of Visual Basic. What do you want? That's great. And it is also very... It's a complete category change for someone who was previously not able to program. All that is true.

**40:32** · At the same time, I just find myself disagreeing very strongly with a lot of these, what I would just call very extrapolative takes, very optimistic takes about—AI. I feel like I left something unresolved because I was talking about it— Well, is it— as a search process.

**40:59** · Is it like you read the 30-line function and you notice problems in it?

**41:03** · Or is it just like it looked fine to you and you can't tell? Or when you use it, as it builds up complexity over time, you find that it starts to crash?

**41:13** · What is it that you find kind of inadequate about it?

**41:16** · Well, okay. So a 30-line function is not really big enough to...

**41:24** · I wouldn't call that a system, right?

**41:27** · It's like, hey, if the spreadsheet, it's a loop, look at all the spreadsheet cells.

**41:32** · If the name starts with this, do that, and whatever. It's— So write me a function to do this and it can do that, right?

**41:37** · Yeah.

**41:37** · It's the sort of stuff I would've programmed when I was 12 or whatever, right?

**41:46** · But as software gets bigger and more complex, the thing that makes it difficult is not really writing the program, right?

**41:58** · Thinking like, "What should I name this variable and how long does it take me to type this line of code?"

**42:04** · is not really the problem, right?

**42:08** · The problem is that the more program that there is, and this is going to tie in with our software complexity discussion, but this is also, even if you have a very clean program, this is true. A complex program is a system, all of the pieces of which must interact with each other correctly at minimum or else the program doesn't run, or it does something wrong, which is not great.

**42:33** · But also it needs to be a little bit more than correct because it needs to run well. If it takes three days... If you click the button to order something off Amazon and you had to leave the computer frozen for three days for it to do that— Even 10 seconds would be— Amazon would not be—a commercial giant.

**42:56** · So there's these other kinds of problems.

**42:58** · Okay.

**42:58** · So when you start a new program, you don't really have complexity problems, and that's where our 30 lines of Visual Basic comes in. You could think of that as like the start of a new program. It's small. You have a lot of freedom to decide.

**43:17** · A spreadsheet is a little overly simplistic, but how am I going to identify the cells that I'm going to highlight?

**43:26** · How am I going to highlight them?

**43:28** · What abstractions am I going to use to refer to these things?

**43:32** · You probably wouldn't have any in that case, but in a more complex problem, you would. And you just make some decisions. And then as a programmer, part of your job is to reevaluate the... Well, firstly, to make those decisions as well as you can in advance because you're like, "Look, I know that later we're going to want to do this, and we're going to want to do that, and we're going to want to do that.

**43:57** · And we're going to paint ourselves into a corner if I don't think very deeply about this certain issue and set things up so that this'll work later." So that is, on the one hand, a very important part of programming. It is also one of the places where programmers go crazy and do all sorts of unnecessary things because they do all this work for stuff that doesn't matter.

**44:18** · Yeah, it's like, well, we need to make it web scale. We need to make this...

**44:22** · All sorts of crazy stuff.

**44:24** · All of object-oriented programming is that—in some way.

**44:28** · Okay.

**44:31** · So you start, you have a lot of freedom, but you lock down some decisions, or you're like, "I can change this later, but it has a cost. I have to rewrite some code and whatever." Even worse, if you have serialized data in files or whatever, because then you can't just make changes to the program. It has to be able to load—something that you wrote before.

**44:54** · Data migration problems.

**44:55** · Yeah.

**44:55** · This might be a user's file that's on their computer at home that they'll get very angry at you if you destroy it.

**45:04** · And so you need to understand sort of the history of these decisions. And so sometimes if you change the way something's represented, that could be costly or complex at some point, right?

**45:21** · Now, okay, so I decided that this part of the program should work in some way because that relates to this part of the program, where we're paving the way so that the operations done by this thing run well on the data provided by this thing.

**45:40** · I'm sort of hand-waving little spheres in the air, but this is some kind of node graph that you can imagine, and just how many nodes are there in a big program?

**45:57** · Well, there's no limit to that answer. It's just a lot. And you have some number of nodes, and they all could potentially influence each other. It'd be some line between them, so piece—of the program, piece of the program, line.

**46:11** · Yeah. This one calls this thing.

**46:13** · And then another piece of the program, and then line, line. You could have a triangle between these three pieces. If you have four pieces, you could have a six-line thing. Now, when you go to software engineering school, they say try to minimize the amount of... They would say that you're trying to decouple the pieces, and in this graph view, you'd be removing some lines, so it's not as dense of a tangled web.

**46:39** · But there's still always going to be some lines because parts of a system need to talk to each other and—and interoperate. And so you can't. Some people would say, strangely, overly ideologically or something, "If you did a good job, you should never have any problem with any decisions that you make because if your program's well-structured, you'll never run into a..."

**47:11** · Right. And you can sort of— And that's a completely nonsensical statement faith in these simplified dogmas.

**47:17** · Yeah.

**47:18** · That's, again, extrapolative, where it's like, oh, if the goal of object-oriented programming is to solve problems, then therefore if you do it well, you don't have problems. And it's like, okay, wait, you skipped over all of reality in that— thing.

**47:38** · But you were saying something about how the AI kind of programming interacts with this problem of complexity over time.

**47:44** · Okay.

**47:44** · Yes. Let's land that plane for a second. So what is a good programmer actually doing? And this is where I think part of the disagreement stems from— between people who think about it like I do and people who just see AI outputting these reams of code and that even runs.

**48:07** · Like, look, I got kind of a terrible video game out of this—that nobody would want to play, but I can make it. And of course, they will say, "This is as bad as it's ever going to be"—and whatever, which has some truth to it.

**48:25** · But okay, what is a programmer doing?

**48:30** · Especially as the program grows, he's trying very hard to make those different pieces of this complex system work well together. And what do you have to do to do that? You can't just look at the program text because these lines... So these little blobs, you could maybe think about that as the program text. I was meaning something more abstract, but the nodes could be like text of the program.

**48:59** · But the connections are like interactions between things created by the text of the program.

**49:04** · They're like implications and consequences and constraints, right?

**49:09** · And so what a good programmer does is he works very hard to understand the implications, complications, and constraints, and minimize them, sure, but there's always a bunch, and they grow as the program grows.

**49:24** · And so you build out this map of those things in your mind, and every time you're trying to do something new, you're charting your way through there. Right?

**49:37** · And AIs don't seem to, to me, in 2026, they don't seem to actually reason well enough to do that. They seem to kind of be winging it and going on vibes.

**49:59** · But...

**50:05** · And I don't know. I'm thinking of all these different rat holes that I could go to try and explain this, but let's go back to verbal reasoning for a second because that's one thing that a lot of people see. So, if I ask an AI, "Hey, what do you think?"

**50:31** · We released a game a month ago. So I was doing a lot of exercises of the form, "Hey, we're going to launch this game. Here's the information about it pre-launch.

**50:44** · What do you think the sales are going to be?

**50:46** · Please predict sales." And it'll give you as much as you want, right?

**50:55** · And not just output, but it'll have reasoning like, "Okay, because of this, and I would bump this number up because of this," and, "Oh, watch out, 'Grand Theft Auto' comes out this year," and whatever. It'll just say all these things. But then I would be like, "Okay, cool. But I feel like according to this one reason that you didn't mention, the sales should be higher." And it says, "Oh, you know what? You're right.

**51:26** · Actually, the sales should be higher. Let me give you revised numbers exactly because of that reason that I ignored."

**51:33** · And then I'll be like, "Oh, but wait, for this other reason that we didn't mention, shouldn't the sales be lower?"

**51:38** · And it's like, "Oh yeah, you're totally right." So obviously something resembling reasoning has happened because the output is structured enough that it resembles reasoning to the eye.

**51:54** · And in fact, for very basic things, it doesn't really flub anymore, like modern models, right?

**52:05** · But when you ask it for something that's not even that complicated compared to a program, like just two pages of text about how many copies is this game going to sell in the first month?

**52:23** · If you don't let yourself just be snowed over by the wall of text, if you actually look into how much thought actually went into this, and you can very easily find holes and just jumps. Like, "Oh, I just said this because people say this," or whatever. That kind of a thing.

**52:51** · Now I don't exactly know how to square that with some of these models generating super gnarly, super deep proofs of conjectures and stuff, except maybe those are very specialized models.

**53:12** · Well, the way I think about that is for problems that are reasonably well-defined, like produce a mathematical proof or disprove of this theorem—the models seem to be able to kind of check their reasoning or check the things they've been doing against that. And because there's that well-definedness to it, it can kind of make progress and know it's made progress.

**53:37** · But even there, you look at some of these proofs and it's like, yeah, it took 10,000 agents working for a week to do this thing that if a human was doing it, they would not have taken 10,000 weeks.

**53:53** · No. And in fact, well, and they'll spend quite a long time going into something that is trivial and nobody really cares about. Anyway, though, so to bring this back to the programming, I think people who are not serious programmers, even people who are recreational programmers or whatever, they just think, well, programming, you're just writing some more text, and obviously AIs can do that. They output text very well.

**54:26** · But what a serious programmer is doing is really going from the text, seeing the actual decisions that were made, seeing the constraints that must be maintained throughout the program, and then just working very hard to maintain those things. And I just kind of don't... Having done this very intensely...

**54:56** · So anytime you're a programmer and you are left to your own devices if you're an employee of a company somewhere and they're making something boring, you might never do anything that interesting.

**55:07** · But if you have your own home project or whatever, usually the way we learn and get better is we just keep making more sophisticated things until they're beyond our current ability. Right?

**55:18** · And so I think every programmer who's at least mildly ambitious has reached the edge of their ability and been like, "Oh, okay. That was gnarlier than I thought."

**55:29** · And now, usually, hopefully, we improve every time we do that, and so it's not like it's a permanent edge of our ability, right?

**55:35** · But we've seen what that looks like. It's like, "I can't track anymore all these things that I need to keep true across the program." And just based on my interactions with current models, it just seems to me like they're doing a facsimile of reasoning that is not airtight enough to do that job. And so when people make these extrapolative arguments, I kind of just don't exactly buy the argument.

**56:14** · It's not that I think it's 100% certainty of being false, but it's just if something is not really a matter of degree, if it's like, are you actually doing this thing or are you not actually doing this thing?

**56:29** · Then if you build a model that's not actually doing the thing, but it's good at pretending— And you make it better at pretending then the extrapolative argument basically says, at some point, it'll be so good at pretending that it'll be perfect, and it essentially will be reasoning even if you don't like the way it's implemented or something, right? And I'm not sure I could assign a probability to that being true, but I think for me, it's less than 50%.

**57:03** · But even going to spice up the discussion a little bit, that's a claim about the future that I don't believe.

**57:12** · So also to clarify my position there, it's not that I don't think that AI could be good at programming. Right?

**57:19** · In terms of good meaning outputting high-quality code that I would trust to be correct— and be created by something that understands the code. Right?

**57:34** · If you use the word AI broadly speaking, I don't think it's impossible, but large language models as they are employed today, I don't feel are the right tool for that task, but everybody is so wowed by what they can do that they're not critical of this.

**57:52** · I think if I were to author such a system, if I were trying to create a trillion-dollar company, because if you actually could do what everybody says AIs can do with code, that would just be probably the most valuable company in the world. I would go back 10 or more years in AI history— to AlphaZero, which was a thing that DeepMind did to play Go and some other games—without being taught the rules.

**58:29** · And that was just a different kind of a system because it was being trained on— Well, it's almost exclusively trained on its own experience.

**58:41** · Yeah.

**58:41** · Well, and also just on rules and the operation of rules, which is what a program is. And so maybe in the end, it doesn't make that much of a difference, but my suspicion is it does. And my suspicion is that I would try to make something that's like AlphaZero for the code and then LLM for talking to you. Right? And then somehow you bridge them.

**59:09** · But anyway, so there are all these claims about the present that I don't even necessarily find to be substantiated yet, right? So, for example, we're at least three years into people claiming software is better— Yeah, vibe coding yeah. Because the definition of vibe coding is you don't look at the code yourself. But I think in industry, the much more broad... I guess it depends on who you're talking about.

### Where is the productivity?

**59:43** · But among software engineering companies, the modality is more like an editor with AI built in, right?

**59:56** · And so you're looking at the code and all that, at least a lot of the time, but the AI's doing the majority of it, right?

**1:00:04** · And so there have been all these claims about how it's so much better for productivity and whatever.

**1:00:11** · And now, of course, the proportion of people making these kind of claims has gone up, right?

**1:00:16** · As the models have gotten better. But I'm sitting around and I'm just like, but so software's still all really bad.

**1:00:25** · I don't see software doing anything new or more powerful either, right?

**1:00:35** · And so I just have to ask, if productivity has gone up, where is the output?

**1:00:41** · Any engineer should be asking that, right?

**1:00:43** · Because again, you're supposed to be, I have a thesis about what's happening, about what's the right way to do things or whatever.

**1:00:51** · I need to validate that that's correct and that the system is working, right?

**1:00:56** · If the system is working, then let's take a there are some people who will say, "It's 100X productivity" or whatever, but let's say it's only 10X more productive, which a lot of people would tell you. And let's say that started three years ago, again, because it just makes the math easy. So, since 2003, and these systems started appearing, we should've had 30 years of software advancement.

**1:01:29** · Yeah, at least within the people who are—using this.

**1:01:32** · Has anyone produced 30 years of software advancement in their domain?

**1:01:37** · And I see approximately zero years of software advancement. Now, so AI itself is very impressive, right?

**1:01:47** · Yeah.

**1:01:47** · That's a— That is— that's an advancement a legitimate advancement, right?

**1:01:50** · Many advancements strung together, right?

**1:01:52** · So, I don't want people to clip this and be like, "Oh, you're saying..." No. These AI systems are legitimate, fundamental technological advancements. But, as applied to actual software production and creation, really, as an external observer, I don't see any increase in anything.

**1:02:22** · Yeah.

**1:02:22** · I've heard this from other people as well, right?

**1:02:24** · You interact with the software you interact with, it still has just as many bugs as ever, or maybe more.

**1:02:29** · Does it have new features?

**1:02:31** · Well, not really, or maybe it does, and the new features are kind of weird.

**1:02:36** · Do we have any fundamentally new things, in terms of software products that we're using that couldn't have previously existed?

**1:02:42** · To some extent, powered by AI, you do, but it doesn't feel like an explosion in productivity from the consumer side.

**1:02:52** · Yeah.

**1:02:52** · And so that starts to put bounds.

**1:02:56** · Of course, as more time goes on, this'll play out further, and you can get more accurate numbers. But let's say three years is too generous.

**1:03:04** · The models weren't good enough three years ago, right? Let's say a year and a half ago, and let's say it's only 5X, right? So that's still seven or eight years of progress in the last year and a half. Which I don't like— Yeah. But maybe, let me propose a kind of hypothesis here that— connects to your earlier comments about the software industry as a whole. Maybe the productivity is there.

**1:03:27** · It's just that something about the shape of the software industry is like you're pouring the productivity down a black hole. Right?

**1:03:34** · Something about the complexity of software, the way software builds up over time— it's like you end up doing an enormous amount of work—and somehow the results are really hard to come by.

**1:03:47** · Yeah.

**1:03:47** · Let's relate this back to something that I had forgotten to say— about the operating system thing we were talking about before. I went to college at a really fortunate time because, so home computers weren't that good yet, but we had these Unix workstations. There were all these companies competing. They thought, at that time, that the key to winning the computer market was both having the best hardware, but then having the best operating system.

**1:04:18** · So everyone had variants of the Unix operating system that were customized to theirs and—things were not really compatible across them and all that. So, I used four or five different Unixes in college, right?

**1:04:32** · So Sun Microsystems actually had two. They had SunOS, which was a Unix, and then they had Solaris, which was based on System V, which back then was taken to be a very serious change, but these days it would be considered, it's the same thing, dude. Right?

**1:04:52** · And then, Silicon Graphics workstations. Digital Equipment Corporation, they had a Unix operating system called Ultrix. Apollo Computer Corporation kind of had an original. They actually shipped the computer with a thing called Domain/OS running on it. And they were like, "This is not..." I actually don't know if Domain/OS really had any influences, but it was definitely not trying to be Unix. And then they were like, "Okay, nobody wants this, so we need to put Unix on top."

**1:05:28** · So then they put Unix on top running through Domain/OS, and it was slower than everybody else's, and flakier, and all the things—that you would expect.

**1:05:37** · But the point being, there were all these different systems, and what were they all implementing?

**1:05:41** · Well, you have a computer, you have RAM, you're doing memory protection, multi-user stuff, and graphical windows on the screen, click on stuff with the mouse.

**1:05:50** · Everybody was doing some very minor variant of that, right?

**1:05:56** · Okay. That was 1990. Now it's 2026. It's 36 years later. You sit down in front of a computer, what is it? Well, it's got some RAM that's doing protected memory. It's running some programs. You drag some windows around with the mouse. It's literally the same thing 36 years later.

**1:06:15** · With nicer shaders.

**1:06:17** · Yeah.

**1:06:17** · But that's sort of the hardwa— it's higher resolution. It has better color. The monitors back in those days were like— a giant cube that irradiated you constantly. I'll claim that's why I don't have hair anymore. It's because of that. But most of those things are hardware improvements.

**1:06:43** · Right. Yeah, the hardware's definitely gotten much better.

**1:06:47** · There have been some software improvements, but there haven't really been that many, in terms of fundamental improvements. And instead, there's been some dial that's been fundamentally turning toward surface level contributions, fashion, and just adding to the pile. And the systems we have today, and so this is actually very difficult because on the one hand...

**1:07:17** · So okay, objectively speaking, the systems that we have today are insanely more code than the ones in the 1990s for what is essentially the same fundamental operation. Now, the systems of today do a better job at some things. They have better file systems. Brought that up earlier. The operating systems do have a little bit more in the way of features.

**1:07:45** · Nothing too crazy.

**1:07:48** · Internet protocols existed back then, and everybody's Unix would use them and stuff. We didn't have web browsers, which is a separate whole level of junk, but that's not in the operating system mostly, except when Microsoft claims that it is for the purposes of winning a court case that they lost. At least back then. I think they would win that case today.

**1:08:08** · Because of the Internet Explorer monopoly thing.

**1:08:09** · Yeah.

**1:08:13** · So, at some point, if you're an engineer and you care about software quality, you have to look at that and say, "Okay, I don't actually know what percentage of the lines of code that have been added are..." That's an ill-formed phrase that I just said. Some of the code, just imagine, some of the code has actually done something useful.

**1:09:00** · I'm thinking really hard to try to think of something that didn't exist back then. Okay, so this has been in Linux for probably 30 years, but not 36 years is like... Because Unix has an everything-is-a-file thing, there's a thing in Linux where you can just have a program running, and the kernel will treat it as if it's a disk or something, and everybody else would see it as a disk, but it's a user-level program.

**1:09:29** · That did not exist back then. So that's one piece of functionality that you could objectively say new.

**1:09:35** · On a Mac, you have iCloud or something. It's like a folder— And then— you can put stuff in some of this other stuff like security things, a lot has happened in security, but you question again how much of that is really the right way to do things.

**1:09:50** · But there's some amount of utility there that's— hard to judge and you could argue about. But I would claim that of this massive amount of code that's been added, most of it is actually negative utility in the following way.

**1:10:13** · Well, okay.

**1:10:15** · I'm going to mention an industry dynamic—that applies to Windows, macOS, iOS, and all this stuff. It does not apply to Linux, and yet Linux has the same complexity explosion as everything else. And so I'm just going to mention it, though. But it may not be fully explanatory of this whole thing. But it's well known among people who have dealt with these companies for a long time that they always have an agenda when they're doing stuff.

**1:10:46** · So Microsoft, they'll send their developer evangelist with a new, "Oh, here's our new way to draw graphics," or, "Here's our whatever." And then you have meetings with them, and okay, cool. They want you to use their thing. They'll help you out.

**1:11:04** · Why do they want you to use their thing?

**1:11:07** · Well, partly in the old days, the non-dark pattern version of this is like, look, whoever has the best product wins, usually—market, and so we want our operating system to be the best one.

**1:11:28** · \[inaudible\]— We want the best functionality, and that involves features, right?

**1:11:34** · Secondarily, of course, actually who wins is the most popular, so if you just do a good job of talking to developers and convincing them that your thing is good, that might function in lieu of it actually being good.

**1:11:48** · And Microsoft was known for being a pioneer in this category, but actually literally everybody does it now because it's what the territory is, which is we want new features that just work really differently from everything else—so that when you put your program on our operating system, it's attached to our operating system. It would take a lot of effort for you to rewrite this part of your program to go work on...

**1:12:16** · If we convince you to do it for iOS, we don't want you bringing it to Android. And so we're going to make it hard for you to bring your thing to Android by making our APIs different and requiring you as...

**1:12:29** · You want to make money on our nice iOS platform, don't you?

**1:12:32** · Or it used to be, at least, in the early days of the iPhone, prestige that you would have a thing on there. So you, as a developer, need to invest in our particular set of functions and all this. And that's just going to make it harder for you to bring this somewhere else. And that is expressly... Companies never say this publicly, but we've all seen it many times. They all do.

**1:12:56** · But you're saying Linux kind of does this, too.

**1:12:59** · Well, I don't know if Linux does this.

**1:13:04** · But they definitely do stuff like they generate new features where at least they don't care about how it's compatible with other things. And like the proc—the sub file system— is like you can read files that are basically kernel calls or something. I forget exactly how it works, but that's completely different from how everyone else does it, and— Yeah, so that particular feature is driven by legitimate... I don't know.

**1:13:39** · Probably you could make the argument— I'm not saying it's not legitimate.

**1:13:41** · It's just that it has this kind of dynamic, right?

**1:13:44** · If you're writing programs that use that functionality, now it's harder to port and all this, right?

**1:13:49** · And it's just because they wanted to solve that problem. They solved it in a very Linuxy way.

**1:13:53** · It's different from how everyone else does it, right?

**1:13:58** · Well, then you see the more political fights around things like systemd and so on where they— Which, by the way, so again, because I have a very large distance from all this stuff, systemd is a canonical example of what I think is wrong with this whole thing, and you can see the growth of the thing over time.

**1:14:18** · So, in early Unixes, you had a file usually called init.sh or whatever—that's just like, "This is what we do when we boot the machine." And it's got five, 10 things in it or whatever, because—you want it to be configurable and customizable, but you don't want it to be super complex because complexity is failure modes. It's more things that—are harder to understand and whatever.

**1:14:51** · But of course, over time, it's like, "Oh, well, we want to reboot it different." Even when I was in college, I think this was System V. Right. System V init was like, let's have a standard for seven or nine different...

**1:15:08** · of how much up do you want the machine to be right now?

**1:15:12** · And you can boot it up to those different levels, and it's like, okay, literally nobody is going to use that amount of complexity, but because they're creating a standard. Okay, this is a pernicious thing.

**1:15:22** · On the one hand, you think that creating standards provides or encourages simplicity, right?

**1:15:29** · Because it's like—well, then we're not going to have 17 people doing 17 different things.

**1:15:34** · They're going to implement the standard, right?

**1:15:36** · But the problem is when you're defining the standard, you have to go out of your way to do everything that everybody would want to do, and so— And now it's too complex this standard is incredibly complex, right?

**1:15:48** · And this is what happens with the web, right?

**1:15:49** · It's like every year, they come out with more complexity that everyone has to implement.

**1:15:54** · Yeah.

**1:15:55** · But anyway, so systemd now, I forget how many lines of code it is now. Last I heard, it was certainly over 1.5 million.

**1:16:03** · Yeah, I wouldn't be surprised.

**1:16:04** · It went from the shell file to— Yeah. It was like— A million lines five lines, and I don't even know. Now that I've just shipped a game and can have a Christmas break and stuff, maybe that would be good entertainment, is to go look at the source code to systemd and just be like, "What is in there?" How do you— Well, it's everything.

**1:16:33** · It's inserted itself into many processes within the system, right?

**1:16:37** · It's not just doing init, right?

**1:16:38** · So it knows how to— It's also doing login.

**1:16:39** · It's also doing messaging. It's everything, right?

**1:16:45** · It doesn't make sense to me.

**1:16:48** · Yeah but this is back to the hypothesis, right?

**1:16:50** · It's like, okay, you don't think you've observed 30 years' worth of software progress in the last three years when we've had vibe coding.

**1:16:58** · But has there been 30 years worth of growth in the number of lines of code, like in this complexity, right?

**1:17:04** · Oh, for sure. So one of my favorite— Somehow, effort in the industry doesn't result in visible progress— at a fundamental level, but it certainly results in—this explosion of complexity.

### Forks, waste and technical debt

**1:17:17** · Well, and I think the open source version of it is a little different. Maybe it's not the style of this session, but if you ever paste things on the screen, you could put in my favorite illustration on Wikipedia, which I forget the exact article name, but it's something like History of Linux Distributions or whatever, and there's a little line graph of this thing was forked into these and forked into these, and

**1:17:52** · it's this giant explosion, and it's like all these distributions die out and whatever.

**1:17:58** · And it's just incredible amounts of mostly redundant work, right?

**1:18:03** · And on the one hand, it's like, okay, when you fork a system, you're doing that theoretically for a useful reason. I have some idea about how it could be different, that it's not different, and I want to do that. And I do at an abstract level think that that kind of thing is important.

**1:18:25** · You don't want to freeze things and prevent progress. But in reality, there's just an incredible amount of complete waste of time— just in that graph, and I don't know. And that happens in industry too, but I think in open source, again, there are two things that were lost over time. One is the idea or the picture and knowledge of why things are the way they are— which maybe that's always inevitably lost, right?

**1:19:01** · But I do think if I were to augment the programming profession in one way, would I regulate? No. But I would somehow instill a monk priesthood of programmers who's just, maybe it's only one in 100 programmers or whatever, but it's their job to keep the codex of why this thing was designed this way, and just so you remember it when you're doing your thing.

**1:19:34** · Because that knowledge is completely dissipated out, and it's very anchoring when you know these things, and it could probably, hopefully, would lead to decisions that are a lot better. But then the other thing is, so when I was in school, even before, when I was in high school or whatever, I knew this. If you're good at programming, a big part of what that is, is that you're keeping the system clean and understandable—and maintainable.

**1:20:07** · Under control.

**1:20:07** · Yeah.

**1:20:07** · And everybody says this.

**1:20:09** · I think even if you go to Berkeley now, I'm sure they say this. But then people come out and they just go nuts all over everything.

**1:20:18** · They get Claude to write a million lines of code.

**1:20:20** · Yeah.

**1:20:20** · So there's some difference, even before the AI, it's just people would go nuts. And so, do a lot of additional code for very little additional functionality.

**1:20:41** · And what do I mean by it?

**1:20:42** · This is again, where one of the differences of opinion is going to be.

**1:20:49** · I think if something is a very minor cosmetic difference in functionality, then as a field, we should have a lot of discipline and say, maybe we're not going to do that. Because the problem is those are all the things that are very easy to do. It's much easier to make a cosmetic surface level change than a change that fundamentally improves technology, right?

**1:21:25** · And so that's mostly what you're going to get. And so if you run a system where over time it's just, well, what it means to contribute to the community is that you checked something into an open source project. It's mostly going to be this kind of stuff.

**1:21:43** · Yeah.

**1:21:43** · And the problem is that kind of stuff then is hanging around forever, it's accumulating, it's causing all these complexity things. You don't end up burning it off and going back to the core. There's no kind of compaction, so to speak, happening—in the industry.

**1:22:01** · So on individual projects, there often can be. So that's something that I do quite a bit on our own projects, is just like, okay, I'm going to push the pause button right now. There's something we've been keeping an eye on. We knew it might get a little messy.

**1:22:15** · It got a little bit messy, but it was useful to do it that messy way because we've managed to build up the functionality of this program to the point where it can do a good approximation of what we would like it to do, which then helps our thought processes, and it helps us make better judgments because we're closer to the goal.

**1:22:37** · When you're very far from your goal, a lot of your judgments are based on vague theories about—when we get to a certain point, we're going to whatever.

**1:22:45** · You're guessing.

**1:22:46** · Yeah.

**1:22:46** · And now it's like, okay, what we have is much closer to the final thing, and so we're just going to be a lot better at closing the remaining gap. So there's utility to not worrying about how messy things are, if they're not too messy. If they're not so messy that things are exploding all the time or whatever, then accruing technical debt makes sense. But at some point, you want to pay that down.

**1:23:15** · And I do very often have a stop and pay things down. Probably more in my own programming than making employees do that for some reason. I should just have people do it more.

**1:23:34** · Well, maybe you'll figure out what's wrong with the industry if you do that. Because it sounds like the industry as a whole is missing that garbage collection function. Right? It's like no one has the authority to go back and— refigure, redo the operating system layer because now we know a lot more. Redo the web because now we know a lot more.

**1:23:58** · It would be incredibly hard for obvious reasons to actually do that, but because that's missing, that seems to generate this growth and complexity and also this kind of disconnect between effort or work and results.

**1:24:16** · Yeah.

**1:24:19** · The other thing that I'm thinking about, so anytime you say something like, "Well, we should spend time and effort making these things better." The number one reply, there's some kind of programmer on the internet who uses the phrase business logic to mean what a program does. And this person is always like, "But the business logic is what makes the money, and your employer won't pay for it." And I'm like, "Dude, I'm the employer.

**1:24:51** · What are you talking about?"

**1:24:54** · It's just some people, they've just decided that this isn't important or whatever. On the other hand, okay, that argument is true to some degree. Look, obviously, if you're doing this from the commercial side, people are being paid. That money has to come from somewhere. You have to earn it somehow.

**1:25:15** · If you're not doing that, none of the rest of this is going to go very long. And so— any theory you have about software that doesn't keep that wheel running is non-operative, right?

**1:25:27** · But you want the best version of an... Just because you find something that's operative for a while doesn't mean it's... If you're burning the entropy of the software stack by always outputting things that are more messy than the input— then at some point, you run out of your ability to generate new heat because you've reached the ambient temperature of the room. That was two different metaphors, but maybe somebody will—will get what I'm saying there.

**1:26:03** · And then the other thing is just, I think the reason why I do this a lot, on the one hand, it can be a very grueling process, especially on the compiler. It's like, "Oh, man, I've got to change this thing." There's a part of this where you're just banging your head against a wall for a week of things aren't...

**1:26:27** · If I work very hard for the next week, things will be back in working order, and I will have no new functionality, but things will be cleaner in a way that feels satisfying to me personally, right?

**1:26:38** · And I've done that a bunch of times. But it's actually really satisfying to do, and it's actually, I think, very important for programmers' job satisfaction and their feeling that they're really doing good craftsmanship. Because as you write a program and as you accrue this technical debt, the amount of technical debt is never zero. Maybe for a 10-line program it's zero. But very quickly it turns into something, and you're always aware of it as a programmer.

**1:27:12** · You're always like, "I know this isn't as good as it could be.

**1:27:17** · I know that, but maybe I'll deal with it later," right?

**1:27:19** · And like I said, there's good reasons for dealing with it later, because it lets you get further down the road and have something, right?

**1:27:35** · Well, that's one of the arguments I hear with AI is like—"Oh, it's okay to let the AI generate a lot of technical debt because the AI also makes it really easy to fix it." But it also sounds like one of the things you're saying is that's one of the things that the AI's actually not good at, is fixing technical debt.

**1:27:50** · Well, it'll always generate more code, and it'll generate way more code than a human programmer. And I don't just mean... When I say that, people might just think, "Oh, well, the AI is very productive," or whatever. And it's like, no. For a given problem statement— you have a human programmer do it who's good, and an AI do it, and the AI will give you a lot more code.

**1:28:11** · Just like the mathematical proofs would be a lot longer than if a real mathematician had written the proof. Sometimes 10 times longer, 100 times longer. And then that extra code is all technical debt that you have to deal with in the next iteration, right? And well, the extrapolative thinking just says, "Well, the AI will deal with it."

**1:28:35** · Yeah, it's more of this stuff, but then it just goes in the AI, the AI understands it, and it's like, well, if the AI isn't God at this time, then there is a limit to how much it can do. And you would expect this to be... And, of course, we see limits all the time in what it can do.

**1:28:56** · But if you're just thinking quantitatively about what is the error rate per line of code and all that, all that stuff is going to go up as things scale up to the point where you can't do anything anymore, right?

**1:29:08** · And I think that actually happens for people who are purely vibe coding, that happens pretty quickly, actually. But a certain class of programs are simple enough that they're before that threshold gets reached, and that's why a lot of people are convinced that AI's really good at this. So for example, webpages, they're just not that complicated in a computer science sense. It's like I've—I've got some stuff on the page. You can type some characters.

**1:29:42** · All that's abstracted away into some input stuff. That stuff is heinously complicated, but it's all, most of the time, written in C++ or something. It's not part of what the webpage is doing at all. There's some stuff in the page to check your... The numbers of a credit card, the individual digits have to add up to something.

**1:30:13** · Yeah, 16 digits or whatever. Yeah.

**1:30:15** · Visa, it has to be three... I don't remember. It's something like that.

**1:30:19** · It's like you add all the digits, and what is the last number?

**1:30:22** · And if it's not three, it's not a valid credit card number. Whatever, right?

**1:30:27** · That was a smart thing that somebody who came up with credit card numbers originally was like, "This is our first wave of validation," where it's not supposed to be a security thing, really, because everybody knows it.

**1:30:39** · It's just a checksum.

**1:30:39** · It's just like, "Oh, if you typo'd your number, we catch it."

**1:30:42** · So there's stuff like that in a webpage, right?

**1:30:47** · And of course, I say that, but of course, part of what we've been talking about is how everything gets horrendously complicated over time.

**1:30:53** · So there also are webpages that are probably completely insane, but most of that functionality is probably not actually useful. But then also, the closer you ask the AI to get to that insane version of a thing, the less well it's going to do, right?

**1:31:13** · But again, if you're like, "Hey, I'm opening my massage therapy practice. I need a page," right? That used to be a difficult task for people to do.

**1:31:25** · Right.

**1:31:25** · You'd have to hire someone and pay a bunch of money, and— And that person would flake, right?

**1:31:29** · Or they'd do something you didn't want and now it's like, okay, so yes, that is a lot better. But it's not the same thing as saying that— The fundamental picture you don't think has improved on the kind of quality of the software stack we're dealing with— the kind of quality of products we're dealing with.

**1:31:48** · Yeah.

**1:31:50** · Well, okay. With limited exceptions, so obviously this sweeping for bugs that we're seeing is a way of improving—software quality. But that's a little bit more... There have always been a few different classes of look for bugs in a program type of systems. So, like a linter— or something that instruments your code and ensures certain things happen.

**1:32:16** · Yeah, or like when fuzzers came out, that was huge.

**1:32:19** · Fuzzers.

**1:32:20** · So these are ways that are scaffolding around the normal programming process that programmers use to catch problems. And you could see this as a new one. And when you ignore any of the big claims about AI, and you just look at this one claim, is it true that this is a useful tool? Yes, obviously. Now, maybe somebody else can do more damage with this tool faster than you can fix it. And that remains to be seen.

**1:32:50** · The last month has been not just finding bugs, but really badly implemented disclosure processes such that the hackers are outrunning a lot of the update processes—on some of these things. But this has been a great survey of the nature of the problems. I guess, just one final question as we get close to finishing it off.

**1:33:18** · I'm just very curious, though, again, on this problem of where does this go?

**1:33:22** · Because it sort of feels like there's something terribly wrong or there's something unsustainable about this.

**1:33:28** · Is that just our aesthetic sense misfiring on, yeah, sure, it's a messy ecosystem and that's just always how it's going to be, or is there some fundamental insight that we could have here towards at least the possibility of it being better or is there some disaster that's going to happen? I'm trying to resolve, we have this intuition that it's important—but then how does it become important?

### Another bubble

**1:33:53** · Yeah.

**1:33:53** · I definitely feel like we're in another bubble. I've lived through, as an adult, at least two major software engineering bubbles. So the whole dotcom thing here that was happening in the Bay Area, I was here for that. I did not participate because I had my humble game company with a friend. But everybody else was participating.

**1:34:20** · And when you're in one of those, it doesn't exactly feel like a bubble except in rare instances where you're like, "Oh, that thing was kind of crazy." I don't know if... This company's legit, but this one over here, he kind of seems like a scam artist. And then it turns out it was 80% scam artist or whatever.

**1:34:43** · Another one was with different characteristics, but I don't know if there's consensus on this, but there was a mini bubble from 2010 to 2017 of just startup accelerator kind of things where—if you go back to 2008 or 2009, Y Combinator was doing its thing. They were very successful. And then everyone else was like, "Let's get into this." And the quality of all these things went...

**1:35:20** · I went to Y Combinator's demo day in 2010, and I left just because I was so disgusted with how stupid all the company ideas were. I didn't put money into any of them, I don't think that year. I did later when the trend had shifted in terms of what—the ideas were. But, so you see these bubbles come, and then you see them pop, and this fits the pattern. It's just we're still on the up wave.

**1:35:55** · But it's— Right. And there's just a lot of crap happening, but yeah.

**1:35:58** · It's such a bigger up than ever before. And even when these things are close to popping, you don't exactly know. So I was doing a podcast with a guy named Bryan Cantrill, who is a co-founder of a company called Oxide Computer, that was in Emeryville. I don't know if they're still headquartered there.

**1:36:20** · This was in early 2019, and Bryan was like, "Oh, this is such a huge bubble." And I was like, "Is it?

**1:36:31** · Do you think it's going to pop?"

**1:36:32** · I guess I felt like it was, but I was like, "Is it going to pop?"

**1:36:34** · And then, of course, we had COVID times accelerating a bunch of things— and whatever, but whatever that phase of computers was definitely popped eventually. But the thing about these pops also is it's not like it illegitimizes everything.

**1:36:54** · Everybody likes to make fun of pets.com—was the stupid... But I guarantee there's a pets.com now that makes money, right?

**1:37:04** · So that was a correct guess. It was just the wrong timing, and it was maybe not the biggest thing.

**1:37:11** · And so what does that mean for all this current AI stuff?

**1:37:18** · Some of it's legit. And some of it will prove to be of good use. And what exactly, I don't know.

**1:37:27** · The thing that I see, though, when I look at what are the companies that people are starting— around this okay. There's, of course, what are the companies that you see that are in their fledgling state, and what are the ones in stealth mode?

**1:37:46** · And probably the stealth mode ones are more often the more serious companies. So, let's be aware that we're seeing an absence of that in this. But almost every company trying to ride this wave on the software side, of course, there's all the hardware stuff that's happening—which is crazy. But on the software side, it's all just using agents to do a thing.

**1:38:11** · And it's like, okay, you're kind of just not really doing anything at that point. Because if I go to chatgpt.com and I ask the agent to do the thing, the agent will do the thing, right?

**1:38:26** · Now, you might claim you're specially training your agent. You might claim that, oh, it's more integrated.

**1:38:32** · Whatever. But most of the time, these are going to be really minor things that, from a business standpoint, even if you did make a giant business out of it, then Sam Altman would take it away from you anyway because you're riding on their substrate, right?

**1:38:55** · So, that's a bad idea anyway. But I'm just struck by the lack of ambition. And this also, one of my many failings as a human being is I spend still too much time on Twitter, and so I go on there— Us too and there's a lot of AI enthusiasts on there.

**1:39:16** · And sometimes I'll get in a discussion about something like this where the contrarian take on AI is not a large amount of the opinions that you see, the opinion traffic. It's usually the other direction.

**1:39:31** · So I'll get into these discussions sometimes, usually civilly, and it's fine. But I'll then click on the other person, like, what does this person do? Usually, they're founder of an AI company, and usually the AI company does nothing impressive whatsoever. It's a straightforward, low-effort thing that you would think to do. And just most of those are nonsense, right?

**1:40:01** · Some of them are probably good, and it's famously difficult to predict in advance which of those they are. And maybe that's all fine for what it is, but that part of this has to be a bubble, just the fact that there's all these companies— doing nothing.

**1:40:23** · Yeah. And I guess we'll see how it all plays out, and maybe we should revisit this later.

**1:40:28** · Yeah, maybe.

**1:40:29** · I don't know.

**1:40:30** · All right. Well, thanks a lot so much, Jonathan, for coming on the show. This has been— Yeah, thanks, Wolf a lot of fun.