Welcome to the bronson_online wiki!

This project was started during the summer of 2025 by Jack Nyman and Alex Bryan. This web application is designed to provide the Classroom Technology Support team at the University of Wyoming. We have three main tools here but we hope that others will come and add more and this wiki is to help provide resources on each of the established tools and how one could implement a new tool.

# Tools

## Checkerboard

This application pulls the room schedule for every classroom in a given zone. We interface with the 25Live API to retrieve the classroom schedules as well as the LSM API to pull in the most recent room check time. This provides a simple and fast way to direct students and improve our proactive room maintenance.

## JackNet

This application will take in a list of devices and a building located on campus. We use a static JSON file that is generated using data stored within our inventory database in LSM. This ensures our device counts and what we are looking for. When a call is received from the front end we use a pre-generated dictionary of host names (using the static JSON when the application is started). It then uses an ICMP ping on the AV VLAN to search for all of the requested devices (using our established naming schema). If this schema changes someone will need to adjust the source code. As theses pings return back they are visualized on the web page as a grid of red and green colors.

## CamCode

This application is a code database of all the programs running on our crestron systems. This database was built out in the Spring of 2024 by Jack Nyman. We have a cascading dropdown that is updated everytime the building drop down is updated. Providing room numbers to chose from and explore. The files are color coded. Brown indicates a directory, Blue indicates a general file. Green indicates an archived zip, which is the prefered format for these systems and contain all the needed programs for a given system and works the best with our Crestron Toolbox software.

# Code Structure
Bronson is a web application designed to be hosted in a UNIX environment. We use rust on the backend and then vanilla javascript and html/css on the frontend.

---

### Frontend

---
---
#### HTML files

---

- ##### index.html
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
- ##### index_admin.html

A variant file uses J Query to import the above information. The addition here is the implementation of a limited-terminal application in the footnote of the website, used for general maintenance (reload configuration file, etc). This is only accessed when login is labeled as admin.

---
- ##### login.html

Prompts the user with a login pop-up

---
- ##### 404.html

Very simple error page not found redirect

#### Javascript

- ##### checkerboard.js

- ##### jacknet.js

- ##### cc-altmode.js

- ##### terminal.js

- ##### wiki.js

---
---

### Backend

#### Main.rs

---

#### lib.rs

---

#### jack_ping.rs

---

#### campus.json

---

#### roomConfig.csv

---

---

---

# Creating Your Own Tools
We really want this project to continue growing and become a daily utility for I.T. and we wanted to design this in such a way where we tab has it's own scope of functionality. We have a bit of a procedure laid out if you have an idea. We recommend thinking about the daily to-do and ways you can make your life easier and the lives of the people you are working with and direction will come.

## Define your tool
It is extremely helpful to know what you are asking and what you want back. For JackNet, we know what devices we want to look for and we know where. So we have an input for those things. This is why we have a JSON to define our domain of input. Then we know that we will get back a list of hostnames and a list of ip-addresses. How will this app look? what kind of input techniques make sense? A dropdown menu or a checkbox? What API's are you trying to use and what exactly do you need from them to do what you want to do. How will you handle these requests? Writing this all out before you get in the code will help alot.

## Create a branch
Branches keep the main code base safe and it lowers anxiety of breaking something important. Use them. This new branch for your new tool will need a couple things. 
1. Create a new javascript file for your tool in 'bronson_online/html-css-js/'
2. Modify 'index.html'
    1. Add a <script> tag pointing to 'NewTool.js'
    2. Create a new button following the structure for the other buttons. The onClick function will be defined in 'NewTool.js' as 'setNewTool().'
3. Write out 'NewTool.js' / Define your endpoints

Here you will provide an interface for your tool's inputs, this is a preliminary setup so do not worry too much on how it looks. The fancy visuals will be a later focus once you have established the functionality you want. Your endpoints refer to your HTTP requests. You will have one to pull whatever data is required to draw the page, with CamCode we pull the directories in 'CFM_Code' and store them within the buildings drop down. But we have not touched the backend just yet. Before we do that, we should define what requests we even want. CamCode (See 'cc-altmode.js') uses many fetch requests to the backend. Below we have a code snippet to illustrate how this code will work and a brief explanation

```js
/*
 __        _          _     
/ _|  ___ | |_   ___ | |__  
| |_  / _ \| __| / __|| '_ \ 
|  _||  __/| |_ | (__ | | | |
|_|   \___| \__| \___||_| |_|    
*/

// getCFM_BuildDirs()
//    "cfm_build"
async function getCFM_BuildDirs() {
    return await fetch('cfm_build', {
        method: 'POST',
        body: JSON.stringify({
            message: 'cfm_build'
        })
    })
    .then((response) => response.json())
    .then((json) => {
        return json.dir_names.sort();
    });
}

// getCFM_BuildRooms(sel_building)
//    "cfm_build_r"
async function getCFM_BuildRooms(sel_building) {
    return await fetch('cfm_build_r', {
        method: 'POST',
        body: JSON.stringify({
            building: sel_building
        })
    })
    .then((response) => response.json())
    .then((json) => {return json.rooms;})
}

// getCFM_FileDirectory
//    "cfm_cDir" Crestron File Manager Current Directory
async function getCFM_FileDirectory(building, rm) {
    return await fetch('cfm_c_dir', {
        method: 'POST',
        body: JSON.stringify({
            building: building,
            rm: rm
        })
    })
    .then((response) => response.json())
    .then((json) => {return json.names;});
}

// getCFM_File()
//   "cfm_file"
async function getCFM_File(filename) {
    return await fetch('cfm_file', {
        method: 'POST',
        body: JSON.stringify({
            filename: filename
        })
    })
    .then((response) => response.blob())
    .then((blob) => downloadFile(blob, filename));

// getCFM_Dir()
//   "cfm_dir"
async function getCFM_Dir(dirname) {
    return await fetch('cfm_dir', {
        method: 'POST',
        body: JSON.stringify({
            filename: dirname
        })
    })
    .then((response) => response.json())
    .then((json) => {return json.names;});
}
```
These are all the endpoints used in CamCode. We provide a header for the backend to know what kind of request it is receiving then a body containing it's method 'POST' or 'GET'. Generally POST means uploading and GET is downloading an object. This paradigm is not strictly enforced throughout the code base as of writing this. It certainly should be and it is important to know the industry standard. Anywho, the functions above are the only things communicating between the front end and the backend. We pull the initial directory and other ones with 'getCFM_BuildDirs()' and use this to populate our dropdown, then call it again to fill out the other room drop down with the function 'getCFM_BuildRooms(sel_building)' will give the room directories within the 'sel_building' directory. Then we have a function to pull all the files in a room directory ('getCFM_FileDirectory(building, rm)'). Then the other two functions are used when a user tries to download a file by clicking it or to open a directory within a room folder.

I welcome you to look at the code to see how these functions are handled and how the data in 'getCFM_FileDirectory()' is processed in order to display them on the screen.

4. Set up the back-end

Now that we have the front-end prepped we can structure our back-end operations. When we make requests to the backend we have a header (first_line_str) that tells the backend what it wants.

```rs
        // CamCode
        //  - CamCode - CFM Requests
        "POST /cfm_build HTTP/1.1\r\n"      => {
            let contents = cfm_build_dir(&mut buffer);
            send_contents(STATUS_200, contents, stream_clone, &buff_copy);
        },
        "POST /cfm_build_r HTTP/1.1\r\n"    => {
            let contents = cfm_build_rm(&mut buffer);
            send_contents(STATUS_200, contents, stream_clone, &buff_copy);
        },
        "POST /cfm_c_dir HTTP/1.1\r\n"      => {
            let contents = get_cfm(&mut buffer);
            send_contents(STATUS_200, contents, stream_clone, &buff_copy);
        },
        "POST /cfm_dir HTTP/1.1\r\n"        => {
            let contents = get_cfm_dir(&mut buffer);
            send_contents(STATUS_200, contents, stream_clone, &buff_copy);
        },
        "POST /cfm_file HTTP/1.1\r\n"       => {
            let contents = get_cfm_file(&mut buffer);
            let mut f = File::open(contents.clone()).unwrap();
            
            let mut file_buffer = Vec::new();
            f.read_to_end(&mut file_buffer).unwrap();
    
            let buf_content = read(&contents).unwrap();
            let length = buf_content.len();
            
            let response = format!("\
            {}\r\n\
            Content-Type: application/zip\r\n\
            Content-length: {}\r\n\
            Content-Disposition: attachment; filename=\"{}\"\r\n\
            \r\n",
                STATUS_200, 
                length, 
                contents
            );
            // Sends to STDOUT
            stream.write(response.as_bytes()).unwrap();
            stream.write_all(&file_buffer).unwrap();
            stream.flush().unwrap();
    
            println!("\rRequest: {}", str::from_utf8(&buffer).unwrap());
        },
```

This section here is only showing the CamCode functions we have shown above. Notice that we have another function call related to the given operation and we send back a response called 'contents.'

Now we can create a new section at the bottom of the file with some commented header to differentiate it from the rest of the code base and this section will be strictly related to your tool's functionality. 

```rs
//   cfm_build_dir() - post BUILDING dropdown
fn cfm_build_dir(_buffer: &mut [u8]) -> String {
    // Vars
    let mut final_dirs: Vec<String> = Vec::new();
    // Check for CFM_Code Directory
    if dir_exists(CFM_DIR) {
        println!("SUCCESS: CFM_Code Directory Found");
    }
    let cfm_dirs = get_dir_contents(CFM_DIR);
    // iterate over cfm_dirs and snip ../CFM_Code/
    // DO NOT INCLUDE DIRS w/ '_'
    let cut_index = CFM_DIR.len();
    for (_, &ref item) in cfm_dirs.iter().enumerate() {
        if (&item[(cut_index + 1)..]).to_string().starts_with('_') {
            continue; // ignore directories starting with '_'
        } else if is_this_file(&item) {
            continue; // ignore files
        }
        else {
            final_dirs.push((&item[(cut_index + 1)..]).to_string());
        }
    };
    // return file
    let json_return = json!({
        "dir_names": final_dirs
    });

    println!("----\n------\nEND OF get_cfm() FUNCTION\n------\n-----\n");
    return json_return.to_string();
}
```
This is the function that is called when the backend receives the header 'cfm_build'. We parse the input with a helper input and then prep a list of directories to send back as a json.

For more complicated calls through 3rd parties API's refer to Checkboard to see how to approach that.

5. Return to front end

Now that we have front end back end communication we can start processing everything on the front end to display our data how we want and whatever other transformations we may want to make. This is where you are kinda of on your own with whatever tool you are making. Keep in mind that changing a header on the frontend means changing it on the back as well.

6. Polish

When you have your baseline functionality where you want it, now is the time to make the presentation a bit more professional. This is working in HTML/CSS and will be just a matter of personal style. I challenge you to throw things at the wall and see what sticks and have some fun! I hope this guide helps understand this project and how it is structured and how to add to it as well.

I recognize that the way things are working here may not be structured in the best way possible, and I welcome any changes to our previous versions as there will always be ways to improve these things.