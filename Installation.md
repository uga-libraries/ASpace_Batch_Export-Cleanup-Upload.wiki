# Installing for Windows

1. Go to the [releases page](https://github.com/uga-libraries/ASpace_Batch_Export-Cleanup-Upload/releases)
2. Select the most recent version of the program.
3. Click on the asset with the .exe file extension. This will download it to your computer.
4. Open the download and follow the installer's instructions.

# Installing for Mac

1. Install Python 3 on your computer. You can find the latest versions of Python 3 here: https://www.python.org/downloads/mac-osx/
2. Download the [repo](https://github.com/uga-libraries/ASpace_Batch_Export-Cleanup-Upload.git) using the green Code button on the top right corner of the repo. After downloading, go to the file and move it wherever you want it placed and unzip the downloaded file.
3. Open your terminal and navigate to the unzipped folder. Run the command: `pip3 install -r requirements.txt`.
4. After installing requirements, run the command: `python3 as_xtf_GUI.py`. This will start the program.
5. The [User Manual](https://github.com/uga-libraries/ASpace_Batch_Export-Cleanup-Upload/wiki/User-Manual) walking you 
through the program and its features can be found on the Wiki page.

## A Note on XTF
* In our testing, some users were having trouble logging in to our XTF instance. We solved this by adding individual's IP addresses to security protocols.