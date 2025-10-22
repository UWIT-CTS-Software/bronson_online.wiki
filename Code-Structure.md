Bronson is a web application designed to be hosted in a UNIX environment. We use rust on the back-end and then vanilla JavaScript and HTML/CSS on the front-end. This page is intended to explain the general structure of the entire web application. As of writing this, things are still moving around a bit, we are reworking the back end as well to implement a database to manage our outgoing API calls and such.

Revision TODO's:
- Threading, refactored how we are handling requests and delegating back-end work. Now (almost) all backend requests pull relevant information out of the database. External data points are pulled in on a timer that updates the database.
- Database structures have also been tweaked. Along with more substantial use of the Data Table, where we need to list those elements out. Some may be better suited for the rooms table.
- More Admin Tools in the current build than this page has, one of which is the Alias table which impacts all incoming Data points.

# Bronson's Runtime Environment

Bronson requires some specific network configuration and placement. Along with a handful of dependencies. While developing Bronson we have primarily been using Linux machines, however the final release build is built inside of a container. Bronson makes use of an instance of postgres that needs to be properly configured. More information on this on the installation Wiki Page and the database section below. Our initial Containerfile builds an image of bronson_online after pulling the source code from GitHub. There is another repository within the organization called CFM_Code which is pulled in here as well. CFM_Code is the code/system configuration database for all our Crestron Systems on campus (including Legacy Systems). 

After pulling, we build a new image and make a container for Bronson, we also pull an image for the PostgreSQL container and run both of these within a pod. This pod requires the configuration of a local '.env' file when building the Container, that is explained further in the installation guide page. If Bronson is ran without a postgreSQL instance or it is incorrectly configured, Bronson will panic and exit immediately.

To be able to ping devices via the JackNet tool, bronson needs to be mounted on a (virtual) machine with access to the campus AV VLAN, if this does not happen the application will still run but JackNet will never return any information about the network state of devices. In addition, the ping functionality in Bronson utilizes Linux libraries to execute the ping.

Bronson runs on 'localhost' within a VM, requiring some extra configuration to wrap the application on the application layer to route requests to the VM to the application itself. This is how the data center is implementing user control and UW's SSO sign-in page for the application.

# Back-end (Rust)

The back-end of Bronson is written in Rust and utilizes Diesel to facilitate communication with an instance of PostgreSQL. We have a handful of files here such as '/src/bin/main.rs,'  '/src/lib.rs,' and '/src/models.rs.' models.rs and lib.rs define many of our structs and their helper functions and their behavior are explained further below in the 'Database' Section. The back-end mounts the application on port 7878 on start-up and intializes a thread-pool to listen to incoming requests. It takes requests from the front-end and depending on the task will reach out to external API's or fetch/update entries within the database.

## Database
With the most recent updates, we have introduced the use of a PostgreSQL database managed managed with diesel tools. This introduction gives us secure persistent storage. This database replaces our hash-map from previous versions and introduces a different structure to what we have been using previously.

<div align=center>
<img width="900" height="600" align=center alt="bronson-db_custom_data" src="https://github.com/user-attachments/assets/0697ad65-e250-4508-9b1a-6e42132fef40" />
</div>

With this change we have introduced custom data types inside the database, ip_address, hostname, and device_type, as shown above. Hostnames are assembled from a wide variety of variables and these types give us needed footholds to be able to quickly assemble thing using data we have such as device counts.
Every room has an array of ip_address which contains a 'hostname' type and a string for the actual IP address. When bronson starts these values are initialized to 'x' by default. 

### Diesel (Setting the Database)

Diesel is an ORM (Object-Relational Mapping) and query builder for Rust (diesel.rs). This allows us to use structs defined in 'models.rs' to build the database when running the application. These structs are defined as follows:
- DB_Hostname
- DB_IpAddress
- DB_Room
- DB_Building
- DB_User
- DB_Key
- DB_DataElement
- DeviceType (This is an enum)

When interacting with the database we use these structs to pack updates and diesel's library to pass them into the database. Diesel requires some configuration and setup when Bronson is initially installed. We have automated this using a rust crate called 'diesel_migrations' in 'main.rs.' This utilizes a '.env' file manually loaded with Database information. This creates the database and the tables but does NOT populate them. We have a function defined in 'lib.rs' to initialize and empty database using the structs listed above. We utilize local JSON files to provide the initial information to populate the database.

### JSON/CSV Files (Populating the Database)

We have a handful of JSON and CSV files that the back-end will parse and use to populate the database on first run. The files used to populate the database are as follows:
- BLDG_JSON: "/data/buildings.json" (Populates the buildings table)
- ROOM_CSV: "/data/roomConfig_agg.csv" (Populates the room schedule array in the rooms table)
- CAMPUS_CSV: "/data/campus.csv" (Populates the device information for each room, this is how host-name generation receives information)
- USERS: "/data/users.json" (UNTRACKED, this contains usernames and their respective permissions)
- KEYS: "/data/keys.json" (UNTRACKED, this contains API keys for various tools)
- TSCH_JSON: "/data/techSchedule.json" (UNUSED, this contains all the tech schedules, this is also something that will change with time. We currently just have a string in a massive one-liner for some reason, this needs changed.)

These files are our internal data points and there are some downfalls with these JSON/CSV files, for instance, our rooms change. Because these files were built manually (or semi-manually with a python script) we need to update the corresponding CSV with changes. We are working on ways to update these files and their contents in a more painless manner.

#### Data Table in the Database
Within the PostgreSQL database we have a table called data which is where we store random things that did not fit quite as well as a formal entry in the database. Here we have the tech schedules as a stringified JSON and the dashboard message. These have a key value string and a contents field associated with the key, for the schedules it is "schedule" and for the dashboard it is "dashboard."

### External Data Points

We are pulling data from a handful of places such as the Talem3 LSM API and sending ICMP ping requests. The LSM API is utilized in Checkerboard and the Leader board. These calls required the creation of API endpoints for our instance. We made three for the leader board (7 Days, 30 Days, and 90 Days) when the front end calls for leader board, it grabs all three of these endpoints and packs it into a JSON and sent along. Checkerboard is a bit more involved as we are now updating fields inside the database. Checkerboard takes the LSM name for a given building and returns an array of JSON that is parsed into the database and sent to the front end. While the back-end parses this information it also updates that buildings total room count and it's checked room count (This is pulled when a user loads the dashboard). Given you are someone working here at UWIT-CTS, you should have access to LSM. Depending on your permissions you can go to the 'data' menu where we create API endpoints that queries our LSM database. We currently have three LSM Endpoints as follows:
- Checkerboard (RoomCheck), takes a building name as a parameter, returns all the room checks in a given building in the last thirty days.
- Leaderboard, takes one of three parameters, 7 days, 30 days, 90 days, and returns a list of users and how many room checks they have completed in the given duration, displayed in the dashboard.
- Spares, returns a list of objects for each Spare PC we manage, where they are and who last updated it and when, displayed on the dashboard. 

## Threading

On the back-end we have a thread-pool that listens for users and serves them HTML/JavaScript, these threads also make calls to external API's and carryout the act of pinging. At the moment we have six threads and when the server is started it mounts to a given IP address. Where we have a stream listener for HTTP requests. When we receive a request, we assign it to one of the available threads and it is freed once we complete the response and send it. We structure most responses to be specific to a building, for example, when we run checkerboard by zone, the front end is not actually sending one request for a given zone selection but is looking at the buildings in a given zone and asking for one at a time. This allows for multiple threads to work on each building concurrently.

## Response/Requests

Within 'lib.rs' we define a couple of structs to handle network requests and responses to the front-end and back respectfully. The Response struct holds the HTTP status, the packet headers, the body and a boolean if bytes. This struct has some functions to set these fields and to send them out with the function 'send_contents(contents).' The Request struct has a start line string, and then a map for the headers and a body which is a string of bytes. This is used when parsing requests from the front end. The start line value indicates what the user is trying to do. We have a massive match case statement in main.rs to handle all of our endpoints.

Our communication to external API endpoints is done via the Cargo Crate, "reqwest," and use included functions in conjunction with our stored API keys to build headers to authorize our request and we parse the return into a request to the front-end. In some cases such as as Checkerboard, we also update our database with information. 

# Front-end (Java-Script/HTML/CSS)

The Java-Script side of things is a bit more simple in comparison, as there is less abstraction. We have a CSS file and a handful of HTML and JS files that get passed to the client when they connect. The front-end utilizes a DOM management approach meaning that Bronson is effectively one page that has functions that change it's given state around to various tools. The web interface utilizes localStorage and sessionStorage inside the browser, when a user connects to the dashboard we initialize a couple of things here, more info below. We also have an alternative 'index.html' called 'index_admin.html' that utilizes JQuery to grab the contents of 'index.html' but include higher level tools on top of it. 

## Local/Session Storage (bronson-manager.js)

A massive element of the front-end is initializing data within local and session storage on the end-user machine. We use these entries to store and cache response based on the state of the user machine and where they are on the website. It is also critical in creating requests that are sent to the front end. When a user connects to the site and hits the dashboard we request a substantial amount of information about campus into the browser. The entries used are as follows:
#### Local Storage
- campData
- leaderboard
- spares
- zoneData
#### Session Storage
- cbBody (UNUSED)
- cbHideBool
- CheckerBoard_html
- CheckerBoard_stash
- db_checker
- JackNet_html
- JackNet_stash
- jnBody (UNUSED)

The idea is that things in local storage are there because they benefit from persistent storage on the user's machine while session storage items have a short life span and can be lost without losing functional behavior.
The items in local storage are used to build requests to the back-end and load items on the dashboard. "CampData" is used to populate options across the tools. The drop down in JackNet uses this object to populate buildings and Checkerboard uses this to create the topper table of contents. It also uses the "zoneData" object to know what buildings are in a given zone and iterates through that to build requests for the back-end. The big reason we like this is because it keeps the possible options up to date with what the back-end can handle. If for some reason a building is removed, it will propigate through to the front end because of it being updated. Items like the leaderboard and the zone overview on the dashboard rely on being updated frequently and we pull the most recent updates for those objects every time the user hits the dashboard. The items in session storage deal with preserving tool pages while jumping around and stashing responses from the back-end when the page it was called for is no longer active. This is indicated by the tab label pulsing. 

<div align=center>
<img width="664" height="817" alt="image" src="https://github.com/user-attachments/assets/553b528c-e17d-4bac-8a9b-494ba9136064" />
</div>

All of these behaviors are defined in 'bronson-manager.js,' think of this file as a global controller for the behind the scenes when managing local storage objects and working with them. Functions in both 'Checkerboard.js' and 'JackNet.js' utilize functions defined here. 

<div align=center>
<img width="750" height="325" alt="image" src="https://github.com/user-attachments/assets/994500f2-f9f1-4d98-b375-7c9c3239cd6d" />

</div>

In addition, bronson-manager.js contains alot of functions used in building the dashboard when it is loaded. These are functions that build the HTML elements for the schedule and the overview and the leaderboard. We set the default dashboard values in this file as well.

## CheckerBoard
<div align=center>
<img width="666" height="424" alt="image" src="https://github.com/user-attachments/assets/6db1a1ad-5ed4-48d6-9fff-e7749775fcc5" />
</div>

Similar to JackNet, Checkerboard has tiles (or rather sections) for each building. When a user selects a zone and clicks 'run,' we get a iterate through zoneData from local storage and for each building found we send a request to the back-end for it to be sent to the Talem3 LSM API. We also construct a topper in the output field set. This displays the zones selected and each building in the zone. When the response is received we update the topper sub-entry for that given building. This update replaces the 'loading' text with a percentage bar and how many rooms were checked. 

<div align=center>
<img width="700" height="200" alt="image" src="https://github.com/user-attachments/assets/47a405b5-917c-4eb7-8312-7cfef32f77a1" />
</div>

In addition, below the topper there is an output list where responses are appended to with more detail about the room's and if they need checked and their current availability. Back to the topper, on each building tile, there is a click listener that takes the user to that building's section in the detailed output below. This is also why a jump to top is included in each building header. In the options bar, there is a toggle for showing checked rooms to make it easier for a tech to find a list of things to do. This toggle's state is also stored in SessionStorage as 'cbHideBool.'

<div align=center>
<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/c808760b-09b3-435b-bbb0-54445e2ca095" />
</div>

## JackNet
<div align=center>
<img width="700" height="600" alt="image" src="https://github.com/user-attachments/assets/2915a336-6b97-46d5-9ebc-ec054912275a" />
</div>

The user has the ability to select devices that we have in every classroom and for a specific building or all buildings. Along with the ability to export the resulting response as a csv. When 'All Buildings' is selected, we create a list of building abbreviations from the cached hash-map, this ensures that we will not be asking for something that does not exist on the back-end. We iterate through buildings and wait for each one before sending the next. When we receive a response, it's contents are printed to the console, the console / text-area formatting is meant to replicate the csv export. There are visualizer tiles that are appended to the div. These tiles are collapsible and are presented in two columns and revert to single column if the window gets smaller. This tile has a horizontal scrollbar and presents a building response in the form of a grid. 

![image](https://github.com/user-attachments/assets/23417ba1-ab1f-4ad8-8a26-7bc0f0258895)

Making an easy to read visualization of a room and it's contents and whether or not it can be found on the network. However, just because we don't see it on the network, does not necessarily mean it is not functioning correctly. This is the downfall of JackNet and we need to utilize SNMP on room cores/processors to build reliable diagnostic information.

## CamCode
![image](https://github.com/user-attachments/assets/92dd22f3-5b35-4804-8ed2-59317c267282)

This is probably the simplest tool in the suite as it effectively is a locked down file browser where the user is only allowed to download files from it. The back-end just navigates through the directory and returns lists of directories that get formulated into the drop down that the user sees. When a building is selected, it sends a call to the back end to get the directories within that building and then loads the secondary drop down with those fields. There are highlighting indicating the entries inside the directory. When a room is loaded, it pulls the contents of that room and displays it in a list. Sub-directories are brown, zip files are green, other files are blue. The user can go into sub-directories and download files. Note that zip files are green because that is how we want these code backups to be stored and make things easy to reupload to a proc. ALSO note that we do not have any Q-SYS code in this database at the moment. However with time we hope to fix this drawback. The original purpose of CamCode was to generate Q-SYS files, however that was deemed not feasable for the time we had. So in the code database 'cc-altmode.js' is what CamCode actually is and acts as a database for CamCode. Note that it requires "CFM_Code" in the back-end.

## CSS

I cannot sugarcoat it, CSS here is a mess. At least to me it is, but I wrote it so it's my fault. Anywho, we have ALOT of classes and animiations in play with Bronson. I made a custom asset for the tab's and we reuse the tab mechanism quite frequently around the site. While this work resulted in a rather nice looking set of pages, we now have a very large CSS file of a lot of random stuff. CSS likes to follow a bit of a hierarchy where objects inherit properties from it's parent, doing this keeps things simple and when things change you can attach a specific ID to an element and override the parent properties. Unfortunately, we underutilized the inheritance of objects and most objects were given a class that was then defined in the CSS. resulting in a very large file. We are making optimizations here and there to improve readability but that is why we have comments and sections of files. 

### Layouts

Bronson as a holistic item seems like a perfect mobile app, a tech is on the go doing roomchecks, walks into a building and wants to know where they can go or check what spares are in the office while walking back into the office. Or using the hamburger menu to access TimeClock to clock-in. It would be great to use it on a phone! So. I painfully tried my best to make it look good on the phone. To do this I was using the emulated phone view within browsers while developing this and added conditional statements within the CSS to switch the layout of the page depending if the user was on mobile or desktop. For instance here is an example of how the dashboard changes and the CSS that does it.

```css
@media (max-width: 1250px) {
    .db_leader {
        grid-column: 8/11;
    }
    .db_schedule {
        grid-column: 1/-1;
    }
    .db_checker {
        grid-column: 1/4;
    }
    .db_spares {
        grid-column: 1/4;
    }
    .db_checker progress {
        width: 92%;
    }
    .db_checker p {
        font-size: 15pt;
        margin: 0px 0pc 0px 0px
    }
}
```

When the browser window size is less than 1250px, we reshuffle the grid-layout to remove the sides of the page and fill the whole thing. This is how we can have a different layout on desktop vs mobile. I recommend doing this like this because I tried to write CSS that worked for both desktop and mobile view, it is a hard balance where changing one thing for mobile view breaks it for the desktop view and so on. Editing CSS is not an easy job and it is hard to walk away until it looks like how you want it to. It is also hard to stop when something looks broken. It is very easy to spend alot of time spinning wheels, that's what I am trying to say. So please save some time and make conditional statements like the one above to avoid losing too much time.

### Animations
There are a nice set of animations utilized across the board. We have one for clicking a tab and moving pages, moving the hamburger out from the side, a pulsing tab label, and some hover over animations. These are achieved by adding classes to an element's classList or taking them away. These classes require a 'transition' property to be given (in ms) and whatever the new classes sizing/position/color/etc is, it will fade into the new properties. The example I have selected to showcase this is the tab animations:

```css
.toolTab:hover {
    text-decoration: none;
    transition-duration: 0.1s;
    transform: matrix(1,0,0,1.1,0,-1.5);
    background: transparent;
    filter: hue-rotate(10deg);
}

.toolTab:active {
    background: transparent;
    transform: matrix(1,0,0,.7,0,4);
    transition-duration:.1s;
    filter: hue-rotate(35deg);
    padding-top:0px;
    box-shadow: none;
    /* border: none; */
}

.toolTab:active span {
    transform: matrix(1,0,0,1.5,0,-30);
    top: 4px;
    bottom: -3px;
    left: 14px;
    padding: 0px 0px 0px 0px;
    transition-duration: .1s;
    border: none;
}
```

# Admin Tools
Admin Tools in Bronson are a little odd, I touched on the alternate 'index.html' file being served in the beginning of the Front-end section but I feel it is necessary to go into more detail regarding how it works and the tools featured, including the terminal which is deeply intertwined with the back-end. For this reason, admin tools are given there own section here. 

The main difference with the admin mode is the inclusion of the terminal in the footer of the page and a new tab at the top labeled "Admin Tools." This new tab brings out a page with (as of writing this) two tools with tabs similar to the main Bronson header. When a user connects to Bronson, we cross check the user field in the cookie with our user table in the database to find what permissions they should have and distribute the appropriate index file.
- 7, Full Administrative Privilege
- 6, Student Lead Tech
- 0, Read Only

There are currently five tabs within the 'Admin Tools.' There is a message editor, allowing Admins to update the dashboard message. A schedule Editor to manage technicians and their schedules. Database Editor, managing the internal database of rooms and inventories, along with an upload page for room schedules from CSV Report Exports from 25Live. Alias Editor, where we define and remedy naming incontinuities between LSM and 25Live and Bronson, along with the ability to give alternative naming schema with devices in JackNet. Finally, a diagnostics tool to look at inconsistencies between Bronson and LSM and what could be done to remedy them (or finding Alias targets).

The idea being that the student lead tech being able to edit schedules but not edit the message board.

<div align=center>
<img width="598" height="535" alt="image" src="https://github.com/user-attachments/assets/92d9d952-b31e-43f2-a327-daa033e84faa" />
</div>

In addition to being served 'index_admin.html,' admin users also receive an extra JavaScript file called "admin_tools.js" which contains the functions relating to administrative tools. The reason we do this is because we do not want normal users to have access to functions that can alter our database. There are some quirks to the admin mode such as the need for a sleep function to allow for JQuery to pull the content required by the normal index file. 
Setting the message editor is very simple as we are just replacing the dashboard message stored in the database with what is written in the admin tool page. 

The schedule editor is a bit more complex as we are parsing the tech JSON and converting it into blocks for each 30 minute time stamp. I will admit that the way I am storing the schedule is a little goofy. For example, a tech object look's something like this
```JSON
"Tech One": {
        "Name": "Tech One",
        "Assignment": "Zone 1",
        "Schedule": {
            "Monday": "8:00AM - 3:30PM",
            "Tuesday": "8:00AM - 3:30PM",
            "Wednesday": "8:00AM - 3:30PM",
            "Thursday": "8:00AM - 3:30PM",
            "Friday": "8:00AM - 3:30PM"
        }
    }
```

Which we take and create an HTML Element that looks like this:

<div align=center>
<img width="1000" height="140" alt="image" src="https://github.com/user-attachments/assets/65e142ba-837b-4938-9aa7-d891126dc408" />
</div>

When iterating through the tech schedule we toss each object into the function 'makeTechEditTable(techObj)' and that adds the html to the page with all the buttons and onclick listeners that you see in the image above. When a button to save is clicked it rebuilds the JSON from the current tables on the page and sends it to the back end and replaces it in the database. On this tool there is an alternative mode for remove technicians from the schedule object.

There are 

# Interesting (Strange) Code to Highlight

This section of the page is reserved for code blocks that are strange but we are keeping. For instance, I used an arc-tangent function to specify how many spaces pad between the name and the number of room checks in the roomcheck leader board. I wanted some way to return the number of spaces for a given window size and manipulate a function with a floor and ceiling (arctan) where it takes the screen width as an input and outputs a comfortable number of spaces using a function of magic numbers. 

```js
// Leaderboard
function setLeader(jsonValue) {
    // button can be '90days','30days', and '7days'
    let leader = JSON.parse(localStorage.getItem("leaderboard"))[`${jsonValue}`];
    // get button ID
    let buttonId = "";
    switch (jsonValue) {
        case '90days':
            buttonId = "SemesterButton";
            break;
        case "30days":
            buttonId = "MonthButton";
            break;
        case "7days":
            buttonId = "WeekButton";
            break;
        default:
            console.warn("Faulty Leaderboard Behavior Detected, Unsupported Time Option");
            return;
    }

    let current = document.getElementsByClassName("leader_selected");
    if (current.length != 0) {
        current[0].classList.remove("leader_selected");
    }
    let newCurrent = document.getElementById(`${buttonId}`);
    newCurrent.classList.add("leader_selected");
    // number of characters per row
    //const COL_LIMIT = 28; // 28 Columns On Mobile, 41 On desktop.
    //let r = window.innerWidth / window.innerHeight;
    //let col = Math.round(COL_LIMIT * (COL_LIMIT*r) / 41) - 3;
    let col = Math.round(4*Math.atan(1/70*window.innerWidth - 23.6) + 32);
    // print
    let leaderString = "";
    for (let i=0; i<leader.length; i++) {
        let n = col - leader[i].Name.length;
        let spacer = n > 0 ? " ".repeat(n) : "";
        leaderString += `${i+1}. ${leader[i].Name}: ${spacer}${leader[i].Count}\n`;
    }
    let leaderboard = document.getElementById("leaderboard");
    leaderboard.innerHTML = leaderString;
    return;
}
```

