Bronson is a web application designed to be hosted in a UNIX environment. We use rust on the back-end and then vanilla JavaScript and HTML/CSS on the front-end. This page is intended to explain the general structure of the entire web application. As of writing this, things are still moving around a bit, we are reworking the back end as well to implement a database to manage our outgoing API calls and such.

# Back-end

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

There are some downfalls with these JSON/CSV files, for instance, our rooms change. Because these files were built manually (or semi-manually with a python script) we need to update the corresponding CSV with changes. We are working on ways to update these files and their contents in a more painless manner.

### External Data Points

We are pulling data from a handful of places such as the Talem3 LSM API and sending ICMP ping requests. The LSM API is utilized in Checkerboard and the Leader board. These calls required the creation of API endpoints for our instance. We made three for the leader board (7 Days, 30 Days, and 90 Days) when the front end calls for leader board, it grabs all three of these endpoints and packs it into a JSON and sent along. Checkerboard is a bit more involved as we are now updating fields inside the database. Checkerboard takes the LSM name for a given building and returns an array of JSON that is parsed into the database and sent to the front end. While the back-end parses this information it also updates that buildings total room count and it's checked room count (This is pulled when a user loads the dashboard).

## Threading

On the back-end we have a thread-pool that listens for users and serves them HTML/JavaScript, these threads also make calls to external API's and carryout the act of pinging. At the moment we have six threads and when the server is started it mounts to a given IP address. Where we have a stream listener for HTTP requests.

## Requests
The back-end receives requests with a field that indicates a file or a function that packed and sent to the front end. These generally look like sending updated versions of the hash-map as described above. We pull the building object out of the hash-map and update the necessary fields with the results from an API call / ping. We pack this into a JSON struct and send it on. However camcode operates a little differently as it is just a code database for files.

# Front-end

The java-script side of things is simple in comparison, we have a CSS file and a handful of HTML and JS files that get passed to the client when they connect. After logging in they are redirected to the dashboard defined in 'index.html' that has general information and a leaderboard. We have two main components of the front-end the top banner that holds the bronson icon/menu and the tabs for each tool. Clicking a tool will trigger it's respective 'setTool()' function and change the other component, the program guts. This is where the user makes their request and where it's response is parsed and output in a readable fashion.

## JackNet
![image](https://github.com/user-attachments/assets/288a3f9e-7b67-4545-afd5-7b9cf2ee30fe)

The user has the ability to select devices that we have in every classroom and for a specific building or all buildings. Along with the ability to export the resulting response as a csv. When 'All Buildings' is selected, we create a list of building abbreviations from the cached hash-map, this ensures that we will not be asking for something that does not exist on the back-end. We iterate through buildings and wait for each one before sending the next. When we receive a response, it's contents are printed to the console, the console / text-area formatting is meant to replicate the csv export. There are visualizer tiles that are appended to the div. These tiles are collapsible and are presented in two columns and revert to single column if the window gets smaller. This tile has a horizontal scrollbar and presents a building response in the form of a grid. 

![image](https://github.com/user-attachments/assets/23417ba1-ab1f-4ad8-8a26-7bc0f0258895)

Making an easy to read visualization of a room and it's contents and whether or not it can be found on the network. However, just because we don't see it on the network, does not necessarily mean it is not functioning correctly. This is the downfall of JackNet and we need to utilize SNMP on room cores/processors to build reliable diagnostic information.

## CheckerBoard
![image](https://github.com/user-attachments/assets/6649eecd-662c-46a4-b826-593a1407025b)

Similar to JackNet, Checkerboard has tiles for each building, however it is presented in a sort of list. When a user selects a zone and hits run, we get a list of building abbreviations for each building in that given zone and send it to the back-end for it to interface with the Talem3 LSM API. We also construct a topper in the output fieldset. This displays the zones selected and each building in the zone. This is where we get the room-check data of the last time it was pinged. We iterate through a zone building by building. When a building is received we make an addition in the output for it. We also update the topper field for that given building. The update removes the 'loading' text and replaces it with a count of the rooms checked and a percentage bar. When a building comes back we also update some data structs in the session storage for the user. We add the rooms checked and number of rooms to a given zone. This data is then used whenever a user returns to the dashboard and it displays all the zones it has information on. (IE: when a user only runs zone1, only zone1 will appear on the dashboard.). On the topper, a user may notice that the cursor changes when hovering over a building. This is because there is a redirect that sends the user to that corresponding building in the page. This is also why a jump to top is included in each building header. Allowing for technicians to quickly jump around the page and find open rooms.

![image](https://github.com/user-attachments/assets/1fcc26f9-ed6d-4dc7-b2e0-6fffc2f60c2f)

## CamCode
![image](https://github.com/user-attachments/assets/92dd22f3-5b35-4804-8ed2-59317c267282)

This is probably the simplest tool in the suite as it effectively is a locked down file browser where the user is only allowed to download files from it. The back-end just navigates through the directory and returns lists of directories that get formulated into the drop down that the user sees. When a building is selected, it sends a call to the back end to get the directories within that building and then loads the secondary drop down with those fields. There are highlighting indicating the entries inside the directory. When a room is loaded, it pulls the contents of that room and displays it in a list. Sub-directories are brown, zip files are green, other files are blue. The user can go into sub-directories and download files. Note that zip files are green because that is how we want these code backups to be stored and make things easy to reupload to a proc. ALSO note that we do not have any Q-SYS code in this database at the moment. However with time we hope to fix this drawback. The original purpose of CamCode was to generate Q-SYS files, however that was deemed not feasable for the time we had. So in the code database 'cc-altmode.js' is what CamCode actually is and acts as a database for CamCode. Note that it requires "CFM_Code" in the back-end.

### Data Caching/Stashing
![image](https://github.com/user-attachments/assets/125a1c3b-8ce3-46e4-9619-4a81c43fc575)

When a user hits the dashboard a handful of things happen. They are served a copy of the current hash-map and that is used across the suite to generate a list of building names for the dropdown in JackNet and to construct the topper in checkerboard. This data manipulation is defined in the file 'bronson-manager.js'. But that is not it's only function as it also handles persistent tool tabs and handling results when a user moves to another tool before the request they just sent comes back. When a user leaves a tool, it's HTML is cached directly into the session storage. When they return, the program looks to see if this cache exists and loads it directly. Furthermore, if the user was in the middle of a request when they clicked off. The following responses will be 'stashed' into an array of responses. When a cached HTML is loaded, the program also checks that tools' respective stash. If it finds something, it throws all the stashed responses into the function that displays such responses. In addition when a stash is made, the tab containing that tool gets an asterix in the tab name to tell the user that something is waiting for them.



