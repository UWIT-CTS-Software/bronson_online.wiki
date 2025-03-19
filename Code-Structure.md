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

---

- ### checkerboard.js

---

- ### jacknet.js

---

- ### cc-altmode.js

---

- ### terminal.js

---

- ### wiki.js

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

