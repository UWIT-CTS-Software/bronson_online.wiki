Bronson is a web application designed to be hosted in a UNIX environment. We use rust on the backend and then vanilla javascript and html/css on the frontend.

---

# Frontend

## HTML files

- ### index.html
Main HTML file, contains the references to all the tool's respective javascript and the default layout for the page onload. It establishes our DOM and the attributes we manipulate accross all the tools.
We define the head and body of the page to follow this archetecture:
1. program_board
    1. program_header
        1. hb_menu
        2. site_header
        3. middle_section
            1. middle_test (idk why this is here tbh)
                1. message_header
                2. tab_row
                    1. DBButton
                    2. CBButton
                    3. JNButton
                    4. CCButton
2. bug_report_modal
3. program_guts

Where the javascript files take the 'program_guts' div and the tools HTML will be applied through a onClick function defined inside a tab button.
Then we have our script references to tools. Below this we have an js snippet that keeps track of what tool is active and reloads that specific tool if included as a postfix on the URL.
These functions are defined in index.html
- toggleMenu()
- setDashboard()
- initForm()
- terminateForm()

These handle the bugreport and the hamburger menu. The animations are defined within the CSS file, along with the buttons and many other aspects.

---

- ### index_admin.html

A variant file uses J Query to import the above information. The addition here is the implementation of a limited-terminal application in the footnote of the website, used for general maintenance (reload configuration file, etc). This is only accessed when login is labeled as admin.

---

- ### login.html

Prompts the user with a login pop-up

---

- ### 404.html

Very simple error page not found redirect

## Javascript

Each tool in Bronson has it's own file that contains it's endpoints with the backend and the HTML for each mode of operation. Note that we do have some legacy/unfinished .js files such as signing.js, wiki.js, and camcode.js. That are not referred to elsewhere in the program but we still feel some desire to flesh these out at some point, upon which this document would be updated to reflect new features (I hope).

---

- ### checkerboard.js

Uses Time, Cookie objects.
- run()
- cb_updateConsole(array)
- cb_fetchAlertConsole()
- cb_clearConsole()
- setChecker()

---

- ### jacknet.js

Data
 - CSV_EXPORT obj declared
 - setCSVExport(hns, ips, rms)
 - getData()
 - getBuildingList()
 - getRooms(buildingName)
 - getAbbrev(buildingName)
 - getSelectedDevices()
 - getSelectedBuilding()
 - pad(n, width, z)

Export
- runExport()
- downloadCsv(data)

Search
- PingPong(devices, building) 
- printPingResult(pingResult, building)
- runSearch()

HTML
- clearConsole()
- updateConsole()
- setJackNet()


---

- ### cc-altmode.js

Data
 - cfmFiles()
 - getCFMF(filename, classtype)
 - downloadFile(s, fn)

HMTL-CFM
 - getCFMBuildingSelection()
 - cfmGetBuildingRoom()
 - setFileBrowser(header, files)
 - populateFileList(list)
 - populateDropdown(list)
 - updateRoomList()
 - setCrestronFile()

fetch
 - getCFM_BuildDirs()                     flag: "cfm_build"
 - getCFM_BuildRooms(sel_building)        flag: "cfm_build_r"
 - getCFM_FileDirectory(building,rm)      flag: "cfm_c_dir"
 - getCFM_File(filename)                  flag: "cfm_file"
 - getCFM_Dir()                           flag: "cfm_dir"

---

- ### terminal.js

- setTerminal()

---

# Backend

### Main.rs

Backend

    - main()

When the program is started we extract secret keys from our file (not found in the repo for obvious reasons). We process the possible flags for how the application will run, local, public, and debug. Then we generate the room hash map as variable 'rooms'. Then we start the TcpListener for public/private address. Private address is used for developing and testing. It uses '127.0.0.1::7878' and we use that to connect to the application. When it's public we use the IP given on the network, which will need to be given a redirect by networking. We now initialize our thread pool and our cookie jar.\
We then have the thread listener waiting for new incoming connections to which it provides cookies, a stream, and a clone of rooms and keys.

    - gen_hashmap() -> HashMap<String, Room>

Loads a hashmap of relevant data of the rooms using both the room.csv and the campus.csv file.

    - clone_map(source: HashMap) -> HashMap

    - handle_connection(stream: TcpStream, cookie_jar: Arc<Jar>, rooms: HashMap) -> Option

    - process_buffer(buffer: mut [u8]) -> String

    - find_enclosed(s: String, delimeters: (char,char), include_delim: bool) -> String

    - print_type_of<T>(_: &T)

JackNet

    - execute_ping(buffer: mut [u8]) -> String

    - gen_hostnames(sel_devs: Vec<String?, sel_b: String, bd: BuildingData) -> Vec<String>


ChkrBrd

    - construct_headers() -> HeaderMap

    - check_schedule(room: Room) -> String

    - check_lsm(room: Room) -> String

CamCode

-- Helpers ------------------------------

    - dir_exists(path: &str) -> bool

    - is_this_file(path: &str) -> bool

    - is_this_dir(path: &str) -> bool

    - find_files(building: String, rm: String) -> Vec<String>

    - get_dir_contents(path: &str) -> Vec<String>

    - get_origin(buffer: mut [u8]) -> String

-- Handlers -----------------------------

    - cfm_build_dir(buffer: mut [u8]) -> String

    - cfm_build_rm(buffer: mut [u8]) -> String

    - get_cfm(buffer: mut [u8]) -> String

    - get_cfm_file(buffer: mut [u8]) -> String

    - get_cfm_dir(buffer: mut [u8]) -> String

Wiki
    - w_build_articles(buffer: mut [u8]) -> String

---

### lib.rs

thread

serde

fnBox
	call_box

job
	message
	worker

threadpool
	new
	execute
	drop
		drop

buildingData

Building

PingRequest

jack_ping

CFMRequest

CFMRoomRequest

CFMRequestFile

GeneralRequest

---

### jack_ping.rs

simple module implementing a ICMP ping using a String as an input.

---

### campus.json

---

### roomConfig.csv

