# as_xtf_GUI.py
This file acts as the Graphics User Interface (GUI) for the program. It uses PySimpleGUI and its dependencies. There are _30_ functions in the file.

`EAD_EXPORT_THREAD, MARCXML_EXPORT_THREAD, PDF_EXPORT_THREAD, CONTLABEL_EXPORT_THREAD, XTF_UPLOAD_THREAD, XTF_INDEX_THREAD` - these global variables act as the events for PySimpleGUI's threading feature - an example of which can be found here: [https://github.com/PySimpleGUI/PySimpleGUI/blob/master/DemoPrograms/Demo_Multithreaded_Write_Event_Value.py](https://github.com/PySimpleGUI/PySimpleGUI/blob/master/DemoPrograms/Demo_Multithreaded_Write_Event_Value.py)

## run_gui()
This function handles the GUI operation as outlined by PySimpleGUI's guidelines. There are 2 components
to it, the setup code and the _while_ loop.

### Parameters
1. defaults - (dict) a dictionary containing the data from defaults.json file, all data the user has specified as default

### Steps
#### Setup Code
gc.disable() disables garbage collection. The program re-enables gc when the while loop is running - this allows us to run multiple threads within the GUI to allow the user to interact with the GUI while background jobs are running (such as exports or uploads).

sg.theme() changes the theme of the GUI (colors, button styles, etc.).

1. as_username (str): user's ArchivesSpace username
2. as_password (str): user's ArchivesSpace password
3. as_api (str): the ArchivesSpace API URL
4. close_program (bool): if a user exits the popup, this will return true and end run_gui()
5. client (ASnake.client object): the ArchivesSpace ASnake client for accessing and connecting to the API
6. asp_version (str): the current version of ArchivesSpace
7. repositories (dict): contains info on all the repositories for an ArchivesSpace instance, including name as the key           and id # as it's value
8. resources (dict): contains info on all the resources for each repository where the key (int) is the repository # in ASpace and the value (list) is a list of strings for each resource # in ASpace
9. xtf_version (bool): user indicated value whether they want to display xtf features in the GUI

`if close_program_as is True` - if a user closes the initial popup, the program will exit without error

`if asp_version in pdf_broken` - if the `asp_version` matches any of those listed in `pdf_broken` list, then `asp_pdf_api` is set as False, otherwise true. This enables/disables a warning message displayed to a user in `pdf_layout`

`rid_box_len` (int): sets the length of the Resource Identifier text box in the GUI

`if xtf_version is True` - if a user on the first ASpace credentials popup indicates they want XTF features, then load the following variables using get_xtf_log()

1. xtf_username (str): user's XTF username
2. xtf_password (str): user's XTF password
3. xtf_host (str): the host URL for the XTF instance.
4. xtf_remote_path (str): the path (folder) where a user wants their data to be stored on the XTF host
5. xtf_indexer_path (str): the path (file) where the website indexer is located
6. close_program (bool): if a user exits the popup, this will return true and end run_gui()

Set `xtf_login_menu_button` (str)  and `xtf_opt_button` (str) - this sets the values as specific strings. If XTF is __not__ enabled, then an "!" is added to the front of the string, which in PySimpleGUI disables the buttons from being displayed. Otherwise, display the buttons 

`cleanup_default` (list) and `cleanup_options` (list) store the options if a user wants to specify what cleanup operations to run through cleanup.py.

#### GUI Layouts
`menu_def` sets the options for the toolbar menu.

`ead_layout` (list), `xtf_layout` (list), `marc_layout` (list), `contlabel_layout` (list), `pdf_layout` (list) all set the various layouts for their respective screens.

`simple_layout_col1` (list) and `simple_layout_col2` (list) divide the layout into two columns, the first being defined with the multiline input for resource identifiers, the second defining the above export layouts and Output console.

`layout_simple` (list) sets the layout for the GUI.

`window_simple` (PySimpleGUI class) sets the window for the main screen. Any variable with _window follows the same logic.

#### while loop
The way the loop works is that the program "reads" the Window we made above in the setup code and returns events and values (`event_simple` and `values_simple`). If a user clicks a button with a specific key as outlined in the layout, that is acted upon under the following `if` statements.

Note: gc.collect() re-enables garbage collection within the while loop, which allows the program to create multiple threads without experiencing fatal errors. Documentation for this issue can be found here: [https://pysimplegui.readthedocs.io/en/latest/#multiple-threads](https://pysimplegui.readthedocs.io/en/latest/#multiple-threads)

There are _42_ `if` statements in the while loop:
1. `if event_simple == 'Cancel' or event_simple is None or event_simple == "Exit":` - This exits the program 
for the user.
2. `if event_simple == "_EXPORT_EAD_RAD_":` This sets the screen to the EAD layout
3. `if event_simple == "_EXPORT_MARCXML_RAD_":` This sets the screen to the MARCXML layout
4. `if event_simple == "_EXPORT_PDF_RAD_":` This sets the screen to the PDF layout
5. `if event_simple == "_EXPORT_CONTLABS_RAD_":` This sets the screen to the Container Label layout
6. `if event_simple == "_REPO_DEFAULT_":` This is the 'SAVE' button, which saves the user's chosen repository as default in defaults.json.
7. `if event_simple == "_EXPORT_EAD_":` This activates searching ASpace, exporting, and cleaning the EAD.xml files. Under this are `if values_simple["_OPEN_RAW_"] is True:` which checks if the user selected the "Open raw ASpace exports" checkbox.
8. `if event_simple == "_EXPORT_ALLEADS_":` This activates taking all __published__ resources within the selected repository (or all repositories if using system admin) and exporting those resources as EAD.xml files.
9. `if event_simple == "_EAD_OPTIONS_" or event_simple == "Change EAD Export Options":` This is the 'EAD Export
Options' button.
10. `if event_simple == "Change EAD Cleanup Defaults" or event_simple == "Change Cleanup Defaults":` - activates a popup (window) where users can change the operations of cleanup.py script. Outlined in the toolbar menu (Edit)
11. `if event_simple == "_OPEN_CLEAN_B_" or event_simple == 'Open Cleaned EAD Folder':` - This is the 'Open
Cleaned EAD Folder' button. Opens clean_eads folder. Outlined in the toolbar menu
12. `if event_simple == "_OPEN_RAW_EXPORTS_" or event_simple == "Open RAW ASpace Exports":` - This is the
'Open Raw ASpace Exports' button. Opens the source_eads folder. Outlined in the toolbar menu and button
13. `if event_simple == "_EXPORT_MARCXML_":` This activates searching ASpace, exporting, and placing 
MARCXML files in the default folder or folder specified by the user
14. `if event_simple == "_EXPORT_ALLMARCXMLS_":` This activates taking all __published__ resources within the selected repository (or all repositories if using system admin) and exporting those resources as MARC.xml files.
15. `if event_simple == "_OPEN_MARC_DEST_":` This is the 'Open Output' button and will open the default
MARCXML folder or folder as specified by the user
16. `if event_simple == "_MARCXML_OPTIONS_" or event_simple == "Change MARCXML Export Options":` - This is the
button 'MARCXML Export Options'
17. `if event_simple == "_EXPORT_PDF_":` - This activates searching ASpace, exporting, and placing 
PDF files in the default folder or folder specified by the user
18. `if event_simple == "_EXPORT_ALLPDFS_":` This activates taking all __published__ resources within the selected repository (or all repositories if using system admin) and exporting those resources as PDF files.
19. `if event_simple == "_OPEN_PDF_DEST_":` - This is the 'Open Output' button and will open the default
MARCXML folder or folder as specified by the user
20. `if event_simple == "_PDF_OPTIONS_" or event_simple == "Change PDF Export Options":` - This is the
button 'PDF Export Options'
21. `if event_simple == "_EXPORT_LABEL_":` - This activates searching ASpace, exporting, and placing 
container label (.tsv) files in the default folder or folder specified by the user
22. `if event_simple == "_EXPORT_ALLCONTLABELS_":` This activates taking all __published__ resources within the selected repository (or all repositories if using system admin) and exporting those resources as contailer label (.tsv) files.
23. `if event_simple == "_OPEN_LABEL_DEST_":` - This is the 'Open Output' button and will open the default
container label folder or folder as specified by the user
24. `if event_simple == "_OUTPUT_DIR_LABEL_INPUT_":` - This is the folder where container label files are exported
25. `if event_simple == "_CONTOPT_HELP_":` - Opens a new tab in a user's browser to the Github Wiki/User Manual section
26. `if event_simple in (EAD_EXPORT_THREAD, MARCXML_EXPORT_THREAD, PDF_EXPORT_THREAD, CONTLABEL_EXPORT_THREAD):` This checks if the EAD, MARCXML, PDF, or Container Label export threads returned an event, in which case, re-enable export buttons on all screens
27. `if event_simple == EXPORT_PROGRESS_THREAD:` This initiates the progress meter for exporting and uploading files
28. `if event_simple == "Clear Cleaned EAD Export Folder":` - deletes all files in clean_eads. Outlined in the toolbar menu (File)
29. `if event_simple == "Clear EAD Export Folder":` - deletes all files in source_eads. Outlined in the toolbar menu (File)
30. `if event_simple == "Clear MARCXML Export Folder":` deletes all files in source_marcs. Outlined in the toolbar menu (File)
31. `if event_simple == "Clear Container Label Export Folder":` deletes all files in source_labels. Outlined in the toolbar menu (File)
32. `if event_simple == "Clear PDF Export Folder":` deletes all files in source_pdfs. Outlined in the toolbar menu (File)
33. `if event_simple == "Reset Defaults":` - will reset a user's default settings such as folders, options, login credentials
34. `if event_simple == "Change ASpace Login Credentials":` - runs the function `get_aspace_log()` to set ArchivesSpace login credentials. 
Outlined in the toolbar menu (Edit)
35. `if event_simple == 'Change XTF Login Credentials':` - runs the function `get_xtf_log()` to set XTF login credentials. Outlined in the toolbar menu (Edit)
36. `if event_simple == "About":` - displays a popup (really another window) describing info about the program version. Users can select the Check Github button, which will open a browser tab to the Github version page for the program. Outlined in the toolbar menu (Help)
37. `if event_simple == "User Manual":` - opens a new tab in a user's webbrowser to the [User Manual](https://github.com/uga-libraries/ASpace_Batch_Export-Cleanup-Upload/wiki/User-Manual) Wiki page.
38. `if event_simple == "_UPLOAD_":` - clicking the button Upload, opens the popup (window) for users to upload to XTF. Links out to xtf_upload.py to upload and execute an indexing of the most recent files to be uploaded
39. `if event_simple == "_DELETE_":` - clicking the button Delete, opens a popup (window) for users to select files listed on their XTF server to delete and execute an indexing of the files deleted
40. `if event_simple == "_INDEX_":` - This button re-indexes the XTF hostname specified by using a -index default.
41. `if event_simple == "_XTF_OPTIONS_" or event_simple == "Change XTF Options":` This button opens a popup letting the user modify XTF upload and indexing
options
42. `if event_simple in (XTF_INDEX_THREAD, XTF_UPLOAD_THREAD, XTF_DELETE_THREAD, XTF_GETFILES_THREAD):` - This checks if the XTF upload and index threads return an event and if so, re-enable the Upload and Index
Changed Records buttons
This will NOT do a clean index, but only indexing the any changed or new files added to the XTF remote path


## get_aspace_log()
Gets a user's ArchiveSpace credentials.

### Parameters
1. defaults - (dict) a dictionary containing the data from defaults.json file, all data the user has specified as default
2. xtf_checkbox (bool, optional): user input that is used to display XTF-related features in the GUI
3. as_un (str, optional): None  # user's ArchivesSpace username
4. as_pw (str, optional): None  # user's ArchivesSpace password
5. as_ap (str, optional): None  # the ArchivesSpace API URL
6. as_client (ASnake.client object, optional): None  # the ArchivesSpace ASnake client for accessing and connecting to the API
7. as_repos (dict, optional): None  # contains info on all the repositories for an ArchivesSpace instance, including name as the key and id # as it's value
8. as_res (dict, optional): contains info on all the resources for an ArchivesSpace instance, including repository name as key and list of resource ids as value
9. xtf_ver (bool, optional): None  # user indicated value whether they want to display xtf features in the GUI

### Returns
1. as_username (str): user's ArchivesSpace username
2. as_password (str): user's ArchivesSpace password
3. as_api (str): the ArchivesSpace API URL
4. close_program (bool): if a user exits the popup, this will return true and end run_gui()
5. client (ASnake.client object): the ArchivesSpace ASnake client for accessing and connecting to the API
6. asp_version (str): the current version of ArchivesSpace
7. repositories (dict): contains info on all the repositories for an ArchivesSpace instance, including name as the key and id # as it's value
8. resource_ids (dict): contains info on all the resources for each repository for an ArchivesSpace instance, including repository # as the key and a list of resource #s as strings as it's value
9. xtf_version (bool): user indicated value whether they want to display xtf features in the GUI

### Steps
This function gets a user's ArchiveSpace credentials. There are 3 components
to it, the setup code, correct_creds while loop, and the window_asplog_active while loop. It uses ASnake.client
to authenticate and stay connected to ArchivesSpace. Documentation for ASnake can be found here: 
https://archivesspace-labs.github.io/ArchivesSnake/html/index.html

#### Setup Code
    as_username = as_un
    as_password = as_pw
    as_api = as_ap
    client = as_client
    asp_version = None # ArchivesSpace version
    repositories = if the optional parameter `as_repos` is not fulfilled (using login for program start), set value as {"Search Across Repositories      (Sys Admin Only)": None}, if it is fulfilled (user changing login credentials within program), use `as_repos`
    xtf_version = True # checkbox for using XTF features set to true
    save_button_asp = "" - set to either " Save and Continue " or " Save and Close " depending on login or in-program window. It changes the language of the save button.
    window_asplog_active = True  # To help break from the login verification while loop
    correct_creds = False # To help break out of the login verification while loop
    close_program = False # If a user hits the X button, it passes that on to the run_gui() function which closes the program entirely.

#### while correct_creds is False
Yes, I know it's weird. This while loop keeps the ArchivesSpace
login window open until a user fills in the correct credentials and sets `correct_creds`
to True.

It sets the columns for the layout, the layout, and the window.

#### while window_asplog_active is True
The way the loop works is that the program "reads" the Window we made above in the setup code and returns events and values (event_log and values_log). The window takes the inputs provided by the user using `as_username = values_log["_ASPACE_UNAME_"]` for instance.

The try, except statement tries to authorize the user using the ArchivesSpace ASnake client, which is a package for handling API requests to ArchivesSpace. If it fails to authenticate, a popup is generated saying the credentials are incorrect. The cycle continues until the credentials are correct, or the user exits out of the login window. Also, if the credentials are correct, it will grab repository and resources info from ASpace to return for exporting.


## get_xtf_log()
Gets a user's XTF credentials.

### Parameters
1. defaults - (dict) a dictionary containing the data from defaults.json file, all data the user has specified as default
2. login (bool): determines whether window is on initial popup or within program. It changes the language of the save button
3. xtf_un (object, optional): None  # user's XTF username
4. xtf_pw (object, optional): None  # user's XTF password
5. xtf_ht (object, optional): None  # the host URL for the XTF instance
6. xtf_rp (object, optional): None  # the path (folder) where a user wants their data to be stored on the XTF host
7. xtf_ip (object, optional): None  # the path (file) where the website indexer is located

### Returns
1. xtf_username (str) 
2. xtf_password (str) 
3. xtf_host (str)
4. xtf_remote_path (str)
5. xtf_indexer_path (str)
6. close_program (bool)

### Steps
This function gets a user's XTF credentials. There are 3 components to it, the setup code,
correct_creds while loop, and window_xtflog_active while loop.
#### Setup Code
    xtf_username = xtf_un # XTF credentials to to be set later in the function
    xtf_password = xtf_pw # XTF credentials to to be set later in the function
    xtf_host = xtf_ht
    xtf_remote_path = xtf_rp 
    xtf_indexer_path = xtf_ip
    save_button_xtf = if login is true (a user starting the program), then assign the string "Save and Continue" to act as the button dialog in the GUI. Else, set as "Save and Exit"
    window_xtflog_active = True # To help break out of the GUI while loop
    correct_creds = False # To help break from the login verification while loop
    close_program = False # If a user hits the X button, it passes that on to the run_gui() function which closes the
    program entirely.

#### while correct_creds is False
This while loop keeps the ArchivesSpace login window open until a user fills in the correct
 credentials and sets `correct_creds` to True.

It sets the columns for the layout, the layout, and the window.

#### while window_asplog_active is True
The way the loop works is that the program "reads" the Window we made above in the setup 
code and returns events and values (`event_xlog` and `values_xlog`). The window takes the 
inputs provided by the user using `xtf_username = values_xlog["_XTF_UNAME_"]` for instance.

The try, except statement tries to authorize the user by checking the class variable 
`self.scp` in xtf_upload.py. This is only set if the connection to XTF is successful, found
in the function `connect_remote(self)` in xtf_upload.py. If it fails to authenticate, 
a popup is generated saying the credentials are incorrect. The cycle continues
until the credentials are correct, or the user exits out of the login window.


## get_eads()
Iterates through the user input and sends them to as_export.py to fetch_results() and export_ead().

### Parameters
1. input_ids - (list) a list of user inputs as gathered from the Resource Identifiers input box
2. defaults - (dict) a dictionary containing the data from defaults.json file, all data the user has specified as 
default
3. cleanup_options - (list) a list of options a user wants to run against an EAD.xml file after export to clean the file
4. repositories - (dict) a dictionary of repositories as listed in the ArchivesSpace instance
5. client - (ASnake.client object) a client object from ASnake.client to allow to connect to the ASpace API
6. values_simple - (list) a list of values as entered with the `run_gui()` function
7. export_all (bool): whether to pass URIs of all published resources to export

### Steps
This function iterates through the user input in the Resource Identifier text box on the left side of the screen and
sends them to as_export.py to `fetch_results()` and `export_ead()`.

`export_counter` (int): counts the number of times a successful export is carried out. This number is printed at the end of the function

`if "," in input_ids` - checks for commas or newlines in the Resource Identifier box and splits the input and adds it to a list
called `resources`. Otherwise, add resource identifiers to the `resources` list via splitlines

#### for input_id in resources:
The for loop begins by iterating through each user input as created in the resources list above. 
It then initializes a class instance of ASExport from as_export.py and runs the `fetch_results()`
function on each input. If an error occurs when fetching results, the class instance `self.error` will not be none
and an if-else statement will default to else, printing the error statement in the Output Terminal.

If there are results that both match and do not match exactly the input, those that did not match but were fetched
are added to `self.result` and printed.

For the singular result that matched, it is run against the class method `export_ead()`. If any errors are caught, the
if-else statement will determine if `self.error` is not none and print the error to the Output terminal. If no error
is detected, it will ask whether or not the user selected to run cleanup.py on the exported records and if the user
wants to keep the raw ASpace EAD exports.

`gui_window.write_event_value('-EAD_THREAD-', (threading.current_thread().name,))` - Returns an event and value to the main GUI thread, re-enabling the Upload and Index Changed Records buttons. This comes from PySimpleGUI's write_event_value update from July 2020. An issue can be found here: https://github.com/PySimpleGUI/PySimpleGUI/issues/3641 and demo found here: https://github.com/PySimpleGUI/PySimpleGUI/blob/master/DemoPrograms/Demo_Multithreaded_Write_Event_Value.py

If the user is exporting all resources, the function will not update the progress bar or return any of the threads. That is handled in `get_all_eads()`


## get_all_eads()
Iterates through resources set to Publish = True and sends them to get_eads() to fetch and export files.

### Parameters
1. input_ids (dict): contains repository ASpace ID as key and all published resource IDs in a list as value.
2. defaults (dict): contains the data from defaults.json file, all data the user has specified as default
3. cleanup_options (list): options a user wants to run against an EAD.xml file after export to clean the file.
        These include the following:
            "_ADD_EADID_", "_DEL_NOTES_", "_CLN_EXTENTS_", "_ADD_CERTAIN_", "_ADD_LABEL_", "_DEL_LANGTRAIL_",
            "_DEL_CONTAIN_", "_ADD_PHYSLOC_", "_DEL_ATIDS_", "_DEL_ARCHIDS_", "_CNT_XLINKS_", "_DEL_NMSPCS_",
            "_DEL_ALLNS_"
4. repositories (dict): repositories as listed in the ArchivesSpace instance
5. client (ASnake.client object): the ArchivesSpace ASnake client for accessing and connecting to the API
6. gui_window (PySimpleGUI Object): is the GUI window for the app. See PySimpleGUI.org for more info

### Steps
The function iterates through input_ids values, which is a list of dictionaries containing the repository # as their key and a list of strings with the resource ids. It then checks if the resource's publish status is set to True and if so, passes the info into `get_eads()`. If it's not set to publish, the resource is skipped and the counters for the progress meter are subtracted. It then prints the number of exports in the console window.

`gui_window.write_event_value('-EAD_THREAD-', (threading.current_thread().name,))` - Returns an event and value to the main GUI thread, re-enabling the Upload and Index Changed Records buttons. This comes from PySimpleGUI's write_event_value update from July 2020. An issue can be found here: https://github.com/PySimpleGUI/PySimpleGUI/issues/3641 and demo found here: https://github.com/PySimpleGUI/PySimpleGUI/blob/master/DemoPrograms/Demo_Multithreaded_Write_Event_Value.py


## get_ead_options()
Write the options selected to the defaults.json file.

### Parameters
1. defaults - (dict) a dictionary containing the data from defaults.json file, all data the user has specified as 
default

This function opens a window in the GUI that allows a user to choose specific export options. These options include:
   1. Include unpublished components (default is false)
   2. Include digital objects (default is true)
   3. Use numbered container levels (default is true)
   4. Convert to EAD3 (default is false)
   5. Keep raw ASpace Exports (default is false)
   6. Set raw ASpace output folder
   7. Clean EAD records on export (default is true)
   8. Set clean ASpace output folder
   
The function will write the options selected to the defaults.json file. Additionally, a user is alerted if Keep raw
ASpace Exports and Clean EAD records on export are set to false - the result of which will mean no 
file will be kept on export.


## get_cleanup_defaults()
Write the options selected to the defaults.json file.

### Parameters
1. cleanup_defaults - (list) a list of all the default values a user can select for cleaning an EAD.xml file
2. defaults - (dict) a dictionary containing the data from defaults.json file, all data the user has specified as 
default

### Steps
This function opens a window in the GUI that allows a user to choose what operations they want to run in order to
clean any exported EAD.xml files. These options include:
   1. `Add Resource ID as EADID` - Takes the resource identifier as listed in ArchivesSpace and
   copies it to the <eadid> element in the EAD.xml file.
   2. `Delete Empty Notes` - Searches for every `<p>` element in the EAD.xml file and 
   checks if there is content in the element. If not, it is deleted.
   3. `Remove (), [], {} from and Empty Extents` - Does 2 things. It deletes any empty `<extent>` elements and 
   removes non-alphanumeric characters from the beginning of extent elements. An example
   would be: `<extent>(13.5x2.5")</extent>`. This would change to `<extent>13.5x2.5"</extent>`.
   4. `Add Certainty Attribute` - Adds the attribute `certainty="approximate"` to all dates
   that include words such as circa, ca. approximately, etc.
   5. `Add label='Mixed Materials' to containers without label` - Adds the attribute `label='Mixed Materials'` to any container
   element that does not already have a label attribute.
   6. `Remove trailing . from langmaterial` - Removes the ending period on the <langmaterial> element.
   7. `Delete Empty Containers` - Searches an EAD.xml file for all container elements
   and deletes any that are empty.
   8. `Add Barcode as physloc Tag` - This adds a `physloc` element to an element when a container has
   a label attribute. It takes an appended barcode to the label and makes it the value
   of the physloc tag.
   9. `Remove Archivists' Toolkit IDs` - Finds any unitid element with a type that includes an 
   Archivists Toolkit unique identifier. Deletes that element.
   10. `Remove Archon IDs` - Finds any unitid element with an Archon unique identifier. Deletes that element.
   11. `Remove xlink Prefixes from Digital Objects` - Counts every attribute that occurs in a `<dao>` element. Removes `xlink:` prefixes in all 
   attributes.
   12. `Remove Unused Namespaces` - Removes any unused namespaces in the EAD.xml file.
   13. `Remove All Namespaces` - Replaces other namespaces not removed by `clean_unused_ns()` in the `<ead>` element with an empty
   `<ead>` element.

The function will write the options selected to the defaults.json file.


## get_marcxml()
Iterates through user input and sends them to as_export.py to fetch_results() and export_marcxml().

### Parameters
1. input_ids - (list) a list of user inputs as gathered from the Resource Identifiers input box
2. defaults - (dict) a dictionary containing the data from defaults.json file, all data the user has specified as 
default
3. repositories - (dict) a dictionary of repositories as listed in the ArchivesSpace instance
4. client - (ASnake.client object) a client object from ASnake.client to allow to connect to the ASpace API
5. values_simple - (list) a list of values as entered with the `run_gui()` function
6. gui_window (PySimpleGUI Object): is the GUI window for the app. See PySimpleGUI.org for more info
7. export_all (bool): whether to pass URIs of all published resources to export

### Steps
This function iterates through the user input in the Resource Identifier text box on the left side of the screen and
sends them to as_export.py to `fetch_results()` and `export_marcxml()`.

`export_counter` (int): counts the number of times a successful export is carried out. This number is printed at the end of the function

`if "," in input_ids` - checks for commas or newlines in the Resource Identifier box and splits the input and adds it to a list
called `resources`. Otherwise, add resource identifiers to the `resources` list via splitlines

#### for input_id in resources:
The for loop begins by iterating through each user input as created in the resources list above. 
It then initializes a class instance of ASExport from as_export.py and runs the `fetch_results()`
function on each input. If an error occurs when fetching results, the class instance `self.error` will not be none
and an if-else statement will default to else, printing the error statement in the Output Terminal.

If there are results that both match and do not match exactly the input, those that did not match but were fetched
are added to `self.result` and printed.

For the singular result that matched, it is run against the class method `export_marcxml()`. If any errors are caught,
the if-else statement will determine if `self.error` is not none and print the error to the Output terminal.

`gui_window.write_event_value('-MARCXML_THREAD-', (threading.current_thread().name,))` - Returns an event and value to the main GUI thread, re-enabling the Upload and Index Changed Records buttons. This comes from PySimpleGUI's write_event_value update from July 2020. An issue can be found here: https://github.com/PySimpleGUI/PySimpleGUI/issues/3641 and demo found here: https://github.com/PySimpleGUI/PySimpleGUI/blob/master/DemoPrograms/Demo_Multithreaded_Write_Event_Value.py

If the user is exporting all resources, the function will not update the progress bar or return any of the threads. That is handled in `get_all_marcxml()`


## get_all_marcxml()
Iterates through resources set to Publish = True and sends them to get_marcxml() to fetch and export files.

### Parameters
1. input_ids (dict): contains repository ASpace ID as key and all published resource IDs in a list as value.
2. defaults (dict): contains the data from defaults.json file, all data the user has specified as default
3. repositories (dict): repositories as listed in the ArchivesSpace instance
4. client (ASnake.client object): the ArchivesSpace ASnake client for accessing and connecting to the API
5. gui_window (PySimpleGUI Object): is the GUI window for the app. See PySimpleGUI.org for more info

### Steps
The function iterates through input_ids values, which is a list of dictionaries containing the repository # as their key and a list of strings with the resource ids. It then checks if the resource's publish status is set to True and if so, passes the info into `get_marcxml()`. If it's not set to publish, the resource is skipped and the counters for the progress meter are subtracted. It then prints the number of exports in the console window.

`gui_window.write_event_value('-MARCXML_THREAD-', (threading.current_thread().name,))` - Returns an event and value to the main GUI thread, re-enabling the Upload and Index Changed Records buttons. This comes from PySimpleGUI's write_event_value update from July 2020. An issue can be found here: https://github.com/PySimpleGUI/PySimpleGUI/issues/3641 and demo found here: https://github.com/PySimpleGUI/PySimpleGUI/blob/master/DemoPrograms/Demo_Multithreaded_Write_Event_Value.py


## get_marc_options()
Write the options selected to the defaults.json file.

### Parameters
1. defaults - (dict) a dictionary containing the data from defaults.json file, all data the user has specified as 
default

### Steps
This function opens a window in the GUI that allows a user to choose specific export options. These options include:
   1. Include unpublished components (default is false)
   2. Open output folder on export (default is false)
   3. Set output folder
   
The function will write the options selected to the defaults.json file.


## get_pdfs()
Iterates through the user input and sends them to as_export.py to fetch_results() and export_pdf().

### Parameters
1. input_ids - (list) a list of user inputs as gathered from the Resource Identifiers input box
2. defaults - (dict) a dictionary containing the data from defaults.json file, all data the user has specified as 
default
3. repositories - (dict) a dictionary of repositories as listed in the ArchivesSpace instance
4. client - (ASnake.client object) a client object from ASnake.client to allow to connect to the ASpace API
5. values_simple - (list) a list of values as entered with the `run_gui()` function
6. gui_window (PySimpleGUI Object): is the GUI window for the app. See PySimpleGUI.org for more info
7. export_all (bool): whether to pass URIs of all published resources to export

### Steps
This function iterates through the user input in the Resource Identifier text box on the left side of the screen and
sends them to as_export.py to `fetch_results()` and `export_pdf()`.

`export_counter` (int): counts the number of times a successful export is carried out. This number is printed at the end of the function

`if "," in input_ids` - checks for commas or newlines in the Resource Identifier box and splits the input and adds it to a list
called `resources`. Otherwise, add resource identifiers to the `resources` list via splitlines

#### for input_id in resources:
The for loop begins by iterating through each user input as created in the resources list above. 
It then initializes a class instance of ASExport from as_export.py and runs the `fetch_results()`
function on each input. If an error occurs when fetching results, the class instance `self.error` will not be none
and an if-else statement will default to else, printing the error statement in the Output Terminal.

If there are results that both match and do not match exactly the input, those that did not match but were fetched
are added to `self.result` and printed.

For the singular result that matched, it is run against the class method `export_pdf()`. If any errors are caught,
the if-else statement will determine if `self.error` is not none and print the error to the Output terminal.

`gui_window.write_event_value('-PDF_THREAD-', (threading.current_thread().name,))` - Returns an event and value to the main GUI thread, re-enabling the Upload and Index Changed Records buttons. This comes from PySimpleGUI's write_event_value update from July 2020. An issue can be found here: https://github.com/PySimpleGUI/PySimpleGUI/issues/3641 and demo found here: https://github.com/PySimpleGUI/PySimpleGUI/blob/master/DemoPrograms/Demo_Multithreaded_Write_Event_Value.py

If the user is exporting all resources, the function will not update the progress bar or return any of the threads. That is handled in `get_all_pdfs()`


## get_all_pdfs()
Iterates through resources set to Publish = True and sends them to get_pdfs() to fetch and export files.

### Parameters
1. input_ids (dict): contains repository ASpace ID as key and all published resource IDs in a list as value.
2. defaults (dict): contains the data from defaults.json file, all data the user has specified as default
3. repositories (dict): repositories as listed in the ArchivesSpace instance
4. client (ASnake.client object): the ArchivesSpace ASnake client for accessing and connecting to the API
5. gui_window (PySimpleGUI Object): is the GUI window for the app. See PySimpleGUI.org for more info

### Steps
The function iterates through input_ids values, which is a list of dictionaries containing the repository # as their key and a list of strings with the resource ids. It then checks if the resource's publish status is set to True and if so, passes the info into `get_pdfs()`. If it's not set to publish, the resource is skipped and the counters for the progress meter are subtracted. It then prints the number of exports in the console window.

`gui_window.write_event_value('-PDF_THREAD-', (threading.current_thread().name,))` - Returns an event and value to the main GUI thread, re-enabling the Upload and Index Changed Records buttons. This comes from PySimpleGUI's write_event_value update from July 2020. An issue can be found here: https://github.com/PySimpleGUI/PySimpleGUI/issues/3641 and demo found here: https://github.com/PySimpleGUI/PySimpleGUI/blob/master/DemoPrograms/Demo_Multithreaded_Write_Event_Value.py


## get_pdf_options()
Write the options selected to the defaults.json file.

### Parameters
1. defaults - (dict) a dictionary containing the data from defaults.json file, all data the user has specified as 
default
### Steps
This function opens a window in the GUI that allows a user to choose specific export options. These options include:
   1. Include unpublished components (default is false)
   2. Include digital objects (default is true)
   3. Use numbered container levels (default is true)
   4. Convert to EAD3 (default is false)
   5. Open ASpace Exports on Export (default is false)
   6. Set output folder
   
The function will write the options selected to the defaults.json file.


## get_contlabels()
Iterates through the user input and sends them to as_export.py to fetch_results() and export_labels().

### Parameters
1. input_ids - (list) a list of user inputs as gathered from the Resource Identifiers input box
2. defaults - (dict) a dictionary containing the data from defaults.json file, all data the user has specified as 
default
3. repositories - (dict) a dictionary of repositories as listed in the ArchivesSpace instance
4. client - (ASnake.client object) a client object from ASnake.client to allow to connect to the ASpace API
5. values_simple - (list) a list of values as entered with the `run_gui()` function
6. gui_window (PySimpleGUI Object): is the GUI window for the app. See PySimpleGUI.org for more info
7. export_all (bool): whether to pass URIs of all published resources to export

### Steps
This function iterates through the user input in the Resource Identifier text box on the left side of the screen and
sends them to as_export.py to `fetch_results()` and `export_labels()`.

`export_counter` (int): counts the number of times a successful export is carried out. This number is printed at the end of the function

`if "," in input_ids` - checks for commas or newlines in the Resource Identifier box and splits the input and adds it to a list
called `resources`. Otherwise, add resource identifiers to the `resources` list via splitlines

`gui_window.write_event_value('-CONTLABEL_THREAD-', (threading.current_thread().name,))` - Returns an event and value to the main GUI thread, re-enabling the Upload and Index Changed Records buttons. This comes from PySimpleGUI's write_event_value update from July 2020. An issue can be found here: https://github.com/PySimpleGUI/PySimpleGUI/issues/3641 and demo found here: https://github.com/PySimpleGUI/PySimpleGUI/blob/master/DemoPrograms/Demo_Multithreaded_Write_Event_Value.py

#### for input_id in resources:
The for loop begins by iterating through each user input as created in the resources list above. 
It then initializes a class instance of ASExport from as_export.py and runs the `fetch_results()`
function on each input. If an error occurs when fetching results, the class instance `self.error` will not be none
and an if-else statement will default to else, printing the error statement in the Output Terminal.

If there are results that both match and do not match exactly the input, those that did not match but were fetched
are added to `self.result` and printed.

For the singular result that matched, it is run against the class method `export_labels()`. If any errors are caught,
the if-else statement will determine if `self.error` is not none and print the error to the Output terminal.

If the user is exporting all resources, the function will not update the progress bar or return any of the threads. That is handled in `get_all_contlabels()`


## get_all_contlabels()
Iterates through resources set to Publish = True and sends them to get_contlabels() to fetch and export files.

### Parameters
1. input_ids (dict): contains repository ASpace ID as key and all published resource IDs in a list as value.
2. defaults (dict): contains the data from defaults.json file, all data the user has specified as default
3. repositories (dict): repositories as listed in the ArchivesSpace instance
4. client (ASnake.client object): the ArchivesSpace ASnake client for accessing and connecting to the API
5. gui_window (PySimpleGUI Object): is the GUI window for the app. See PySimpleGUI.org for more info

### Steps
The function iterates through input_ids values, which is a list of dictionaries containing the repository # as their key and a list of strings with the resource ids. It then checks if the resource's publish status is set to True and if so, passes the info into `get_contlabels()`. If it's not set to publish, the resource is skipped and the counters for the progress meter are subtracted. It then prints the number of exports in the console window.

`gui_window.write_event_value('-CONTLABEL_THREAD-', (threading.current_thread().name,))` - Returns an event and value to the main GUI thread, re-enabling the Upload and Index Changed Records buttons. This comes from PySimpleGUI's write_event_value update from July 2020. An issue can be found here: https://github.com/PySimpleGUI/PySimpleGUI/issues/3641 and demo found here: https://github.com/PySimpleGUI/PySimpleGUI/blob/master/DemoPrograms/Demo_Multithreaded_Write_Event_Value.py


## upload_files_xtf()
Uploads files to XTF.

### Parameters
1. defaults (dict): a dictionary containing the data from defaults.json file, all data the user has specified as default
2. xtf_hostname (str): the host URL for the XTF instance
3. xtf_username (str): user's XTF username
4. xtf_password (str): user's XTF password
6. xtf_remote_path (str): the path (folder) where a user wants their data to be stored on the XTF host
7. values_upl (dict?): the GUI values a user chose when selecting files to upload to XTF
8. gui_window (PySimpleGUI object): the GUI window used by PySimpleGUI. Used to return an event

### Steps
1. Initialize a RemoteClient class in xtf_upload.py
2. Fetch the local files locations as a list
3. Upload files using xtf_upload.py's bulk_upload() function
4. If the user selected a re-index to run: use xtf_upload.py's `execute_commands()` function to run a re-indexing on updated files only, not a clean re-index.
5. `gui_window.write_event_value('-XTFUP_THREAD-', (threading.current_thread().name,))` - Returns an event and value to the main GUI thread, re-enabling the Upload, Delete, Index Changed Records buttons. This comes from PySimpleGUI's write_event_value update from July 2020. An issue can be found here: https://github.com/PySimpleGUI/PySimpleGUI/issues/3641 and demo found here: https://github.com/PySimpleGUI/PySimpleGUI/blob/master/DemoPrograms/Demo_Multithreaded_Write_Event_Value.py


## delete_files_xtf()
Deletes files from XTF.

### Parameters
1. defaults (dict): contains the data from defaults.json file, all data the user has specified as default
2. xtf_hostname (str): the host URL for the XTF instance
3. xtf_username (str): user's XTF username
4. xtf_password (str): user's XTF password
5. xtf_remote_path (str): the path (folder) where a user wants their data to be stored on the XTF host
6. xtf_index_path (str): the path (file) where the textIndexer for XTF is - used to run the index
7. values_del (dict): the GUI values a user chose when selecting files to upload to XTF
8. gui_window (PySimpleGUI object): the GUI window used by PySimpleGUI. Used to return an event

### Steps
1. Initialize a RemoteClient class in xtf_upload.py
2. Fetch the local files locations as a list
3. Perform a `-rm` (remove) command using xtf_upload.py's `execute_commands()` function for each individual file in the list
4. If the user selected a re-index to run: use xtf_upload.py's `execute_commands()` function to run a re-indexing on updated files only, not a clean re-index.
5. `gui_window.write_event_value('-XTFDEL_THREAD-', (threading.current_thread().name,))` - Returns an event and value to the main GUI thread, re-enabling the Upload, Delete, Index Changed Records buttons. This comes from PySimpleGUI's write_event_value update from July 2020. An issue can be found here: https://github.com/PySimpleGUI/PySimpleGUI/issues/3641 and demo found here: https://github.com/PySimpleGUI/PySimpleGUI/blob/master/DemoPrograms/Demo_Multithreaded_Write_Event_Value.py


## index_xtf()
Runs a re-index of all changed or new files in XTF. It is not a clean re-index.

### Parameters
1. defaults (dict): contains the data from defaults.json file, all data the user has specified as default
2. xtf_hostname (str): the host URL for the XTF instance
3. xtf_username (str): user's XTF username
4. xtf_password (str): user's XTF password
5. xtf_remote_path (str): the path (folder) where a user wants their data to be stored on the XTF host
6. xtf_index_path (str): the path (file) where the textIndexer for XTF is - used to run the index
7. gui_window (PySimpleGUI object): the GUI window used by PySimpleGUI. Used to return an event

### Steps
1. Initialize a RemoteClient class in xtf_upload.py
2. Use xtf_upload.py's execute_commands() function to run a re-indexing on updated files only, not a clean re-index.
3. `gui_window.write_event_value('-XTFIND_THREAD-', (threading.current_thread().name,))` - Returns an event and value to the main GUI thread, re-enabling the Upload, Delete, Index Changed Records buttons. This comes from PySimpleGUI's write_event_value update from July 2020. An issue can be found here: https://github.com/PySimpleGUI/PySimpleGUI/issues/3641 and demo found here: https://github.com/PySimpleGUI/PySimpleGUI/blob/master/DemoPrograms/Demo_Multithreaded_Write_Event_Value.py


## get_remote_files()
Retrieves list of files from XTF remote path as entered upon XTF login screen.

### Parameters
1. defaults (dict): a dictionary containing the data from defaults.json file, all data the user has specified as default
2. xtf_hostname (str): the host URL for the XTF instance
3. xtf_username (str): user's XTF username
4. xtf_password (str): user's XTF password
5. xtf_remote_path (str): the path (folder) where a user wants their data to be stored on the XTF host
6. xtf_index_path (str): the path (file) where the textIndexer for XTF is - used to run the index
7. gui_window (PySimpleGUI object): the GUI window used by PySimpleGUI. Used to return an event

### Returns
1. remote_files (list): a sorted list of files retrieved from XTF remote path

### Steps
1. Initialize a RemoteClient class in xtf_upload.py
2. Use xtf_upload.py's execute_commands() function to run an ls command in the XTF remote path and run the sort_list() function to generate a list in human readable form.
3. `gui_window.write_event_value('-XTFGET_THREAD-', (threading.current_thread().name,))` - Returns an event and value to the main GUI thread, re-enabling the Upload, Delete, and Index Changed Records buttons. This comes from PySimpleGUI's write_event_value update from July 2020. An issue can be found here: https://github.com/PySimpleGUI/PySimpleGUI/issues/3641 and demo found here: https://github.com/PySimpleGUI/PySimpleGUI/blob/master/DemoPrograms/Demo_Multithreaded_Write_Event_Value.py


## get_xtf_options()
Set options for uploading and re-indexing records to XTF.

### Parameters
1. defaults - (dict) a dictionary containing the data from defaults.json file, all data the user has specified as default

### Steps
This function allows a user to select what options they want when uploading and re-indexing records in XTF. These
options include:
   1. Re-index changed records upon upload (default is true)
   2. Select source folder
   3. Change XTF Login Credentials - button that opens the XTF popup window

The function will write the options selected to the defaults.json file.


## open_file()
Takes a filepath and opens the folder according to Windows, Mac, or Linux.

### Parameters
1. filepath - (str) a filepath as input

### Steps
This function takes a filepath and opens the folder according to whichever Operating system the user is using including
Windows, Mac, and Linux.


## fetch_local_files()
Upload local files to remote host.

### Parameters
1. local_file_dir - (str) the local file directory path used to determine what file to use for uploading to XTF
2. select_files - a list of files to be uploaded to XTF

### Returns
1. (list): contains filepaths for files to be uploaded to XTF

### Steps
This function creates a list of the files to be uploaded to XTF, as written by Todd Birchard in his article
'SSH & SCP in Python with Paramiko', https://hackersandslackers.com/automate-ssh-scp-python-paramiko/


## setup_files()
Checks for directories in the current directory the GUI or .exe is located and tries to open defaults.json

### Returns
1. json_data (dict): contains data from defaults.json for user's default settings

### Steps
The function first gets the current working directory, then performs an os.walk(), iterating through the root, directories, and files looking for the following directories: clean_eads, source_eads, source_marcs, source_pdfs, source_labels. If any of the above are not found, the function create_default_folders() from setup.py is run.

It also attempts to open and load the data from defaults.json. If unable to, it will create a new defaults.json file with default values as assigned by the set_defaults_file() function from setup.py.


## sort_list()
Sorts a list in human readable order. Source: https://blog.codinghorror.com/sorting-for-humans-natural-sort-order/

### Parameters
1. input_list (list): a list to be sorted

### Returns
1. A list sorted in human readable order

### Steps
This function is taken from this source code: https://blog.codinghorror.com/sorting-for-humans-natural-sort-order/. See the source code for more info.


## start_thread()
Starts a thread and disables buttons to prevent multiple requests/threads.

### Parameters
1. function (function): the function to pass to the thread
2. args (tuple): the arguments to pass to the function with ending ,. Ex. (arg, arg, arg,)
3. gui_window (PySimpleGUI object): the GUI window used by PySimpleGUI. Used to return an event

### Steps
This function initiates a thread that is separate from the GUI thread by using the `threading` python library and the `.Thread` class. It then starts the thread and updates all the Export buttons in the GUI window across export options. It does not disable XTF options


## delete_log_files()
Checks the create time of logs and deletes those after 1 month

### Parameters
None

### Steps
The function checks if there is a "logs" directory in the current directory, then checks each file within the logs directory and if any files are 1 month old or older, they are deleted.


## if __name__ == "__main__"
Will run the `run_gui()` function with the json_data returned from setup_files().



# as_export.py
This script searches the ArchivesSpace database for a user-input resource identifier and can export 
EAD.xml, MARCXML, Container Labels (.tsv), and PDF files of the resource if found.

## Class ASExport
Interacts with the ASpace API to search for and retrieve records.
### Parameters
1. input_id (str): a string value the user generated from the Resource Identifier box in the GUI
2. repo_id (int): an integer that contains the number for which a repository is assigned via the ArchivesSpace instance
3. client (ASnake.client object): a client object from ASnake.client to allow to connect to the ASpace API
4. output_dir (str): a string of a filepath containing the folder a user wants files to be exported to

### Instance Variables
1. self.input_id (str): a string value the user generated
2. self.filename (str): the name assigned to the exported file, takes input_id and removes any "/"s
3. self.repo_id (int): an integer that contains the number for which a repository is assigned via the ArchivesSpace instance
4. self.resource_id (int): an integer that is the ArchivesSpace's assigned resource identifier found in the resource URI
5. self.resource_repo (int): an integer that is the ArchivesSpace's assigned respository identifier also found in a resource's URI
6. self.client (ASnake.client object): a client object from ASnake.client to allow to connect to the ASpace API
7. self.error (str): a string who's value is None unless an error occurs and is then populated with a string detailing the error
8. self.result (str): a string who's value is none unless an operation completes or multiple results are returned and is then populated with a string detailing the result(s)
9. self.filepath (str): a string that is the filepath where records will be exported to
10. self.output_directory (str): location of the output directory for the file"""
11. self.export_all (bool): whether exporting all records for a repository"""

## fetch_results()
This method searches ArchivesSpace for a resource that matches the self.input_id. If it matches with a resource, it then extracts the resource identifier and the resource repository number from the URI and assigns them to self.resource_id and self.resource_repo. If an error occurs, self.error will be populated with a string containing information about the error.

### Steps
1. If self.export_all is False, remove all non-alphanumeric characters using `id_combined_regex.sub()`
2. Check if self.repo_id is None, if not, search using that specific repository with this API endpoint:
'/repositories/{}/search'. If None, search across repositories with this API endpoint: '/search'. This was made because 
only system administrators can search across repositories. All other users have to have the right permissions set
within their repository to use the program.
   1. Method - get_paged() More documentation on this can be found in the ASnake
   readme: https://github.com/archivesspace-labs/ArchivesSnake#low-level-api
   2. Parameters:
       1. `"q": 'four_part_id:' + input_id` - q is the optional search query (str), we 
       include "four_part_id:" as that narrows our search to looking for the complete
       resource identifier. We add the input_id as a whole.
       2. `"type": ['resource']` - this specifies that we are looking for resources only
3. Go through all that is returned and append it to the list `search_results`. This happens because of ASnake's
get_paged() function, which returns a list of JSON results.
4. If self.export all is True, then generate a list of an single dictionary (do this to match expected format) that matches the input_id passed
5. If there are no results in `search_results`, generate an error in self.error. Else:
### for result in search_results
1. Begin counting the results and set `match_results` and `non-match_results` as dictionaries with URI's as keys and the resource title as their values.
2. `for key, value in json_info.items()` - the following is a little confusing, but the basic summary is we want to match the resource identifier as listed in ArchivesSpace with the user input (self.input_id). If the identifier is more than 1 part, we use regex to check all of the fields in the json record for id_0, id_1, etc. and grab the values found in those fields and combine them into a string called `combined_aspace_id`. Then we again remove all non-alphanumeric characters. If the user input and combined ArchivesSpace identifier match, get the URI for the resource, split it on "/"'s and take the last number as the value of `resource_uri` and the 3rd part [2] index as the `resource_repo`
3. Any results that fail this are put in the `non_match_results` dictionary.
4. Check if there are any results in `non_match_results` and not in `match_results` and return a value in self.error.
5. Check if there are any results in `non_match_results` and `match_results` and return the non_matched results in 
self.results


## export_ead()
Handles exporting EAD.xml files from ArchivesSpace.
### Parameters
1. include_unpublished=False - (bool) Optional parameter
2. include_daos=True - (bool) Optional parameter
3. numbered_cs=True - (bool) Optional parameter
4. ead3=False - (bool) Optional parameter

This function handles exporting EAD.xml files from ArchivesSpace. The steps for this 
function are as follows:

### Steps
1. Within a try, except statement, try to run a client.get (similar to request.get) to make a call to the ArchivesSpace API to export an EAD.xml file of a specific resource record.
    1. In the ArchivesSpace API, we use the endpoint 
    'repositories/{}/resource_descriptions/{}.xml' as documented here:
     https://archivesspace.github.io/archivesspace/api/#get-an-ead-representation-of-a-resource
    2. Parameters:
        1. `'include_unpublished': False` - doesn't include unpublished portions of the resource
        2. `'include_daos': True` - include digital objects
        3. `'numbered_cs': True` - include numbered container levels
        4. `'print_pdf': False` - do not export resource as pdf 
        5. `'ead3': False` - do not use EAD3 schema, instead defaults to EAD2002
2. `if request_ead.status_code == 200:` - check if request was successful
    1. Assign .xml to the end of self.filepath
3. `with open(filepath, "wb") as local_file:` - write the file's content to the 
source_eads folder and return the filepath and result


## export_marcxml()
Handles exporting MARCXML files from ArchivesSpace.
### Parameters
1. include_unpublished=False - (bool) Optional parameter

This function handles exporting MARCXML files from ArchivesSpace. The steps for this 
function are as follows:

### Steps
1. Run a client.get (similar to request.get) to make a call to the ArchivesSpace API to
export a MARC .xml file of a specific resource record.
    1. In the ArchivesSpace API, we use the endpoint 
    '/repositories/{}/resources/marc21/{}.xml' as documented here:
     https://archivesspace.github.io/archivesspace/api/#get-a-marc-21-representation-of-a-resource
    2. Parameters:
        1. `'include_unpublished': False` - doesn't include unpublished portions of the resource
2. `if request_ead.status_code == 200:` - check if request was successful
    1. Assign .xml to the end of self.filepath
3. `with open(filepath, "wb") as local_file:` - write the file's content to the 
source_marcs folder and return the filepath and result


## export_pdf()
Handles exporting PDF files from ArchivesSpace.
### Parameters
1. include_unpublished=False - (bool) Optional parameter
2. include_daos=True - (bool) Optional parameter
3. numbered_cs=True - (bool) Optional parameter
4. ead3=False - (bool) Optional parameter

This function handles exporting PDF files from ArchivesSpace. NOTE: This will work in ArchivesSpace 2.8.0. Any earlier
versions will not properly export! The steps for this function are as follows:

### Steps
1. Run a client.get (similar to request.get) to make a call to the ArchivesSpace API to
export a .pdf file of a specific resource record.
    1. In the ArchivesSpace API, we use the endpoint 
    'repositories/{}/resource_descriptions/{}.pdf' as documented here:
     https://archivesspace.github.io/archivesspace/api/#get-an-ead-representation-of-a-resource
    2. Parameters:
        1. `'include_unpublished': False` - doesn't include unpublished portions of the resource
        2. `'include_daos': True` - include digital objects
        3. `'numbered_cs': True` - include numbered container levels
        4. `'print_pdf': True` - exports resource as PDF 
        5. `'ead3': False` - do not use EAD3 schema, instead defaults to EAD2002
2. `if request_ead.status_code == 200:` - check if request was successful
    1. Assign .pdf to the end of self.filepath
3. `with open(filepath, "wb") as local_file:` - write the file's content to the 
source_pdfs folder and return the filepath and result


## export_labels()
This function handles exporting container label files from ArchivesSpace.

### Steps
1. Run a client.get (similar to request.get) to make a call to the ArchivesSpace API to
export a .tsv file of a specific resource record.
    1. In the ArchivesSpace API, we use the endpoint 
    'repositories/{}/resource_labels/{}.tsv' as documented here:
     https://archivesspace.github.io/archivesspace/api/#get-a-tsv-list-of-printable-labels-for-a-resource
2. `if request_ead.status_code == 200:` - check if request was successful
    1. Assign .tsv to the end of self.filepath
3. `with open(filepath, "wb") as local_file:` - write the file's content to the 
source_labels folder and return the filepath and result


# cleanup.py
This script runs a series of xml and string cleanup operations on an EAD.xml file. The
function `cleanup_eads` iterates through all the files in the folder source_eads
and creates a class instance of `EADRecord`, running a host of class methods on the 
EAD.xml file and returns it to the function, which writes the new file to the folder
clean_eads.

## Class EADRecord
Modify an EAD.xml file for web display and EAD2002 compatibility.
### Parameters
1. file_root - (lxml.Element object) an lxml.element root to be edited by different methods in the class

### Instance Variables
1. self.root - (lxml.Element object) an lxml.element root to be edited by different methods in the class
2. self.results - (str) a string that is filled with result information when methods are performed
3. self.eadid - (str) a string that contains the EADID for a record
4. self.daos - (bool) a boolean that determines whether there are digital objects in a record

This class hosts 14 different methods, each designed to modify an EAD.xml file according
to guidelines set by the Hargrett and Russell Libraries for display on their XTF finding
aid websites, as well as other measures to match some of Harvard's EAD schematron
checks. This produces an EAD.xml file that is EAD2002 compliant.

The following methods will be described briefly.
1. `add_eadid()` - Takes the resource identifier as listed in ArchivesSpace and
copies it to the <eadid> element in the EAD.xml file.
2. `delete_empty_notes()` - Searches for every `<p>` element in the EAD.xml file and 
checks if there is content in the element. If not, it is deleted.
3. `edit_extents()` - Does 2 things. It deletes any empty `<extent>` elements and 
removes non-alphanumeric characters from the beginning of extent elements. An example
would be: `<extent>(13.5x2.5")</extent>`. This would change to `<extent>13.5x2.5"</extent>`.
4. `add_certainty_attr()` - Adds the attribute `certainty="approximate"` to all dates
that include words such as circa, ca. approximately, etc.
5. `add_label_attr()` - Adds the attribute `label="Mixed Materials"` to any container
element that does not already have a label attribute.
6. `strip_langmaterial()` - Removes the ending period on the <langmaterial> element.
7. `delete_empty_containers()` - Searches an EAD.xml file for all container elements
and deletes any that are empty.
8. `update_barcode()` - This adds a `physloc` element to an element when a container has
a label attribute. It takes an appended barcode to the label and makes it the value
of the physloc tag.
9. `remove_at_leftovers()` - Finds any unitid element with a type that includes an 
Archivists Toolkit unique identifier. Deletes that element.
10. `remove_archon_ids()` - Finds any unitid element with an Archon unique identifier. Deletes that element.
11. `count_xlinks()` - Counts every attribute that occurs in a `<dao>` element. Removes `xlink:` prefixes in all 
attributes.
12. `clean_unused_ns()` - Removes any unused namespaces in the EAD.xml file.
13. `clean_do_dec()` - Replaces other namespaces not removed by `clean_unused_ns()` in the `<ead>` element with an empty
`<ead>` element.
14. `clean_suite()` - Runs the above methods according to what the user specified in the custom_clean parameter. Will also add a doctype to the EAD.xml file and encode it in UTF-8.


## cleanup_eads()
This function iterates through all the files located in source_eads, uses the lxml
package to parse the file into an lxml element, passes the lxml element through the
EADRecord class, runs the clean suite against the lxml element, then writes it
to a file in our clean_eads folder.

To learn more about the lxml package, see the documentation:
https://lxml.de/

### Parameters
1. filepath - (str) a string of the filepath of the EAD record to be cleaned
2. custom_clean - (list) a list of strings as passed from as_xtf_GUI.py that determines
what methods will be run against the lxml element when running the `clean_suite()`
method. The user can specify what they want cleaned in as_xtf_GUI.py, so this
is how those specifications are passed.
3. output_dir [Optional] - (str) a string of the filepath of where the EAD record should be sent after cleaning, as 
specified by the user ("clean_eads" is default)
4. keep_raw_exports [Optional] - (bool) if a user in as_xtf_GUI.py specifies
to keep the exports that come from as_export.py, this parameter will prevent the
function from deleting those files in source_eads.

### Returns
1. (bool) - if True, the XML was valid. If False, the XML was not valid.
2. results - (str) a string that contains the results from the export process

### Steps:
1. `filename` (str) set the value as the filename for the record
2. `fileparent` (str) set the filepath of the parent directory of the file
3. `valid_err` (str) set the value to any xml validation errors encountered while parsing
4. Create an XML parser using lxml to remove redundant namespaces
5. Generate an lxml compatible tree for the record using `etree.parse`, passing our filepath and custom parser as made
above.
   1. If above fails, an exception is raised and the function returns False and the validation error message.
6. Get the root of the tree using `tree.getroot()`, an lxml function
7. Create an EADRecord instance, passing the root to the class EADRecord
8. Run the method `clean_suite()`, passing the parameters for our EADRecord instance and `custom_clean`, our list of
methods we want to use to clean the EAD record
9. `clean_ead_file_root` is the path we want the cleaned EAD record to be delivered, passing our output directory and 
filepath as `file`
10. Open and write our EAD record to the `clean_ead_file_root`. This is writing a bytes object, what 'wb' stands for. 
This is because lxml roots return bytes objects.
11. Iterate through the files in the source folder and check if any of them are older than 2 months. If so, delete them.
12. Check if the user in the GUI indicated they want to keep the raw ArchivesSpace EAD export record. If not, delete
all the records in the user specified source folder (source_eads by default)


# defaults_setup.py
This script creates the default folders for exporting records as well as defaults.json file. The folders generated
by this script include: clean_eads, source_eads, source_labels, source_marcs, and source_pdfs. These folders are 
created at the same level as the script that creates them, as well as defaults.json.

The script contains _2_ functions:

## set_default_file()
This function checks the defaults.json file to make sure it contains all the appropriate keys and if there is an error, creates a new defaults.json file and returns the data.
### Returns
1. `json_data` - (dict) a dictionary containing all the data for default behavior for the GUI

### Steps:
1. Run `create_default_folders()` function, which creates folders at the same level of the script
2. establish filepaths for the folders generated by `create_default_folders()`
3. `standard_defaults` - (list) a list containing all the keys that should be contained within defaults.json
4. Under try:
   1. Open defaults.json and load the data into `json_data`
   2. Iterate through the keys and values and append all the keys to the list `defaults_keys`
   3. If the value of the key is a dictionary, iterate through that dictionary and append the keys to `defaults_keys`. 
   This is done because there are only 2 levels of dictionaries in defaults.json.
   4. Iterate through the keys in `standard_defaults` and check to make sure the same keys exist in `defaults_keys`
5. Under except:
   1. Print an error message
   2. Overwrite defaults.json and write the new data to the file.
6. Open defaults.json again and load the the data into `json_data`

## create_default_folders()
This script checks for the existance of the folders clean_eads, source_eads, source_labels, source_marcs, and 
source_pdfs within the current working directory. It loops and checks each folder individually and if not found 
will create a new folder.

## reset_defaults()
Deletes and recreates defaults.json file

### Steps
1. Checks if defaults.json exists in the current directory and if so, deletes it.
2. Runs set_defaults_file() function to recreate the defaults file.


# xtf_upload.py
This script is derived mostly from Todd Birchard in his article 'SSH & SCP in Python with Paramiko', 
https://hackersandslackers.com/automate-ssh-scp-python-paramiko/

There have only been a few modifications to his program, including setting the output for the function 
`execute_commands()` to return an output string to print in as_XTF_GUI.py and getting rid of the SSH key requirement and validation functions.


# defaults.json
This file sets the default inputs for the GUI. This includes:
1. Setting the default folders for export and cleanup
2. Setting the default options for users upon startup

The GUI was designed to allow a user to save their preferred default behavior. These changes will be saved to 
defaults.json and will be present when the user closes and re-opens the program.

## Resetting to Default
If you want to reset your defaults, you can reset them through the GUI in the menu (File) or you must delete the file defaults.json and run as_XTF_GUI.py. This will initiate the setup.py script to run.