Welcome to the bronson_online wiki!

This project was started during the summer of 2024 by Jack Nyman and Alex Bryan. This web application is designed to provide the Classroom Technology Support team at the University of Wyoming. We have three main tools here but we hope that others will come and add more and this wiki is to help provide resources on each of the established tools and how one could implement a new tool of their own design.

<div align=center>
<img width="800" height="60" alt="image" src="https://github.com/user-attachments/assets/b33dc0e7-26ba-46ca-ab16-7184da96cf3e" />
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

# Dashboard

<img align=left width="650" height="250" alt="image" src="https://github.com/user-attachments/assets/4ba667fe-9d3a-4b51-a52b-fc978bf62962" />

<img align=right width="200" height="350" alt="image" src="https://github.com/user-attachments/assets/b98565b8-e3fa-4d9f-9cb7-57d8ec1a49a1" />

To start, we have a couple Room-Check widgets. One is an overview of campus given a brief breakdown of zones and how many rooms have been checked in the last 30 days. On the right we have the leader-board of technicians that are doing room checks. 

We also have a message board for administrative users to put in messages regarding things going on around campus that we should keep in mind while running around.

For everyone's convenience, we also display the schedule for the given day of the week. Below that we have a list of our spare machines that are used when swapping a PC for imaging. Most of this information is pulled from the Talem3 API.

# Checkerboard

<img align=right width="550" height="250" alt="image" src="https://github.com/user-attachments/assets/ea593205-fe13-4530-b627-b8d4bb10f881" />

Checkerboard takes in a selection of zones and builds a report that technicians can use to plan a route for their shift of preventative maintenance. When the tool is ran, we populate the output section with a topper, or rather a table of contents for the report. Each zone has it's own section in this report and you are provided with tiles for each building in a given zone. When request loads it updates the entry in the table of contents, now displaying a progress bar and the number of rooms checked. In addition a more detailed building report is appended to the output section, you can quickly navigate to a specific building by clicking the building in the table of contents. We also have included a toggle to filter out rooms that have been checked to trim the output to what needs done. When this is ran, it also updates the dashboard widget relating to zone overviews.

# JackNet

<img align=left width="600" height="250" alt="image" src="https://github.com/user-attachments/assets/d08e67f3-d4cb-4fa8-bc20-593f7b69ba27" />

This application will take in a list of devices and a building located on campus. We use a static JSON file that is generated using data stored within our inventory database in LSM. This ensures our device counts and what we are looking for. When a call is received from the front end we use a pre-generated dictionary of host names (using the static JSON when the application is started). It then uses an ICMP ping on the AV VLAN to search for all of the requested devices (using our established naming schema). If this schema changes someone will need to adjust the source code. As theses pings return back they are visualized on the web page as a tile that can be minimized or closed.

_Note:_ This tool has significant overhauls waiting for it. Once we have an instance of SolarWinds we will begin working on scrapping ICMP to utilize SNMP to give much more substantial/reliable information about our systems. There are serious flaws with using ICMP the way we are. If a device is misnamed, it will appear offline, same if it is on a local network. It can also lose packets, it is sometimes not good at being fast but that is likely a problem with how we are running that script. But using ICMP here for this problem is the weakest part of this entire web application. SNMP interfaces with the room processor and gives a report on every device connected to it. Include transfer rates, hostsnames, ip-addrs, MAC, and more and we can make a much more fleshed out interface to be a debug tool rather than a monitoring tool. An example would be one of the biamp receivers being online but refusing to pass the signal from the microphone and it could indicate to the user that rebooting that device would be the fix. There is a lot of potential in this and is very much worth all the time it would take to overhaul this tool.

# CamCode

<div align=center>
<img width="800" height="150" alt="image" src="https://github.com/user-attachments/assets/fd507620-97f6-416c-b27c-d1c5b6c467f4" />
</div>

This application is a code database of all the programs running on our Crestron systems. This database was built out in the Spring of 2024 by Jack Nyman. We have a cascading drop-down that is updated everytime the building drop down is updated. Providing room numbers to chose from and explore. The files are color coded. Brown indicates a directory, Blue indicates a general file. Green indicates an archived zip, which is the prefered format for these systems and contain all the needed programs for a given system and works the best with our Crestron Toolbox software.

# Admin Tools

Within Bronson we have another set of tools for administrative purposes such as updating the technician schedules and the message on the dashboard. The complete list is as follows:

- Message Editor
- Schedule Editor
- Database Editor
- Alias Editor
- Diagnostics

### Schedule Editor

<img align=left width="600" height="300" alt="image" src="https://github.com/user-attachments/assets/f059f3b3-8281-47b8-a43f-3205d86b82a7" />

The Schedule Editor allows the user to drag over tiles to put a tech on or off the schedule for that time block (just clicking works too). Then they have to save their changes, Removing a technician prompts a new menu of names where you have to select the techs to remove and hit confirm. The ability to filter techs by name is present and so is the ability to add new techs and to export all of the techs into a csv file. In addition to all of this we also have a terminal for various commands.

### Database Editor

Room inventory changes, because of this, we have added a page to keep everything up-to date. The inventory count inside Bronson is critical for tools like JackNet to run correctly, It's how it knows what to look for. On this page there is a search bar for buildings (can search by acronym). Inside the building tile, you can update it's name, it's LSM friendly name. Along with it's zone assignment. Within the building tile, there is a drop down for the rooms table that opens a sub menu where you can change individual rooms and their inventory counts. In addition, there is also a button to check LSM for differences in item counts to seek out potential errors in both Bronson and LSM. This process is reused to make more detailed printouts in the diagnostics page described below. Changes here are highlighted (depending on type of change), changes made are tracked in the changelog at the top of the page for the user to review and verify their changes. In addition this page features a room schedule upload modal that allows the user to upload file reports from 25Live, our campus room scheduler. Unfortunately, we do not have formal API access to this platform so that is a bit of a complex process, within this wiki we have included a guide on how to pull this information from 25live and put into Bronson.

### Alias Editor

Next, we have the Alias Editor. This is a very important back-end feature that bridges the different naming schema from various platform to platform. Sometimes LSM or 25Live uses different naming schema, or abbreviations for a given building/room. Meaning reports/requests from them do not get properly assigned to it's destination in Bronson (it gets discarded). This page allows the end-user to assign a given room or building (that exists within Bronson). It is recommended to fill this page out as soon as possible after mounting Bronson. This will resolve conflicts when pulling from LSM requests and when uploading campus room schedules sourced from 25Live.

### Diagnostics

We also included a tool to look at the inventory in LSM and compare it to the data we are using in Bronson, this is to point out changes in either of the databases and inconsistencies. This uses data from JackNet in the database as well, the JackNet data is used to suggest which database needs updated. This is not an infallible analysis and it is recommended to physically check the rooms it marks and see which source is up to date. 

<div align=center>
<img width="800" height="400" alt="image" src="https://github.com/user-attachments/assets/fb62198e-2fca-42e7-9e7a-05de887b7f75" />
</div>




