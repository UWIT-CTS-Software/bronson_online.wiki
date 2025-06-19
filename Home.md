Welcome to the bronson_online wiki!

This project was started during the summer of 2025 by Jack Nyman and Alex Bryan. This web application is designed to provide the Classroom Technology Support team at the University of Wyoming. We have three main tools here but we hope that others will come and add more and this wiki is to help provide resources on each of the established tools and how one could implement a new tool of their own design. Another section of this wiki is dedicated to other ideas that we never implemented for whatever reason, to help inspire new students with a intermediate programing knowledge-base. 

# Dashboard (currently in-construction!)
As of writing this, the dashboard is incomplete/sad/maybe pathetic. However, we here at C.T.S. have a vision. The dashboard will have lot's of different things. The first would be a message announcement set by a privileged user. Followed by a zone break down, there could be some kind of animation when a user clicks a zone to show a drop-down of buildings and it's itemized percentages. If they would like itemized rooms and availability they will go to checkerboard (because that's that tool's job). It would also be nice to see a github push history color block style visualizer of small red and green squares tied to recent requests coming in on jackenet. (Still planing on ripping that out in favor of a SMNP service so be cautious as that structure is liable to change). On the right hand size there will be a column for a leader board of techs and room checks with various sorting options (by zone, etc). 

# Tools

## Checkerboard

This application pulls the room schedule for every classroom in a given zone. We interface with the 25Live API to retrieve the classroom schedules as well as the LSM API to pull in the most recent room check time. This provides a simple and fast way to direct students and improve our proactive room maintenance. It has a top section containing the zone(s) called and the buildings within a given zone. There is a percentage checked displayed here. This also allows the user to quickly jump to a list of rooms in that building within the zone (And back to the top of the page). 

## JackNet

This application will take in a list of devices and a building located on campus. We use a static JSON file that is generated using data stored within our inventory database in LSM. This ensures our device counts and what we are looking for. When a call is received from the front end we use a pre-generated dictionary of host names (using the static JSON when the application is started). It then uses an ICMP ping on the AV VLAN to search for all of the requested devices (using our established naming schema). If this schema changes someone will need to adjust the source code. As theses pings return back they are visualized on the web page as a tile that can be minimized or closed.

_Note:_ This tool has significant overhauls waiting for it. Once we have an instance of SolarWinds we will begin working on scrapping ICMP to utilize SNMP to give much more substantial/reliable information about our systems. There are serious flaws with using ICMP the way we are. If a device is misnamed, it will appear offline, same if it is on a local network. It can also lose packets, it is sometimes not good at being fast but that is likely a problem with how we are running that script. But using ICMP here for this problem is the weakest part of this entire web application. SNMP interfaces with the room processor and gives a report on every device connected to it. Include transfer rates, hostsnames, ip-addrs, MAC, and more and we can make a much more fleshed out interface to be a debug tool rather than a monitoring tool. An example would be one of the biamp receivers being online but refusing to pass the signal from the microphone and it could indicate to the user that rebooting that device would be the fix. There is a lot of potential in this and is very much worth all the time it would take to overhaul this tool.

## CamCode

This application is a code database of all the programs running on our crestron systems. This database was built out in the Spring of 2024 by Jack Nyman. We have a cascading dropdown that is updated everytime the building drop down is updated. Providing room numbers to chose from and explore. The files are color coded. Brown indicates a directory, Blue indicates a general file. Green indicates an archived zip, which is the prefered format for these systems and contain all the needed programs for a given system and works the best with our Crestron Toolbox software.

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
This is the function that is called when the back-end receives the header 'cfm_build'. We parse the input with a helper input and then prep a list of directories to send back as a json.

This is where you need to work on your back-end functionality, when you change something here you need to restart the program and recompile the whole project. Which is a little different as when tweaking the front-end we just need to refresh the page. But one of the reasons I think starting on the front-end first is important is because we are now receiving flags related to this new tool and we can start working on functionality and using 'println!()' statements to debug and what not. We should implement more strict logging mechanisms but that is a topic for the further development page.

For more complicated calls through 3rd parties API's refer to Checkerboard to see how to approach that.

5. Return to front end

Now that we have front end back end communication we can start processing everything on the front end to display our data how we want and whatever other transformations we may want to make. This is where you are kinda of on your own with whatever tool you are making. Keep in mind that changing a header on the front-end means changing it on the back as well.

6. Polish

When you have your baseline functionality where you want it, now is the time to make the presentation a bit more professional. This is working in HTML/CSS and will be just a matter of personal style. I challenge you to throw things at the wall and see what sticks and have some fun! I hope this guide helps understand this project and how it is structured and how to add to it as well.

I recognize that the way things are working here may not be structured in the best way possible, and I welcome any changes to our previous versions as there will always be ways to improve these things.

7. Make a report for approval

This is very important. Updating Bronson is not an easy task for us as it is never installed by us nor do we have access to the data center in which it is running inside. Because of this, any future updates need to be written out in a thoughtful way that explains what the new tool is doing, what it is accessing, including system space (ex: CamCode uses a local directory of code labeled "CFM_Code" and is not included in this repository.) and out of network calls or API calls to third party systems (ex: Checkerboard with LSM and 25Live). All of this needs to be prepared and organized for the network people.

9. Update Documentation!!!

We want this place to be useful and if something is out of date then this page, the page loses trust and it falls out of support and fades away. That would be a bummer as it is a great project to work on and get noticed by employers. Working on this project can teach you a lot of things without the stress of needing to worry about laying the ground works for an entire project yourself but is structured in such away where you can start to conceptualize making your own much projects outside of this (hopefully).

Writing documentation can be boring but it is really nice to write out all the components and help prepare those who come after you how to build something on top of what you have done. People will ask you questions about this project if you choose to work on it and it will help commit the details to memory. This project is also a lot of things to keep track of! (to me at least). Stay organized throughout the process and this will not be an issue at all, in some cases you may can just copy and paste the comments from your code. Just please make sure it is accurate to what is actually happening in the code. 

This is the very last thing before merging with main for a very good reason. As you are writing code things can change, even dramatically. Wait until you have a build that you are ready to throw on the data center. It takes awhile to update it and it is good practice, while writing documentation out for this I have discovered many many many things that I wanted to change. It is a good review tool as well as lowering the cost of maintenance in the future by those with fresh eyes.

10. Merge with Main

You're branch can now be deleted! Success!

---
