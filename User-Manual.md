# Process
This is a walkthrough of the program and how it functions.

1. It takes resource identifiers separated by new lines or commas from ArchivesSpace as inputs, searches
the ArchivesSpace database, exports EAD, MARCXML, Container Labels, or PDF files for the resources
specified, cleans the EAD.xml files, and saves them locally.
2. For XTF users, EAD.xml or .pdf files as selected by the user are uploaded to the 
XTF finding aid website/database and the program indexes just those records
uploaded/changed.

## Login Windows
Upon running the program, the user is met with 2 windows:
1. ArchivesSpace login credentials - input your username, password, and the ArchivesSpace
API URL.
2. XTF login credentials - input your username, password, the XTF Hostname, XTF Remote
Path (where the EAD files are stored), and XTF Indexer Path (the filepath to the indexer file).


## EAD Screen
![homepagev2-ead-001](https://user-images.githubusercontent.com/62658840/83071834-bc3f4880-a03b-11ea-87cb-dd394dff057e.gif)
On the top right contains 4 radio buttons where users can select
what export option they would like to use. The default is set to EAD. Additionally, a user must select which 
repository they would like to export from. The default is Search Across Repositories, but you can save a different
repository clicking on the "Save Repository as Default" button. 


There are 3 sections of options:
1. Export - When a user inputs a resource identifier in the multiline text import 
(Large Box #1) listing them in either newlines or separated by commas, this button will search the 
ArchivesSpace database for resource identifiers that match the inputs. It will then take those it found and
 run them through a cleanup script, if set by EAD Export Options, and save them to a local folder called 
 clean_eads by default.

    1. Open Raw ASpace exports (Optional Parameter) - Checking this will save the EAD.xml
    files as exported by ArchivesSpace and open a file explorer window in a folder called
    source_eads. These EAD.xml files are NOT run through cleanup.py script.
2. Options:
    1. EAD Export Options - This button allows the user to customize how they would like the EAD records to 
    be exported. This includes setting the options to keep the raw ASpace exports and running the cleanup
    process on the exported EAD.xml records.
    2. Cleanup Options - This button allows the user to select what sorts of cleanup they would like the 
    EAD record to run through. The default is set to all.
3. Output:
    1. Open Cleaned EAD Folder - This button opens the folder where EAD records that have gone through the
    cleanup process are saved. You can customize this folder in EAD Export Options.
    2. Open Raw ASpace Exports - If a user has selected "Keep RAW ASpace Exports" in EAD Export Options, 
    this button will open the folder where the raw ASpace EAD records are saved. You can customize this
    folder in the EAD Export Options


## MARCXML Screen
On the top right contains 4 radio buttons where users can select
what export option they would like to use. The default is set to EAD. Additionally, a user must select which 
repository they would like to export from. The default is Search Across Repositories, but you can save a different
repository clicking on the "Save Repository as Default" button.


There are 2 options:
1. EXPORT - When a user inputs a resource identifier in the multiline text import 
(Large Box #1) listing them in either newlines or separated by commas, this button will search the 
ArchivesSpace database for resource identifiers that match the inputs. It will return the files according
to the default directory or one specified by the user.
2. Options:
    1. MARCXML Export Options - allows user to specify options on how to export their MARCXML and what folder
    they want the records saved in.
    2. Open Output - open the folder where MARCXML files are being exported to.


## Container Labels Screen
On the top right contains 4 radio buttons where users can select
what export option they would like to use. The default is set to EAD. Additionally, a user must select which 
repository they would like to export from. The default is Search Across Repositories, but you can save a different
repository clicking on the "Save Repository as Default" button.


There are 2 options:
1. EXPORT - When a user inputs a resource identifier in the multiline text import 
(Large Box #1) listing them in either newlines or separated by commas, this button will search the 
ArchivesSpace database for resource identifiers that match the inputs. It will return the files according
to the default directory or one specified by the user.

* Note: the files returns are in .tsv format

2. Options:
    1. Open Output - open the folder where container label files are being exported to.
    2. Choose Output Folder: - Choose the output folder where you would like container labels to be exported
    to.
 

## PDF Screen
!WARNING! - This feature is only compatible with ArchivesSpace version 2.8.0 or 2.5.1 and below. Versions 2.6 - 2.7.1 will not work. The program will tell you what version you are running on the WARNING label in this screen.


On the top right contains 4 radio buttons where users can select
what export option they would like to use. The default is set to EAD. Additionally, a user must select which 
repository they would like to export from. The default is Search Across Repositories, but you can save a different
repository clicking on the "Save Repository as Default" button.


There are 2 options:
1. EXPORT - When a user inputs a resource identifier in the multiline text import 
(Large Box #1) listing them in either newlines or separated by commas, this button will search the 
ArchivesSpace database for resource identifiers that match the inputs. It will return the files according
to the default directory or one specified by the user.
2. Options:
    1. PDF Export Options - This button allows the user to customize how they would like the PDF records to 
    be exported. This includes setting the output folder for exports.
    2. Open Output - open the folder where PDF files are being exported to.