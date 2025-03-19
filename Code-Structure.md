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
                    2. CBuUtton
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

---

### lib.rs

---

### jack_ping.rs

---

### campus.json

---

### roomConfig.csv

