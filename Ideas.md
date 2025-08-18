This page is dedicated to ideas we had for expanding set of tools Bronson started with. The idea is for other students to read through this page and if they see something that seems really interesting to work on then to give some direction / thoughts that we had on how to go about it. By no means are you required to do any of this as described here. This is just a light-hearted suggestion box.

Quick note about formatting, because there is limited real estate in the header. We would like to keep it's size where it is. As soon as the 'Bronson' logo starts getting it's height extended by additions, something is wrong. You may notice that there is a bit of a gap between the header message and the tabs, this is because I want to reserve that space for additional tools. They can stack (z-index on new tab_rows), this will allow for much more tools without making it look ugly or squished.

# PC Spare-Tracker

We do not want to remove the need for using LSM as that is how we are doing room checks (plus we like LSM, also we don't have write access). However it would still be helpful to see our spares and where they are as they are a frequently used and moved, the user will still need to open LSM and move it manually from there. Having a place in the dashboard would be cool to see where they are currently deployed and how many we have in I.T. ready to go. The hope is this will make people update LSM to make sure it is up to date.

# Broadcast Help Requests

If a tech is struggling on an active ticket that is time sensitive and needs assistance, they could be able to send out a 'mini' ticket that is placed on the dashboard. This can be used by full timers as well for something where they just need extra hands. A list of these can be displayed on the dashboard and allow users to 'check-in' to it as a 'I am heading to this location.' These requests would be emptied at the end of the day (thus the mini ticket). Admins would have the ability to delete requests in this field, (in the event of abuse). This would require persistent dashboard updates.

Not sure how useful this would be as this is exactly why we have a teams chat.

# Student Lead Tools

There is a designated student lead tech, who is in charge of working with student for scheduling their shifts. The current standard procedure is to have a shared excel spreadsheet that everyone has access to. We could make this a graphical interface and remove some of the hassle in this process. This could also be displayed on the dashboard and allow techs to check in there. We currently have a Power Automate tool made by Alex that works in Teams to ping people when they check in on teams for the duration of their shift when tickets come in.

# Team Dynamix Tickets

There is an API for Team Dynamix however we are on linux as a host and Team Dynamix utilizes a .NET framework and may be tricky to get working. But having a ticket feed that relies on that rather than the email based updates would be significant. The email updates have a bit of delay getting to us so this would be great but would require substantial work.

# Exchange Calendar

This would also be a great addition to the dashboard, giving us a wonderful place to see agendas for a given day. This is also complicated due to the Microsoft integration.

# Wiki

This was going to be one of the original tools. However, it is easy to see how this could quickly culminate in a lot of maintenance work. The wiki you are reading now has kind of taken over this idea. Initially, we had the idea of creating a tool to help students troubleshoot or remember something that they forgot. Full range of topics from "How to replace this projector model?" to "missing sound from laptop source Trouble shooting list." A way to search through these resources would be wonderful as well! Right? well that is a lot of work to make all of that documentation. So instead we wanted to make a markdown editor and a window to view a set of md files. Where a user would have the ability to create a md file and upload it to the web server and all the other users will have the ability to view it and/or edit it. Allowing everyone to passively work on guides for each other and build out a robust knowledge base. A beautiful thought huh. There are many problems. 

## Security Questions
In the above explanation we have a file written by a user and uploaded to the data center. That file could hypothetically contain anything and would be accessible to everyone who accesses it through the website. That feels like we need some safeguards in place here. Along with the networking problem of allowing people to upload any number of .md files to the data center, which will not be an easy sell if there are no security considerations. Especially if there is integration with photos, which would be paramount to designing a wiki that is helpful for our classroom technicians. 

# Q-SYS CamCode

This was Camerons original idea for CamCode, where we would make some kind of interface to generate Q-SYS files for a given room. We hand it model numbers and it compiles a relevant package. The problem with this is that Q-SYS room design is not something we are super familiar and has some proprietary problems with. 

We contemplated going around this in someway and looking at bit patterns for assembled Q-SYS projects but that would be a really intensive amount of work.
So instead, CamCode was adjusted to be a code database for the Crestron systems on campus. However there are going to be more and more Q-SYS systems employed on campus and it may be worth making a new Q-SYS side of CamCode at some point.


# General UI Ideas
The dashboard. Specifically had some ideas, where we were thinking of caching every recent request and making some kinda feed for it that is live / persistent. I also liked the idea of including some broadcast mechanism that allowed full-timers to display bulletin announcements on the dashboard. (One idea included using the banner as a news station headline feed).

Re design of every tool is on the table, love the idea of someone making the website look way better than it's current iteration. Just make a new branch for UI. 

 