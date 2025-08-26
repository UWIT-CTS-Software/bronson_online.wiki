This page is dedicated to ideas we had for expanding set of tools Bronson started with. The idea is for other students to read through this page and if they see something that seems really interesting to work on then to give some direction / thoughts that we had on how to go about it. By no means are you required to do any of this as described here. This is just a light-hearted suggestion box.

Quick note about formatting, because there is limited real estate in the header. We would like to keep it's size where it is. As soon as the 'Bronson' logo starts getting it's height extended by additions, something is wrong. You may notice that there is a bit of a gap between the header message and the tabs, this is because I want to reserve that space for additional tools. They can stack (z-index on new tab_rows), this will allow for much more tools without making it look ugly or squished.

# Shipping and Receiving, Inventory Page

This would be a new page in the admin tools, Chris mentioned a desire for a shipping and receiving page to know whats coming in and what has already shown up to allow for some quick sorting and keeping track of moving pieces. LSM handles some of this data already and implementing this would involve creating more API endpoints. 
We need some more information on how exactly this should look and work.

# Broadcast Help Requests

If a tech is struggling on an active ticket that is time sensitive and needs assistance, they could be able to send out a 'mini' ticket that is placed on the dashboard. This can be used by full timers as well for something where they just need extra hands. A list of these can be displayed on the dashboard and allow users to 'check-in' to it as a 'I am heading to this location.' These requests would be emptied at the end of the day (thus the mini ticket). Admins would have the ability to delete requests in this field, (in the event of abuse). This would require persistent dashboard updates.

Not sure how useful this would be as this is exactly why we have a teams chat.

# Team Dynamix Tickets

There is an API for Team Dynamix however we are on linux as a host and Team Dynamix utilizes a .NET framework and may be tricky to get working. But having a ticket feed that relies on that rather than the email based updates would be significant. The email updates have a bit of delay getting to us so this would be great but would require substantial work.

# Exchange Calendar

This would also be a great addition to the dashboard, giving us a wonderful place to see agendas for a given day. This is also complicated due to the Microsoft integration.

# Q-SYS CamCode

This was Camerons original idea for CamCode, where we would make some kind of interface to generate Q-SYS files for a given room. We hand it model numbers and it compiles a relevant package. The problem with this is that Q-SYS room design is not something we are super familiar and has some proprietary problems with. 

We contemplated going around this in someway and looking at bit patterns for assembled Q-SYS projects but that would be a really intensive amount of work.
So instead, CamCode was adjusted to be a code database for the Crestron systems on campus. However there are going to be more and more Q-SYS systems employed on campus and it may be worth making a new Q-SYS side of CamCode at some point.
 