Welcome to the bronson_online wiki!

This project was started during the summer of 2024 by Jack Nyman and Alex Bryan. This web application is designed to provide the Classroom Technology Support team at the University of Wyoming. We have three main tools here but we hope that others will come and add more and this wiki is to help provide resources on each of the established tools and how one could implement a new tool of their own design.

<div align=center>
<img width="1000" height="80" alt="image" src="https://github.com/user-attachments/assets/b33dc0e7-26ba-46ca-ab16-7184da96cf3e" />
</div>

The Bronson site header is a hamburger button that brings out a bunch of helpful buttons for links for various online tools we utilize on campus. 

<img align=left width="160" height="350" alt="image" src="https://github.com/user-attachments/assets/f3e1f741-8488-480f-90d1-7f96dde62331" />

**The top section is the "Menu" where we have more Bronson related buttons.**

- Back, Hides the Menu
- FAQ, Redirects Here! We do not have a formal FAQ just yet.
- Report Bug, Opens a pop-up form to place a bug ticket straight to our GitHub issues page.
- Sign-out, logs the user out of their current session.

**Then we have a section for redirects to tools outside of Bronson,**

- TimeClock, This is the website we clock in with.
- LSM, This is our room database, all our updates and room-check assessments are done here.
- TeamDynamix, This is our ticketing system, (Integration w/ TeamDynamix API is something that still needs done)
- 25Live, This is are campus scheduling system, LSM interfaces with this also.
- Campus Map, A link to the ArcGis website for the University of Wyoming.

Then we have the tab's for various tools for Bronson, Dashboard, Checkerboard, JackNet, and CamCode. Descriptions about these tools and how they are intended to be used are below.

<br>

# Dashboard

<img align=left width="250" height="200" alt="image" src="https://github.com/user-attachments/assets/e5110db2-013b-495a-97f6-d389942ca60c" />
<img align=right width="250" height="200" alt="image" src="https://github.com/user-attachments/assets/4f8db822-7e17-4d0f-82e6-da6da7735c31" />

To start, we have a couple Room-Check widgets. One is an overview of campus given a brief breakdown of zones and how many rooms have been checked in the last 30 days. On the right we have the leader-board of technicians that are doing room checks. 

We also have a message board for administrative users to put in messages regarding things going on around campus that we should keep in mind while running around.

<div align=center>
<img width="500" height="200" alt="image" src="https://github.com/user-attachments/assets/b2836692-64f7-48d0-8c36-04e85057d36c" />
</div>

<div align=center>
<img width="1000" height="200" alt="image" src="https://github.com/user-attachments/assets/bb105807-d989-4354-af5a-76a31737119a" />
</div>

<img align=left width="200" height="350" alt="image" src="https://github.com/user-attachments/assets/b98565b8-e3fa-4d9f-9cb7-57d8ec1a49a1" />

The dashboard features a couple data points for our technicians, we are keeping a count on the number of rooms checked in a given zone along with a leader-board for room checks. and a text area box for displaying messages set by administrative users. For everyone's convenience, we also display the schedule for the given day of the week. Below that we have a list of our spare machines that are used when swapping a PC for imaging. Most of this information is pulled from the Talem3 API.

# Tools

## Checkerboard

This application pulls the room schedule for every classroom in a given zone. We interface with the 25Live API to retrieve the classroom schedules as well as the LSM API to pull in the most recent room check time. This provides a simple and fast way to direct students and improve our proactive room maintenance. It has a top section containing the zone(s) called and the buildings within a given zone. There is a percentage checked displayed here. This also allows the user to quickly jump to a list of rooms in that building within the zone (And back to the top of the page). 

## JackNet

This application will take in a list of devices and a building located on campus. We use a static JSON file that is generated using data stored within our inventory database in LSM. This ensures our device counts and what we are looking for. When a call is received from the front end we use a pre-generated dictionary of host names (using the static JSON when the application is started). It then uses an ICMP ping on the AV VLAN to search for all of the requested devices (using our established naming schema). If this schema changes someone will need to adjust the source code. As theses pings return back they are visualized on the web page as a tile that can be minimized or closed.

_Note:_ This tool has significant overhauls waiting for it. Once we have an instance of SolarWinds we will begin working on scrapping ICMP to utilize SNMP to give much more substantial/reliable information about our systems. There are serious flaws with using ICMP the way we are. If a device is misnamed, it will appear offline, same if it is on a local network. It can also lose packets, it is sometimes not good at being fast but that is likely a problem with how we are running that script. But using ICMP here for this problem is the weakest part of this entire web application. SNMP interfaces with the room processor and gives a report on every device connected to it. Include transfer rates, hostsnames, ip-addrs, MAC, and more and we can make a much more fleshed out interface to be a debug tool rather than a monitoring tool. An example would be one of the biamp receivers being online but refusing to pass the signal from the microphone and it could indicate to the user that rebooting that device would be the fix. There is a lot of potential in this and is very much worth all the time it would take to overhaul this tool.

## CamCode

This application is a code database of all the programs running on our crestron systems. This database was built out in the Spring of 2024 by Jack Nyman. We have a cascading dropdown that is updated everytime the building drop down is updated. Providing room numbers to chose from and explore. The files are color coded. Brown indicates a directory, Blue indicates a general file. Green indicates an archived zip, which is the prefered format for these systems and contain all the needed programs for a given system and works the best with our Crestron Toolbox software.
